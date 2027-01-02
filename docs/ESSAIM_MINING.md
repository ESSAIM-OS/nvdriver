# Essaim OS Low-Power & Mining Guide (`ESSAIM-OS/nvdriver` `0.5.3`)

> [!IMPORTANT]
> **Unofficial Third-Party Open-Source Kernel Driver**
>
> `ESSAIM-OS/nvdriver` (`nvidia_rs.ko`) is an independent, clean-room `#![no_std]` Rust Linux kernel driver forked from [`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver). It is **NOT affiliated with, endorsed, certified, or supported by NVIDIA Corporation**. Use clock, voltage, and fan overrides at your own risk within safe thermal limits.

This guide covers the architecture, standalone build & DKMS packaging, per-generation `modprobe.d` and live `sysfs` tuning, `/sys/class/hwmon` hardware telemetry (`VRAM` junction, fan `pwm1`/RPM, `12V-2x6` rail guard), and safe zero-downtime rollback to NVIDIA's stock `nvidia.ko`.

---

## 1. Architecture Overview

`nvidia_rs.ko` replaces NVIDIA's proprietary kernel modules (`nvidia.ko` and `nvidia-uvm.ko`) in **kernel space only**, while running unmodified standard NVIDIA userspace libraries (`libcuda.so`, `libnvidia-ml.so`, `nvidia-smi`, CUDA miners, and telemetry agents) and standard signed NVIDIA GSP-RM firmware blobs:

```mermaid
flowchart TD
    subgraph Userspace["Unmodified NVIDIA Userspace (R580 / R620 620.70.x)"]
        Miner["CUDA Compute / Miner<br/>(libcuda.so)"]
        NVML["nvidia-smi / Rig Agent<br/>(libnvidia-ml.so)"]
        Sysfs["Headless Sysfs & hwmon<br/>(/sys/module/nvidia_rs, /sys/class/hwmon)"]
    end

    subgraph Kernel["ESSAIM-OS/nvdriver 0.5.3 — nvidia_rs.ko (#![no_std] Rust + C Shim)"]
        Sched["mining_mode=1 Compute Scheduler<br/>WFI Preemption (0x2080_1210)<br/>Realtime HIGH · 16-64 ms TSG (0xa06c_0103)<br/>Zero 4 Hz rmapi_lock Polling"]
        R620["R620 <-> R580 RM Translator<br/>Fan Speed/Curve: 0x2080_8530 / 0x2080_c531<br/>Power Limit: 0x2080_a61a / 0x2080_e61b<br/>VRAM Thermal: 0x2080_853a"]
        Power["Clock, V/F & Link Governor<br/>0x2080_e0af GPCCLK & GDDR7 MCLK Lock<br/>0x2080_d031 Core/Mem VF Offset<br/>Live PCIe Gen1-Gen5 Retrain · 2 s P8 Idle"]
        PCI["Headless Companion PCI PM<br/>HDMI Audio / USB-C -> D3hot<br/>Decoupled .0 ASPM (mining_aspm_l1)"]
    end

    subgraph Hardware["NVIDIA GPU Silicon"]
        GSP["Turing - Blackwell (RTX 20xx - 50xx)<br/>Signed GSP-RM Firmware (580.178.04)"]
        PreGSP["Maxwell - Volta (GTX 10xx / P10x / V100)<br/>Native Rust Falcon / PMU / HBMPLL"]
    end

    Miner --> Sched
    NVML --> R620
    Sysfs --> Power
    Sysfs --> PCI
    Sched --> GSP
    Sched --> PreGSP
    R620 --> GSP
    Power --> GSP
    Power --> PreGSP
    PCI --> Hardware
```

### Key `0.5.3` Engineering Advantages for Compute & Mining

1. **Zero-Jitter `WFI` Compute Scheduler (`mining_mode=1`, `mining_timeslice_us`):**
   - Stock `nvidia.ko` defaults compute channels to `CILP` (Compute Instruction-Level Preemption), periodically trapping SMs and causing `2–4 TH/s` downward spikes on high-throughput compute kernels, while desktop-oriented TSGs cycle on `1 ms` (`1 024 µs`) timeslices.
   - With `mining_mode=1` (enabled by default on hardware builds), `nvidia_rs.ko` rewrites `NV2080_CTRL_CMD_GR_SET_CTXSW_PREEMPTION_MODE` (`0x2080_1210`) to `WFI` (Wait-For-Idle), schedules compute TSGs as `Realtime` class with `HIGH` runlist interleave and tunable `16–64 ms` (`16 384 µs` default, `65 536 µs` via `essaim-agent`) timeslices (`0xa06c_0103`), skips redundant `SET_INTERLEAVE_LEVEL` RPCs, cancels the `4 Hz` (`250 ms`) `gpu_nice` `rmapi_lock` background workqueue, and demotes `UVM open` log lines to `pr_debug` so multi-process monitors never spam `dmesg`.
2. **Zero-RPC R580/R620 Shadow RUSD Telemetry (`0x00de` + `SD-essaim-2`) & Blackwell Hotspot Guard:**
   - Subscribes the `500 ms` GSP-RM shared-DMA RUSD shadow buffer (`0x00de`) and verifies per-section freshness statelessly against live BAR0 `PTIMER` nanoseconds (`VALID_SOURCE_AGE`), dropping 5 s+ monitor refreshes from `7` GSP RPCs (`~7.0 ms`) down to `2` RPCs (`1.3–2.2 ms`, `-71 %`) while retiring unpopulated Blackwell `RTX 50xx` `temp2_input` hotspot channels (`>= 250 °C` sentinel, re-probed once every 64 polls).
3. **Headless Companion PCI `D3hot` & Decoupled `.0` ASPM Policy (`mining_aspm_l1`):**
   - Discrete GPUs expose sibling PCI functions on `fn 1..7` (`0x0403` HDMI Audio, `0x0c03` USB xHCI, `0x0c80` UCSI USB-C). Without an audio daemon (`snd_hda_intel` unbound or idle), stock headless rigs frequently leave function `.1` stuck in `D0`, preventing deep PCIe package power states.
   - `nvidia_rs.ko` transitions unbound/idle companion NVIDIA PCI functions `.1..7` on the same slot into `PCI_D3hot` whenever `mining_mode=1` (restoring `PCI_D0` on `mining_mode=0` or unload) while `mining_aspm_l1` controls active GPU `.0` ASPM separately (`0` default: unchanged; `1`: opt-in `L1 | CLKPM`; `2`: clear BIOS `L0s | L1 | CLKPM` on active `.0` links).
4. **Native R620 (`620.70.x`) Userspace Controls on Proven R580 GSP-RM:**
   - Translates R620/R595 `NV2080_CTRL_CMD_FAN_COOLER_GET_CONTROL` (`0x2080_8530`) and `SET_CONTROL` (`0x2080_c531`) payloads cleanly onto R580 GSP-RM so `nvmlDeviceSetFanSpeed_v2` and `nvmlDeviceSetDefaultFanSpeed_v2` work out of the box, while mirroring `0x2080_852f` (`FAN_COOLER_GET_STATUS`) directly into `/sys/class/hwmon` `pwm1` and `fan1_input`.
   - Translates `PMGR_PWR_POLICY_GET_CONTROL` (`0x2080_a61a`) and `SET_CONTROL` (`0x2080_e61b`, both `13 840 B` and `13 876 B` R620 layouts) so `nvidia-smi -pl <watts>` works seamlessly.
   - Translates `THERMAL_CHANNEL_GET_INFO` (`0x2080_853a`) to expose GDDR6X/GDDR7 VRAM junction sensors.
5. **32 % Smaller Kernel Module Footprint:**
   - `nvidia_rs.ko` unifies RMAPI, UVM, GSP-RM RPC routing, and `hwmon` into a `14.9 MB` `#![no_std]` module (compared to `22.1 MB` for stock `nvidia.ko` + `nvidia-uvm.ko`), verified across Linux `6.1` through `6.19+` without requiring `CONFIG_RUST` in the host kernel.

---

## 2. Standalone Build & DKMS Installation

### Prerequisites

1. **Standard NVIDIA Userspace & Firmware:**
   - Install your distribution's NVIDIA CUDA / NVML userspace (`libcuda.so`, `libnvidia-ml.so.1`, `nvidia-smi` — `580.178.04` or `620.70.x`) and ensure GSP firmware blobs exist under `/lib/firmware/nvidia/580.178.04/` (`gsp_ga10x.bin`, `gsp_tu10x.bin`; plus Ada boot blobs under `/lib/firmware/nvidia/ad102/` for `RTX 40xx`, extracted automatically by `./install.sh` when stock `580.178.04` is present).
2. **Linux Kernel Headers & Pinned Rust Toolchain:**
   - Install kernel headers (`/lib/modules/$(uname -r)/build`), `gcc`, `make`, `binutils`, `kmod`, `zstd`, `python3`, and `rustup` (which automatically selects the pinned toolchain and `x86_64-unknown-none` / `aarch64-unknown-none` target from `rust-toolchain.toml`).

### Option A — Direct Source Build & Install

```sh
git clone https://github.com/ESSAIM-OS/nvdriver.git
cd nvdriver
git checkout v0.5.3

# Compile nvidia_rs.ko + companion modules and run the kernel ABI hygiene gate
make modules

# Install modules, stage firmware, and bind /dev/nvidia* device nodes
# (Default AUTOLOAD=0 keeps stock nvidia.ko recoverable across reboot;
#  pass AUTOLOAD=1 AUTO_TUNE=0 on dedicated headless mining rigs to autoload at boot)
AUTOLOAD=1 AUTO_TUNE=0 LOAD_DESKTOP_KMS=0 ./install.sh
```

### Option B — Debian / Ubuntu DKMS Package (`nvdriver-dkms_0.5.3-1`)

Builds an isolated `.deb` package that automatically recompiles `nvidia_rs.ko` across kernel upgrades:

```sh
BUILD_DIR="$(mktemp -d)" && : "${BUILD_DIR:?mktemp -d failed}" &&
  mkdir -p "$BUILD_DIR/src" &&
  cp -a Makefile utils.mk version.mk Cargo.toml Cargo.lock rust-toolchain.toml dkms.conf install.sh src kernel-open tools "$BUILD_DIR/src/" &&
  cp -a packaging/debian "$BUILD_DIR/src/debian" &&
  (cd "$BUILD_DIR/src" && dpkg-buildpackage -b -us -uc) &&
  sudo dpkg -i "$BUILD_DIR"/nvdriver-dkms_0.5.3-1_*.deb &&
  rm -rf "$BUILD_DIR"
```

*(For Fedora / RHEL RPM packaging see [packaging/fedora/README.md](../packaging/fedora/README.md); for Arch Linux zstd module archives see [packaging/arch/README.md](../packaging/arch/README.md).)*

> [!NOTE]
> By design, the `nvdriver-dkms` `.deb` and `.rpm` packages default to `AUTOLOAD=0` (they do **not** blacklist stock `nvidia.ko` automatically). On a dedicated headless rig using `nvdriver-dkms`, add `/etc/modprobe.d/99-essaim-mining.conf` (Section 3 below), add `nvidia_rs` to `/etc/modules-load.d/nvidia-rs.conf`, rebuild initramfs (`sudo update-initramfs -u`), and ensure `/dev/nvidia*` device aliases are bound (`sudo bash tools/bind_dev_nodes.sh --bind`).

---

## 3. Recommended `modprobe.d` Profiles by GPU Generation

Create `/etc/modprobe.d/99-essaim-mining.conf` tailored to your rig's GPU generation. All tuning parameters below are also **writable live at runtime** (`0644`) under `/sys/module/nvidia_rs/parameters/` without reloading `nvidia_rs.ko`.

### A. `RTX 50xx` Blackwell (`GB202` RTX 5090 · `GB203` RTX 5080 / 5070 Ti · `GB205` RTX 5070 · `GB206` RTX 5060 Ti / 5060 · `GB207` RTX 5050)

For core-bound algorithms (`pearlhash`, `kheavyhash`, `blake3`, `sha512256d`, `radiant`), locking GDDR7 DRAM to `810 MHz` (`P5`, down from `15 001 MHz` `P0`) cuts ~`28 W` of idle DRAM PHY power per GPU while V/F core locking (`gpc_clk_lock=1` + positive `gpc_clk_offset_mhz`) holds minimum core voltage:

```text
# /etc/modprobe.d/99-essaim-mining.conf — Dedicated Headless RTX 50xx Rig
blacklist nvidia
blacklist nvidia_drm
blacklist nvidia_modeset
blacklist nvidia_uvm
alias char-major-195-* nvidia_rs

options nvidia_rs runtime_engines=1 pci_target=* uvm_sysfs_compat=1 \
  gsp_abi=620 ga10x_gsp=1 \
  mining_mode=1 \
  idle_pstate=1 idle_pstate_delay_s=2 \
  gpc_clk_lock=1 gpc_clk_max_mhz=2505 gpc_clk_offset_mhz=500 \
  mem_clk_lock=1 mem_clk_max_mhz=810 \
  force_pcie_gen=1
```

- **Max-Hashrate profile (`RTX 5080`):** set `gpc_clk_max_mhz=2685 gpc_clk_offset_mhz=500 mem_clk_max_mhz=810`.
- **Eco profile (`RTX 5080`):** set `gpc_clk_max_mhz=2505 gpc_clk_offset_mhz=500 mem_clk_max_mhz=810` (`838 mV` V/F lock, `~166 W/GPU`, `1.272 TH/W` on `pearlhash`).
- **Memory-hard algorithms:** set `mem_clk_max_mhz=0` (unlocks full `P0` GDDR7 bandwidth), `disable_cuda_p2=1`, and tune `mem_clk_offset_mhz` + `nvidia-smi -pl <watts>`.
- **Mixed multi-GPU rigs:** replace global `gpc_clk_max_mhz` / `mem_clk_max_mhz` with per-PCI-BDF maps, e.g. `gpc_clk_max_map="0000:01:00.0=2685,0000:02:00.0=2505"` and `mem_clk_max_map="0000:01:00.0=810,0000:02:00.0=810"`.

### B. `RTX 40xx` Ada (`AD102`–`AD107`), `RTX 30xx` Ampere (`GA102`–`GA107`, `GA100`), & `RTX 20xx` / `GTX 16xx` Turing (`TU102`–`TU117`)

Turing, Ampere, and Ada share the same GSP-RM `0x2080_e0af` (`PERF_LIMITS_SET_STATUS_V2`) and `0x2080_d031` VF offset infrastructure:

```text
# Core-bound profile (RTX 40xx / 30xx / 20xx — locks GDDR6/GDDR6X to 810 MHz)
options nvidia_rs runtime_engines=1 pci_target=* uvm_sysfs_compat=1 \
  mining_mode=1 idle_pstate=1 idle_pstate_delay_s=2 \
  gpc_clk_lock=1 gpc_clk_max_mhz=1470 gpc_clk_offset_mhz=200 \
  mem_clk_lock=1 mem_clk_max_mhz=810 \
  force_pcie_gen=1
```

```text
# Memory-bound / DAG profile (e.g. KawPoW, Autolykos2, Etchash — bypasses CUDA P2 downclock)
options nvidia_rs runtime_engines=1 pci_target=* uvm_sysfs_compat=1 \
  mining_mode=1 disable_cuda_p2=1 \
  gpc_clk_lock=1 gpc_clk_max_mhz=1350 gpc_clk_offset_mhz=150 \
  mem_clk_max_mhz=0 mem_clk_offset_mhz=1200
```

*(Note: on Ampere `GA100` / `A100` / `CMP 170HX` HBM2e cards, HBM clock dividers can also be tuned via `ga100_hbm_ndiv` / `ga100_hbm_ndiv_map`.)*

### C. Pre-Turing Native Rust Path (`Volta GV100` / `V100` / `CMP 100-210` & `Pascal GP100`–`GP108` / `GTX 10xx` / `P10x`)

Pre-Turing GPUs do not use GSP-RM; `nvidia_rs.ko` drives their Falcon, PMU VOLT, NAFLL, and HBM2/GDDR5X controllers natively in `#![no_std]` Rust while still applying `mining_mode=1` scheduler optimizations:

- **Volta `GV100` (`Tesla V100` / `CMP 100-210`):**
  ```text
  options nvidia_rs runtime_engines=1 pci_target=* uvm_sysfs_compat=1 \
    mining_mode=1 v100_pmu_volt=1 v100_fan_control=1 \
    v100_hbm_ndiv=80 v100_p0_gpc_ndiv=172
  ```
  - `v100_hbm_ndiv`: `0` = stock `877.5 MHz`; `78` = `1053 MHz` (`+20 %`); `80` = `1080 MHz` (`+23 %`); `82` = `1107 MHz` V100S spec (`+26.2 %`, `1.04 TB/s` STREAM Triad). Supports per-card `v100_hbm_ndiv_map`.
  - `v100_p0_gpc_ndiv` / `v100_p0_gpc_ndiv_map`: live `0644` GPC NAFLL divider (`160` = `1200 MHz`, `172` = `1290 MHz`, `190` = `1425 MHz` with `v100_pmu_volt=1`).
- **Pascal `GP100`–`GP108` (`GTX 1060`/`1070`/`1080 Ti`, `P106`/`P104`/`P102`, `Tesla P100`):**
  ```text
  options nvidia_rs runtime_engines=1 pci_target=* uvm_sysfs_compat=1 \
    mining_mode=1 force_pcie_gen=2 gddr5x_timing_profile=0
  ```
  - `gddr5x_timing_profile` / `gddr5x_timing_map` (`0644`): runtime GDDR5X memory timing controller on `GP102`/`GP104` (`GTX 1080 Ti` / `P102-100`).
  - `p100_hbm_ndiv` / `p100_hbm_ndiv_map` (`0644`): runtime HBM2 divider on `Tesla P100` (`GP100`), plus `gp100_cold_post=1` for headless server boards that skip option-ROM POST.

---

## 4. Runtime Sysfs Parameter Reference (`/sys/module/nvidia_rs/parameters/`)

Every `0644` parameter takes effect immediately when written via `sysfs` — **no module reload and no miner restart required**:

| Parameter | Mode | Default | Range / Format | Description |
|---|---|---|---|---|
| `mining_mode` | `0644` | `1` | `0` or `1` | `1` = WFI preemption, `Realtime` `HIGH` interleave, `16 ms` TSG timeslice, zero `4 Hz` `gpu_nice` polling, companion PCI `D3hot` + ASPM L1. `0` = desktop `gpu_nice` scheduler & companion PCI `D0`. |
| `gpc_clk_max_mhz` | `0644` | `0` | `0`, `210..5000` | Global GSP-RM core (`GPCCLK`) target in MHz via `0x2080_e0af` (`0` = unlocked). |
| `gpc_clk_max_map` | `0644` | `""` | `BDF=MHz,...` | Per-GPU `GPCCLK` target override, e.g. `0000:01:00.0=2685,0000:02:00.0=2505` (`0` unlocks that BDF). |
| `gpc_clk_lock` | `0644` | `1` | `0` or `1` | `1` = pins `MIN == MAX` (`0x79` + `0x76`) for minimum V/F voltage (`nvidia-smi -lgc`); `0` = ceiling-only (`0x76`). |
| `gpc_clk_offset_mhz` | `0644` | `0` | signed `i32` MHz | Global GSP-RM `GPCCLK` VF curve offset (`0x2080_d031`), clamped to VBIOS limits (positive shifts frequency up at a lower voltage). |
| `gpc_clk_offset_map` | `0644` | `""` | `BDF=±MHz,...` | Per-GPU `GPCCLK` VF offset override, e.g. `0000:01:00.0=+500,0000:02:00.0=+450`. |
| `mem_clk_max_mhz` | `0644` | `0` | `0`, `100..20000` | Global GSP-RM DRAM (`MCLK`) target in MHz via `0x2080_e0af` (`810` locks GDDR6X/GDDR7 to `P5`; `0` = unlocked). |
| `mem_clk_max_map` | `0644` | `""` | `BDF=MHz,...` | Per-GPU DRAM `MCLK` target override, e.g. `0000:01:00.0=810,0000:02:00.0=810`. |
| `mem_clk_lock` | `0644` | `1` | `0` or `1` | `1` = pins DRAM `MIN == MAX` (`0x78` + `0x75`, matching `nvidia-smi -lmc`); `0` = ceiling-only (`0x75`). |
| `mem_clk_offset_mhz` | `0644` | `0` | signed `i32` MHz | Global effective `MCLK` VF offset matching `nvmlDeviceSetMemClkVfOffset`, clamped to VBIOS limits. |
| `mem_clk_offset_map` | `0644` | `""` | `BDF=±MHz,...` | Per-GPU effective `MCLK` VF offset override. |
| `force_pcie_gen` | `0644` | `0` | `0..5` | Live PCIe link-speed retraining (`1` = Gen1 `2.5 GT/s`, `2` = Gen2 `5 GT/s`, ..., `0` = restore native max Gen4/Gen5). |
| `force_pcie_gen_map` | `0644` | `""` | `BDF=0..5,...` | Per-GPU live PCIe link-speed target, e.g. `0000:01:00.0=1,0000:02:00.0=1`. |
| `idle_pstate` | `0644` | `1` | `0` or `1` | Enables built-in headless idle `P8` power governor (`180 MHz` core / `405 MHz` GDDR7 / `800 mV` when idle). |
| `idle_pstate_delay_s` | `0644` | `2` | `uint` seconds | Consecutive idle seconds before stepping down to `P8` (wakes immediately on compute work). |
| `disable_cuda_p2` | `0644` | `0` | `0` or `1` | `1` = ignores CUDA Force-P2 memory downclocking (`0x0080_1909`) for full `P0` memory clocks during CUDA compute. |
| `hwmon_poll_ms` | `0644` | `500` | `0..60000` ms | Minimum active GSP-RM `hwmon` refresh interval on sysfs reads (`0` = passive NVML mirror only). |
| `hwmon_12vhpwr_pins` | `0444` | `0` | `0`, `1`, or `2` | Load-time `12V-2x6` / multi-rail per-pin `curr1..6` & `in1..6` telemetry (`1` = allowlisted `12V-2x6` I2C + PMGR rails, `2` = force-probe I2C `0x2b` + PMGR rails). |

### Live Runtime Tuning Examples

```sh
# Switch live from Max profile (2685 MHz) to Eco profile (2505 MHz + PCIe Gen1) while mining
echo 2505 | sudo tee /sys/module/nvidia_rs/parameters/gpc_clk_max_mhz
echo 500  | sudo tee /sys/module/nvidia_rs/parameters/gpc_clk_offset_mhz
echo 810  | sudo tee /sys/module/nvidia_rs/parameters/mem_clk_max_mhz
echo 1    | sudo tee /sys/module/nvidia_rs/parameters/force_pcie_gen

# Restore stock unlocked clocks and native PCIe Gen4/Gen5 when switching workloads
echo 0 | sudo tee /sys/module/nvidia_rs/parameters/gpc_clk_max_mhz
echo 0 | sudo tee /sys/module/nvidia_rs/parameters/gpc_clk_offset_mhz
echo 0 | sudo tee /sys/module/nvidia_rs/parameters/mem_clk_max_mhz
echo 0 | sudo tee /sys/module/nvidia_rs/parameters/force_pcie_gen
```

---

## 5. Hardware Telemetry & Fan Control (`/sys/class/hwmon` & NVML)

Each GPU registers a native Linux `hwmon` node (`name = nvdriver`) compatible with `lm-sensors`, `btop`, `nvtop`, and Prometheus `node_exporter` — no `libnvidia-ml.so` daemon required:

| `hwmon` Attribute | Unit | Source & Meaning |
|---|---|---|
| `temp1_input` / `temp1_max` / `temp1_crit` | `m°C` | Primary GPU die temperature (`nvdriver live TSENSE`), slowdown threshold, and shutdown threshold. |
| `temp2_input` / `temp2_label` | `m°C` | `hotspot` — GPU die hotspot temperature (when reported by hardware/GSP-RM). |
| `temp3_input` / `temp3_label` | `m°C` | `mem` — **GDDR6X / GDDR7 / HBM VRAM junction temperature** (unlocked on R620 via `0x2080_853a`). |
| `power1_average` / `power1_cap` | `µW` | Live board power draw and active TGP power limit (`nvidia-smi -pl <W>` via `0x2080_a61a`/`0x2080_e61b`). |
| `in0_input` | `mV` | Live GPU core V/F voltage (e.g. `838` = `838 mV` under Eco V/F lock, `800` = `800 mV` in `P8` idle). |
| `pwm1` / `fan1_input` | `0–255` / `RPM` | Live fan PWM duty cycle (`0–255`) and tachometer speed (`RPM`) mirrored from `0x2080_852f` (`FAN_COOLER_GET_STATUS`). |
| `gpc_clock_mhz` / `mem_clock_mhz` | `MHz` | Live core (`GPCCLK`) and DRAM (`MCLK`) frequencies. |
| `gpu_util_pct` / `mem_util_pct` / `pstate` | `%` / `P0..P8` | Live SM compute utilization, memory controller utilization, and active performance state. |
| `curr1_input`..`curr6_input` / `curr*_crit` | `mA` | *(Opt-in `hwmon_12vhpwr_pins=1\|2`)* Per-pin `12V-2x6` / `12VHPWR` connector or PMGR multi-rail current (`9500 mA` per-pin critical limit + automatic `dmesg` `12VHPWR pin guard alert` on pin imbalance or overload). |
| `in1_input`..`in6_input` | `mV` | *(Opt-in `hwmon_12vhpwr_pins=1\|2`)* Per-pin `12V-2x6` / PMGR rail supply voltage (`~12 000 mV`). |

### Headless Shell Telemetry & NVML Fan Control

```sh
# Zero-dependency sysfs dashboard across all GPUs (core/hotspot/VRAM temps, power, voltage, fan, clocks)
for h in /sys/class/hwmon/hwmon*; do
  [ "$(cat "$h/name" 2>/dev/null)" = "nvdriver" ] || continue
  core=$(( $(cat "$h/temp1_input" 2>/dev/null || echo 0) / 1000 ))
  vram=$(( $(cat "$h/temp3_input" 2>/dev/null || echo 0) / 1000 ))
  watt=$(( $(cat "$h/power1_average" 2>/dev/null || echo 0) / 1000000 ))
  mv=$(cat "$h/in0_input" 2>/dev/null || echo -)
  pwm=$(cat "$h/pwm1" 2>/dev/null || echo -)
  rpm=$(cat "$h/fan1_input" 2>/dev/null || echo -)
  gpc=$(cat "$h/gpc_clock_mhz" 2>/dev/null || echo -)
  mem=$(cat "$h/mem_clock_mhz" 2>/dev/null || echo -)
  pst=$(cat "$h/pstate" 2>/dev/null || echo -)
  printf "%s: P%s core=%dC vram=%dC power=%dW volt=%smV fan=%sRPM(pwm=%s) clk=%s/%sMHz\n" \
    "$(basename "$h")" "$pst" "$core" "$vram" "$watt" "$mv" "$rpm" "$pwm" "$gpc" "$mem"
done

# Set a fixed 65% fan speed across all coolers on GPU 0 via standard R620 NVML (0x2080_8530 / 0x2080_c531)
python3 -c '
import ctypes
nvml = ctypes.CDLL("libnvidia-ml.so.1")
nvml.nvmlInit_v2()
dev = ctypes.c_void_p()
nvml.nvmlDeviceGetHandleByIndex_v2(0, ctypes.byref(dev))
n = ctypes.c_uint()
nvml.nvmlDeviceGetNumFans(dev, ctypes.byref(n))
for fan in range(n.value):
    rc = nvml.nvmlDeviceSetFanSpeed_v2(dev, fan, 65)
    print(f"fan {fan} -> 65%: rc={rc}")
nvml.nvmlShutdown()
'
```

*(To return fan control to the card's automatic VBIOS thermal curve, call `nvmlDeviceSetDefaultFanSpeed_v2(dev, fan)`.)*

---

## 6. Verified Live Silicon Benchmark (`2× NVIDIA GeForce RTX 5080` `GB203`)

Measured head-to-head on identical `2× RTX 5080` (`GB203`) hardware running Linux `6.12`, NVIDIA `620.70.10` userspace, and `WildRig Multi 1.0.16` (`pearlhash`):

| Driver & Configuration | Clocks (`Core / GDDR7`) | Hashrate (`2× GPU`) | Active Power | Efficiency | `P8` Idle (`2× GPU`) | Kernel Footprint |
|---|---|---|---|---|---|---|
| Official `nvidia.ko` `620.70.10` | `2685 / 810 MHz` | `456.28 TH/s` avg (`453.6–457.6 TH/s` `CILP` dips) | `372.7 W` | `1.224 TH/W` | `18.7 W` (GPU 0 HDMI audio in `D0`) | `22.1 MB` |
| **`ESSAIM-OS/nvdriver 0.4.2` (`mining_mode=1`)** | `2685 / 810 MHz` | **`457.80 TH/s` avg** (`457.69–457.94 TH/s`, **`+1.52 TH/s`**) | **`370.8–373.4 W`** | **`1.226–1.234 TH/W`** | **`18.1–19.2 W`** (both HDMI audio in **`D3hot`**) | **`14.9 MB` (`-32 %`)** |
| **`ESSAIM-OS/nvdriver 0.4.2` Eco** | `2505 / 810 MHz` (`838 mV`, PCIe `Gen 1`) | **`422.6 TH/s`** | **`332.1 W`** (`166.0 W/GPU`) | **`1.272 TH/W`** | **`18.1–19.2 W`** (both HDMI audio in **`D3hot`**) | **`14.9 MB` (`-32 %`)** |

---

## 7. Safe Rollback to Stock `nvidia.ko`

`ESSAIM-OS/nvdriver` never flashes VBIOS or modifies persistent InfoROM clocks. Switching back to NVIDIA's proprietary `nvidia.ko` restores 100 % stock behavior immediately:

### If installed via `./install.sh`

```sh
# 1. Stop any running miner or CUDA/NVML processes
sudo systemctl stop nvidia-persistenced 2>/dev/null || true

# 2. Run the repository uninstaller (unbinds /dev/nvidia* aliases, unloads nvidia_rs*, removes /etc/modprobe.d/nvdriver.conf)
cd /path/to/nvdriver
./uninstall.sh

# 3. Remove any custom mining modprobe override and refresh initramfs
sudo rm -f /etc/modprobe.d/99-essaim-mining.conf /etc/modules-load.d/nvidia-rs.conf
if command -v update-initramfs >/dev/null 2>&1; then
  sudo update-initramfs -u
elif command -v dracut >/dev/null 2>&1; then
  sudo dracut --regenerate-all --force
fi

# 4. Reload stock NVIDIA kernel modules
sudo modprobe nvidia nvidia_uvm
nvidia-smi
```

### If installed via `nvdriver-dkms` (`.deb` / `.rpm`)

```sh
# 1. Stop CUDA/NVML consumers and cleanly unmount any /dev/nvidia* bind mounts created via bind_dev_nodes.sh
for node in $(findmnt -rn -o TARGET,SOURCE | awk '$1 ~ "^/dev/nvidia" && $2 ~ "nvidia-rs" {print $1}'); do
  sudo umount -- "$node"
  [ ! -L "$node" ] && [ -f "$node" ] && [ ! -s "$node" ] && sudo rm -- "$node"
done

# 2. Unload nvidia_rs modules and remove the DKMS package
sudo modprobe -r nvidia_rs_drm nvidia_rs_modeset nvidia_rs_peermem nvidia_rs 2>/dev/null || true
# Debian / Ubuntu:
sudo apt remove -y nvdriver-dkms
# Fedora / RHEL:
# sudo dnf remove -y nvdriver-dkms

# 3. Remove custom modprobe / autoload files, rebuild initramfs, and load stock nvidia.ko
sudo rm -f /etc/modprobe.d/99-essaim-mining.conf /etc/modules-load.d/nvidia-rs.conf
sudo depmod -a
if command -v update-initramfs >/dev/null 2>&1; then
  sudo update-initramfs -u
elif command -v dracut >/dev/null 2>&1; then
  sudo dracut --regenerate-all --force
fi
sudo modprobe nvidia nvidia_uvm
nvidia-smi
```
