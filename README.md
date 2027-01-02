# nvdriver — Essaim OS Low-Power & Mining Edition (`v0.5.3`)

<img width="2172" height="724" alt="nvdriver" src="https://github.com/user-attachments/assets/a8c2c70c-a365-4ad2-a738-7e89e749555e" />

> **Essaim OS Integration & Precompiled Packages:** **[essaimos.com](https://essaimos.com)** · **[`ESSAIM-OS/essaim-drivers`](https://github.com/ESSAIM-OS/essaim-drivers)** · **[Low-Power & Mining Guide (`docs/ESSAIM_MINING.md`)](docs/ESSAIM_MINING.md)**<br>
> **Upstream Project (Linux):** **[`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver)** ([nvdriver.io](https://nvdriver.io)) · *(Windows upstream: [`nvdriver/nvdriver-windows`](https://github.com/nvdriver/nvdriver-windows))*

> [!IMPORTANT]
> **Essaim OS Optimized Fork (`v0.5.3`) — Unofficial Third-Party Open-Source Driver (Non-NVIDIA)**
>
> `ESSAIM-OS/nvdriver` (`nvidia_rs.ko`) is the **Essaim OS low-power & GPU mining optimized fork** of [`nvdriver/nvdriver`](https://github.com/nvdriver/nvdriver). It is an independent, clean-room `#![no_std]` Rust Linux kernel driver and is **NOT affiliated with, endorsed, certified, or supported by NVIDIA Corporation** (in Essaim OS, **Official NVIDIA** open kernel modules remain the default recommended driver, and switching to `nvdriver` runs under a 10-minute supervised trial with automatic rollback).
>
> **What Essaim OS adds on top of upstream (`branch: essaim`, release `v0.5.3`):**
> - **Realtime `mining_mode=1` WFI compute scheduler (`mining_timeslice_us` `16–64 ms`)** (eliminates `CILP`/`GFXP` preemption hashrate dips, `4 Hz` `gpu_nice` lock polling, and redundant `SET_INTERLEAVE_LEVEL` RPCs — **`+1.52 TH/s` rock-solid** vs stock `nvidia.ko 620.70.10` on `2× RTX 5080`, **`-32 %` kernel RAM**).
> - **Zero-RPC R580/R620 Shadow RUSD `hwmon` Telemetry with BAR0 `PTIMER` Age Verification (`0x00de` + `SD-essaim-2`)** (cuts 5 s+ agent/monitor `hwmon` refreshes from `7` GSP RPCs / `~7.0 ms` down to **`2` RPCs / `1.3–2.2 ms`, `-71 %`**, preserves exact measurement age, and cleanly retires unpopulated Blackwell `RTX 50xx` `temp2_input` hotspot sentinels with periodic retry).
> - **Companion PCI `D3hot` + decoupled `.0` ASPM policy (`mining_aspm_l1`), PCIe Relaxed Ordering & WB Pool** (suspends idle GPU HDMI audio / USB-C `.1..7` PCI functions into `D3hot` while letting active `.0` links stay wake-jitter-free via `mining_aspm_l1=0|2`).
> - **Full R620 (`620.70.x`) NVML control translations** (`nvidia-smi -pl` power limits, manual/default fan control + live `hwmon` `pwm1`/`fan1_input`, and **GDDR7 VRAM junction temperature** `temp3_input` alongside `12V-2x6` per-pin current monitoring).
> - **Per-GPU sysfs low-power tuning** across **Blackwell `RTX 50xx` (`GB202`–`GB207`)**, **Turing–Ada (`RTX 20xx`–`40xx`)**, and **pre-Turing (`Volta` / `Pascal`)**: GDDR7 `P5` `810 MHz` DRAM lock, V/F core voltage lock, `2 s` `P8` idle decay, and live runtime PCIe Gen1–Gen5 link retraining. See **[docs/ESSAIM_MINING.md](docs/ESSAIM_MINING.md)**.

**nvdriver** is a clean-room, open-source Linux kernel driver for NVIDIA GPUs, written in `#![no_std]` Rust. It
builds `nvidia_rs.ko`, a drop-in replacement for NVIDIA's proprietary kernel driver that runs the **unmodified NVIDIA
userspace**: `libcuda.so`, `nvidia-smi`/NVML, NVENC/NVDEC, Vulkan/OpenGL, PyTorch, cuDNN, NCCL and `llama.cpp`.

**Contents:** [What is it about?](#what-is-it-about) ·
[Low-power & mining (`0.5.3`)](#essaim-os-low-power--mining-optimizations-053) ·
[What works today](#what-works-today) ·
[Build for your GPU](#build-nvdriver-for-your-gpu) · [How to contribute](#how-to-contribute) ·
[Documentation](#documentation) · [Credits](#credits)

---

## What is it about?

- **One open driver from Maxwell to Rubin.** Maxwell, Pascal and Volta are driven natively in Rust (pre-GSP);
  Turing through Blackwell and Rubin boot NVIDIA's GSP-RM firmware. The Rust core links into a thin Linux C shim; the
  kernel does not need `CONFIG_RUST`.
- **Exact behaviour of the stock driver.** Every RM control, UVM ioctl, page-table format and firmware protocol is
  derived from the released driver (`580.178.04`, plus driver profiles for `615.71.09` and later) and checked
  against it offline (unit tests, binary oracles, QEMU guests). Silicon checks cover the families the
  [matrix](docs/GPU_SUPPORT_MATRIX.md) marks as verified; Hopper, Blackwell 1 and Rubin are verified offline only so
  far. The rules for this are in [AGENTS.md](AGENTS.md) §1.
- **No artificial software locks.** P2P and Dynamic BAR1 on GeForce, unlimited NVENC sessions, ECC toggle without a
  reboot, unprivileged profiling, full compute on mining cards, clock and memory tuning. Full list:
  [docs/FEATURES.md](docs/FEATURES.md).
- **CUDA, 3D and the Linux desktop.** Compute and UVM, Vulkan/OpenGL, and display output for Wayland/X11 through
  `nvidia_rs_modeset.ko` and `nvidia_rs_drm.ko`, or the stock display modules through a bridge.

---

## Essaim OS Low-Power & Mining Optimizations (`0.5.3`)

All discrete Blackwell **`RTX 50xx`** GPUs (`GB202` RTX 5090, `GB203` RTX 5080 / 5070 Ti, `GB205` RTX 5070, `GB206` RTX 5060 Ti / 5060, `GB207` RTX 5050) and Turing–Ada GSP-RM GPUs share the unified GSP-RM `0x2080_e0af` (`PERF_LIMITS_SET_STATUS_V2`) frequency/voltage locks, R580/R620 shadow RUSD (`0x00de`) `hwmon` telemetry, R620 (`620.70.x`) NVML control translations, and the `mining_mode=1` WFI compute scheduler in **`0.5.3`**. Full architecture, per-generation `modprobe.d` profiles, `hwmon` sensor reference, and safe rollback instructions are documented in **[docs/ESSAIM_MINING.md](docs/ESSAIM_MINING.md)**.

| Parameter / RM Translation (`/sys/module/nvidia_rs/parameters/`) | `0.5.3` Behavior |
|---|---|
| `mining_mode=1` + `mining_timeslice_us` (`0644`, defaults `1` / `16384`; `essaim-agent` sets `65536`) | Dedicated realtime compute scheduler: forces `WFI` preemption on `0x2080_1210` (eliminating `CILP`/`GFXP` compute trap dips), assigns `Realtime` priority + `HIGH` runlist interleave + tunable `1 024..262 144 µs` TSG timeslices (`0xa06c_0103`), skips redundant `SET_INTERLEAVE_LEVEL` RPCs, disables `4 Hz` (`250 ms`) `gpu_nice` `rmapi_lock` polling, and silences `UVM open` kernel log spam. |
| R580/R620 shadow RUSD `hwmon` (`0x00de` + `SD-essaim-2`) & Blackwell hotspot guard | Subscribes `500 ms` GSP-RM DMA shadow RUSD telemetry with direct BAR0 `PTIMER` section age verification and `VALID_SOURCE_AGE` propagation (reducing 5 s+ monitor refreshes from `7` RPCs / `~7.0 ms` to `2` RPCs / `1.3–2.2 ms`, `-71 %`) and retires unpopulated Blackwell `temp2_input` (`>= 250 °C` sentinel) with periodic 64-poll retry. |
| Companion PCI `D3hot` + `mining_aspm_l1` (`0644`, default `0`; `essaim-agent` sets `2`) | Power-gates unbound/idle sibling NVIDIA PCI functions (`0x0403` HDMI Audio, `0x0c03` USB xHCI, `0x0c80` UCSI USB-C) into `D3hot` while decoupling active GPU `.0` ASPM (`0`: leave `.0` unchanged; `1`: opt-in `L1 \| CLKPM`; `2`: clear BIOS `L0s \| L1 \| CLKPM` on active `.0` links), paired with `enable_pcie_relaxed_ordering=1` and `wb_highorder_pool_mb` (`256 MB` via `essaim-agent`). |
| R620 fan speed & fan curve (`0x2080_8530` / `0x2080_c531` / `0x2080_852f`) | Translates R620/R595 `FAN_COOLER_GET_CONTROL` (`0x2080_8530`) and `FAN_COOLER_SET_CONTROL` (`0x2080_c531`) onto R580 GSP-RM (`nvmlDeviceSetFanSpeed_v2` / `nvmlDeviceSetDefaultFanSpeed_v2`), and mirrors `0x2080_852f` (`FAN_COOLER_GET_STATUS`) live to `/sys/class/hwmon` `pwm1` (`0–255`) and `fan1_input` (RPM). |
| R620 power limit & GDDR7 VRAM thermal (`0x2080_a61a` / `0x2080_e61b` / `0x2080_853a`) | Unlocks `nvidia-smi -pl <W>` (`PMGR_PWR_POLICY_GET/SET_CONTROL`) on R620 userspace and exposes GDDR7 VRAM junction temperature (`THERMAL_CHANNEL_GET_INFO` `0x2080_853a` -> `hwmon` `temp3_input` `mem`), alongside opt-in `hwmon_12vhpwr_pins=1\|2` `12V-2x6` rail telemetry. |
| `mem_clk_max_mhz` / `mem_clk_max_map` + `mem_clk_lock=1` (`0644`) | Locks GDDR6/GDDR6X/GDDR7 DRAM (`MCLK`, `CLK_DOMAIN_MCLK = 0x10`) `MIN == MAX` (`0x78` + `0x75` via `0x2080_e0af`), e.g. `810` or `0000:01:00.0=810` to drop `RTX 50xx` GDDR7 from `15 001 MHz` (`P0`) into `810 MHz` (`P5`). |
| `gpc_clk_max_mhz` / `gpc_clk_max_map` + `gpc_clk_lock=1` + `gpc_clk_offset_mhz` (`0644`) | Pins `GPCCLK` `MIN == MAX` (`0x79` + `0x76` via `0x2080_e0af`) at the lowest stable V/F voltage point, paired with `gpc_clk_offset_mhz` / `gpc_clk_offset_map` (and `mem_clk_offset_mhz` / `mem_clk_offset_map`) VF curve offsets (`0x2080_d031`). |
| `force_pcie_gen` / `force_pcie_gen_map` (`0644`) | Runtime-writable live PCIe Gen1–Gen5 upstream bridge + endpoint link retraining (`1` = `2.5 GT/s` Gen1 during compute/mining, `0` = automatic restore to native Gen4/Gen5). |
| `idle_pstate=1` + `idle_pstate_delay_s=2` (`0644`) | Steps idle headless GPUs down to `P8` (`180 MHz` core / `405 MHz` GDDR7 / `800 mV`) within `2 s` and wakes immediately on compute activity. |

### Live Silicon Benchmark — `2× NVIDIA GeForce RTX 5080` (`GB203`, Linux `6.12`, `pearlhash` `WildRig 1.0.16`)

Verified apples-to-apples comparison on identical `2× RTX 5080` (`GB203`) silicon running NVIDIA R620 (`620.70.10`) userspace on Linux `6.12`:

| Driver & Profile (`2× RTX 5080` `GB203`) | Core / GDDR7 Clocks | Sustained Hashrate (`2× GPU`) | Active Power & Efficiency | `P8` Idle (`2× GPU`) & Companion PCI | Kernel Module Footprint |
|---|---|---|---|---|---|
| Official `nvidia.ko` `620.70.10` (`2685 / 810 MHz`) | `2685 / 810 MHz` (`P5`) | `456.28 TH/s` avg (`453.6–457.6 TH/s`, `CILP` dips) | `372.7 W` · `1.224 TH/W` | `18.7 W` (GPU 0 HDMI audio stuck in `D0`) | `22.1 MB` |
| **`ESSAIM-OS/nvdriver 0.4.2` (`mining_mode=1`)** | `2685 / 810 MHz` (`P5`) | **`457.80 TH/s` avg** (`457.69–457.94 TH/s` rock-solid, **`+1.52 TH/s`**) | **`370.8–373.4 W`** · **`1.226–1.234 TH/W`** | **`18.1–19.2 W`** (both HDMI audio in **`D3hot`**) | **`14.9 MB` (`-32 %`)** |
| **`ESSAIM-OS/nvdriver 0.4.2` Eco (`2505 / +500 / mem 810`)** | `2505 / 810 MHz` (`838 mV`, `P5`, PCIe `Gen 1`) | **`422.6 TH/s`** | **`332.1 W`** (`166.0 W/GPU`) · **`1.272 TH/W`** | **`18.1–19.2 W`** (both HDMI audio in **`D3hot`**) | **`14.9 MB` (`-32 %`)** |

---

## What works today

| GPU family | Path | Status ([details](docs/PARITY_AND_UNLOCKS.md)) |
|---|---|---|
| **Volta** (GV100: Tesla V100, Quadro GV100, Titan V) | pre-GSP, native | Tesla V100: live silicon verified against stock (0-diff), head-to-head numbers in [PERFORMANCE.md](docs/PERFORMANCE.md); Quadro GV100 verified on silicon; Titan V not yet tested on silicon |
| **Ada Lovelace** (AD102–AD107: RTX 4060–4090, L4, L40) | GSP-RM | Live silicon verified on RTX 4060; Stage 2 desktop, video and HDMI audio on RTX 4060 |
| **Ampere** (GA100, GA102–GA107) | GSP-RM | Community-verified on silicon (RTX A4500, RTX 3080 Ti desktop) |
| **Turing** (TU102–TU117) | GSP-RM | Community-verified on silicon (RTX 2060, GTX 1650; RTX 2070 on stacked integration branches, not bare `master`) |
| **Blackwell 2** (GB202–GB207: RTX 50, RTX PRO Blackwell) | GSP-RM | Partial hardware coverage: boot, `nvidia-smi` and CUDA community-verified on `master` (RTX 5090, RTX 5080, RTX 5070 Ti, RTX 5060 Ti, RTX 5060); Vulkan and display in bring-up |
| **Pascal** (GP100–GP108) | pre-GSP, native | Partial hardware coverage |
| **Maxwell 1 / 2** (GM107/GM108, GM200–GM206) | pre-GSP, native | Partial hardware bring-up |
| **Hopper, Blackwell 1, Rubin** | GSP-RM | Wired and verified offline; no silicon yet |
| **Tegra** (Jetson AGX Xavier) | SoC | Offline HALs; silicon bring-up pending |

- **Per GPU and per feature** (core, CUDA, graphics, display): [docs/GPU_SUPPORT_MATRIX.md](docs/GPU_SUPPORT_MATRIX.md)
- **Performance vs. the proprietary driver:** [docs/PERFORMANCE.md](docs/PERFORMANCE.md)
- **Reports from real installs:** [docs/FIELD_REPORTS.md](docs/FIELD_REPORTS.md)
- **Not a daily desktop driver yet:** display output works on some Ampere and Ada cards, not on Pascal
- **What is still missing:** [docs/KNOWN_LIMITATIONS.md](docs/KNOWN_LIMITATIONS.md) and [docs/MILESTONES.md](docs/MILESTONES.md)

> [!WARNING]
> This is a kernel driver under active development. A failed bring-up can hang the machine or leave the GPU
> unusable until a power cycle. Test new hardware in a disposable VFIO VM first
> ([docs/GPU_BRINGUP_GUIDE.md](docs/GPU_BRINGUP_GUIDE.md)).

---

**Direct NVMe reads into VRAM:** The [NVMe-to-VRAM smoke test](tools/p2p_nvme_vram_smoke.c)
checks this path byte for byte. It requires a kernel with Linux 7.4's io_uring dma-buf buffer
registration, read access to the block device, and a working PCIe peer-to-peer path into GPU
BAR1. A successful dma-buf export alone does not verify that path. See
[#2274](https://github.com/nvdriver/nvdriver/issues/2274) for tested configurations and limits.

## Build nvdriver for your GPU

The step-by-step guide per distribution (Ubuntu/Debian, Arch/CachyOS, Fedora, NixOS, Secure Boot, upgrades,
rollback) is [docs/INSTALL.md](docs/INSTALL.md). This section shows which pieces your GPU needs.

### 1. Prerequisites

- Linux `x86_64` or `arm64` with the kernel headers (`/lib/modules/$(uname -r)/build`)
- Rust via `rustup` (the repository pins the toolchain and the `x86_64-unknown-none` target; on ARM64 run
  `rustup target add aarch64-unknown-none`)
- The NVIDIA userspace of the driver release you run (`libcuda.so`, `nvidia-smi`, ...)

### 2. What your GPU needs

| Your GPU | Driver path | Firmware | Desktop |
|---|---|---|---|
| Maxwell, Pascal | pre-GSP (native Rust) | pre-GSP firmware packs, extracted by `./install.sh` from the installed stock `580.178.04` package | see the [matrix](docs/GPU_SUPPORT_MATRIX.md) |
| Volta (GV100) | pre-GSP (native Rust) | `gv100.fw`, extracted by `./install.sh` from the same package, or by hand ([steps](docs/INSTALL.md#volta-gv100-on-bare-metal)) | Tesla V100: datacenter card, no display; Quadro GV100 / TITAN V: display scaffolding, scanout pending ([matrix](docs/GPU_SUPPORT_MATRIX.md)) |
| Turing, Ampere, Ada, Hopper, Blackwell | GSP-RM | stock `580.178.04` `gsp_*.bin`, copied by `./install.sh` from the installed stock package. Ada also needs four R580 boot files, see below | [Stage 1 or Stage 2](docs/DESKTOP.md) |

`./install.sh` does not download firmware: it extracts or copies it from the stock NVIDIA package on the machine.
Install the matching package first, or put the firmware in place yourself ([docs/INSTALL.md](docs/INSTALL.md)).

- **Ada boot files:** `bootloader-580.bin`, `booter_load-580.bin`, `booter_unload-580.bin` and `scrubber-580.bin` under
  `nvidia/ad102/`. If they are missing, `./install.sh` extracts them from the `580.178.04` kernel object, and stops if it
  finds none (set `GSP_RM_OBJECT`, [docs/MODULE_PARAMETERS.md](docs/MODULE_PARAMETERS.md#install--module-options)).
- **Newer driver releases:** a driver profile such as `615.71.09` boots **AD10x only**, but sets the RM interface of the
  whole module, and needs its own release's firmware ([docs/DRIVER_PROFILES.md](docs/DRIVER_PROFILES.md)).

### 3. Build and install

```sh
# Build nvidia_rs.ko and the companion modules (nvidia_rs_modeset.ko, nvidia_rs_drm.ko, nvidia_rs_peermem.ko)
make modules
# ARM64 / SBC PCIe boards (RK3588, Ampere Altra, Apple Silicon Linux)
ARCH=arm64 make modules

# Optional: the offline checks of the gate (unit, oracle, QEMU guest and kernel-hygiene checks)
sh tools/validate_all.sh --offline

# Install: firmware, /etc/modprobe.d/nvdriver.conf, udev rules, Secure Boot MOK signing
./install.sh
```

> [!CAUTION]
> `./install.sh` with `AUTOLOAD=1` also enables automatic tuning (`nvdriver-tune.service`) unless you pass
> `AUTO_TUNE=0`. On an idle V100 it tries higher memory and core clocks, during which a marginal card can panic or
> reset ([docs/AUTO_TUNE.md](docs/AUTO_TUNE.md)).
>
> The full `tools/validate_all.sh` (without `--offline`) ends with a live step that loads `nvidia_rs.ko` into the
> running kernel. Do not run it on a shared or personal machine ([CONTRIBUTING.md](CONTRIBUTING.md)).
>
> With Secure Boot on, `mokutil --sb-state` must work and a MOK key must be enrolled before `./install.sh`: the
> installer signs the modules only when it sees Secure Boot, but unloads the stock modules either way, and an unsigned
> replacement then fails to load. See [Step 3 of docs/INSTALL.md](docs/INSTALL.md#step-3--check-secure-boot-if-enabled).

The module options (clocks, HBM tuning, P2P, NVENC, hwmon, GSP-RM version) are in
[docs/MODULE_PARAMETERS.md](docs/MODULE_PARAMETERS.md).

### 4. Desktop

- **Stage 1:** `nvidia_rs.ko` and a bridge module, with the stock `nvidia-modeset.ko` and `nvidia-drm.ko` on top.
- **Stage 2:** `nvidia_rs.ko`, `nvidia_rs_modeset.ko` and `nvidia_rs_drm.ko`, with no stock module at all.

Setup, boot entries, the bridges and the way back to the stock driver are in [docs/DESKTOP.md](docs/DESKTOP.md). Read it
before you rely on the stock boot entry: an earlier install with `AUTOLOAD=1` blocks the stock modules.

---

## How to contribute

### 1. Where the project is going

Every GPU goes through the same steps, from the first offline check to a daily desktop. Each step is only taken
when the one before it works on that GPU. (The VFIO runner unbinds the GPU from its host driver and does not rebind it
afterwards; restore the binding yourself before the host uses that GPU again.)

```mermaid
flowchart LR
    A["Offline gate<br/>validate_all.sh --offline<br/><i>no GPU</i>"] --> B["QEMU guest<br/>EDU device<br/><i>no GPU</i>"]
    B --> C["Disposable VFIO VM<br/>run_vfio_guest.py<br/><i>real GPU in an isolated guest</i>"]
    C --> D["Bare-metal bring-up<br/>bringup=0..9 / GSP-RM boot"]
    D --> E["Runtime engines<br/>nvidia-smi, NVML, hwmon"]
    E --> F["CUDA and UVM<br/>parity vs. stock"]
    F --> G["3D<br/>Vulkan / OpenGL"]
    G --> H["Desktop Stage 1<br/>modeset bridge +<br/>stock display modules"]
    H --> I["Desktop Stage 2<br/>nvidia_rs_modeset +<br/>nvidia_rs_drm"]
```

The project milestones group this by architecture: [docs/MILESTONES.md](docs/MILESTONES.md).

### 2. Ways to help

- **Test on your GPU and report it.** A field report (setup, `dmesg`, results against the stock driver) is the most
  useful thing for a family that is not verified yet. Start in a VFIO VM: [docs/GPU_BRINGUP_GUIDE.md](docs/GPU_BRINGUP_GUIDE.md).
  Existing reports: [docs/FIELD_REPORTS.md](docs/FIELD_REPORTS.md).
- **Pick an open item** of a milestone ([docs/MILESTONES.md](docs/MILESTONES.md)) or an open issue.
- **Send a pull request.** Read [CONTRIBUTING.md](CONTRIBUTING.md) first. In short:
  - derive driver logic from the released driver first, never guess it ([AGENTS.md](AGENTS.md) §1);
  - keep the kernel-object rules: no `memcpy`/`memset`, no SIMD, stack frames `<= 1024` bytes
    (checked by `make modules`);
  - one topic per PR, signed off (`git commit -s`), reviewed by CodeRabbit before merge;
  - never run hardware experiments that can leave a GPU unusable without saying so ([AGENTS.md](AGENTS.md) §2).

---

## Documentation

- **[docs/ESSAIM_MINING.md](docs/ESSAIM_MINING.md)**: Essaim OS `0.5.3` low-power & mining architecture, DKMS/source build, per-GPU `modprobe.d` & sysfs reference (`RTX 50xx` through Pascal), `hwmon` sensors (R580 shadow RUSD, `VRAM` junction, `12V-2x6` rail, live `pwm1`/`fan1_input`), and safe rollback to `nvidia.ko`
- [docs/INSTALL.md](docs/INSTALL.md): install guide per distribution, Secure Boot, troubleshooting, rollback
- [docs/DESKTOP.md](docs/DESKTOP.md): Stage 1 and Stage 2 desktop, boot entries, bridges for the stock modules
- [docs/KNOWN_LIMITATIONS.md](docs/KNOWN_LIMITATIONS.md): what does not work yet
- [docs/TURING_GUIDE.md](docs/TURING_GUIDE.md): Turing (TU10x/TU11x) firmware, matching userspace, module options, verification
- [docs/GPU_SUPPORT_MATRIX.md](docs/GPU_SUPPORT_MATRIX.md): support per GPU and feature, results from open PRs, subsystem coverage
- [docs/PARITY_AND_UNLOCKS.md](docs/PARITY_AND_UNLOCKS.md): verification status per architecture, workload digests, unlocked restrictions
- [docs/PERFORMANCE.md](docs/PERFORMANCE.md): benchmarks against the proprietary driver, benchmark tools
- [Driver benchmark](docs/DRIVER_BENCHMARK.md): paired CUDA measurements on the same GPU and [community results](benchmarks/results/SUMMARY.md). Optional `--llm` tests download about 2 GB on the first run.
- [docs/FIELD_REPORTS.md](docs/FIELD_REPORTS.md): independent installs on real hardware
- [docs/FEATURES.md](docs/FEATURES.md): goals and the full feature and unlock list
- [docs/MODULE_PARAMETERS.md](docs/MODULE_PARAMETERS.md): module options, hwmon telemetry, live clock tuning
- [docs/GPU_BRINGUP_GUIDE.md](docs/GPU_BRINGUP_GUIDE.md): safe bring-up, VFIO VMs, `bringup=0..9` staging
- [docs/MILESTONES.md](docs/MILESTONES.md): milestones per target and their exit criteria
- [docs/DRIVER_PROFILES.md](docs/DRIVER_PROFILES.md): driver profiles for GSP-RM releases after `580`
- [docs/AUTO_TUNE.md](docs/AUTO_TUNE.md): per-GPU calibration with `nvdriver-tune`
- [docs/KERNEL_COMPAT.md](docs/KERNEL_COMPAT.md): kernel compatibility across Linux 5.15–7.3+
- [docs/REPLAY_TESTING.md](docs/REPLAY_TESTING.md): offline replay testing
- [docs/blog-nvidia-artificial-restrictions.md](docs/blog-nvidia-artificial-restrictions.md) and
  [reports/nvidia-580-artificial-restrictions-rea.md](reports/nvidia-580-artificial-restrictions-rea.md): the software locks in NVIDIA's closed driver
- [CONTRIBUTING.md](CONTRIBUTING.md), [AGENTS.md](AGENTS.md), [SECURITY.md](SECURITY.md): contributing, project rules, private vulnerability reports
- [HANDOFF.md](HANDOFF.md): engineering log and artifact digests

---

## Repository layout

```text
.
├── src/
│   ├── common/abi/           # Stable C/Rust ABI definitions (nv_rs_abi)
│   └── nvidia/
│       ├── src/              # Core #![no_std] Rust driver (nv_rs_core): gpu, mmu, fifo, rmapi, uvm
│       └── kernel/           # Linux kernel FFI & live GV100/GSP bring-up (nv_rs_kernel)
├── kernel-open/
│   ├── nvidia/               # Minimal Linux PCI/chardev/DMA/hwmon/dmabuf C shim -> nvidia_rs.ko
│   ├── nvidia-modeset/       # Standalone /dev/nvidia-rs-modeset module -> nvidia_rs_modeset.ko
│   ├── nvidia-drm/           # Standalone Linux DRM GEM/PRIME/KMS module -> nvidia_rs_drm.ko
│   ├── nvidia-peermem/       # Standalone GPUDirect RDMA peermem bridge -> nvidia_rs_peermem.ko
│   ├── uvm_bridge/           # 82-symbol version-aware UVM bridge -> nvidia_rs_uvm_bridge.ko
│   └── modeset_bridge/       # nvidia_get_rm_ops bridge -> nvidia_rs_modeset_bridge.ko
├── docs/                     # Install/bring-up guides, parity tables, assets & write-ups
├── tools/                    # Validation gate, Unicorn binary oracles, VFIO VM harness & parity suites
├── dkms.conf                 # DKMS packaging for automatic rebuilds across kernel upgrades
├── install.sh                # Installer with Secure Boot MOK signing support
└── uninstall.sh              # Reverses install.sh
```

---

---

## Maintainers

- **Eric Hartford (QuixiAI)** — founder
- **Chris Or**
- **Joshua Dorst**
- **Mike Biggerstaff**
- **Alexandre N**
- **LIghtJUNction**
- **Dino Vitale**

---

## Credits

- **[arikamidotnet](https://github.com/arikamidotnet)** & **[FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader)** (MIT): Live GV100 / Tesla V100 HBM2 memory-clock unlock (`0x98BC98` multicast HBMPLL coefficient programming, `PMC_BOOT_0` canary, PRI-ring write-only safety window, 16-partition lock + readback verification, and 36-bit hardware DRAM cycle-counter metering), along with the upstream research it credits (`cmpunlocker`, `170tune`, `CMP100-210`).
- **[Zagitta/gpu-unlock](https://github.com/Zagitta/gpu-unlock)** & **[JustAResearcher/gpu-unlock-ada](https://github.com/JustAResearcher/gpu-unlock-ada)**: Ada Lovelace (`AD10x`) pre-GSP SM Speed-Select (`SS0`/`SS1`) FP32-accumulate Tensor Core unlock research.
- **[Cinderella-Man/geforce-dynbar1-p2p](https://github.com/Cinderella-Man/geforce-dynbar1-p2p)** & **[tinygrad/open-gpu-kernel-modules](https://github.com/tinygrad/open-gpu-kernel-modules)**: Consumer GeForce Dynamic BAR1 P2P (`RMDynBar1P2PEnable`) & P2P unlock research.
- **[us4us/nvidia-open-gpu-kernel-modules](https://github.com/us4us/nvidia-open-gpu-kernel-modules)** & **[scottjg/nvidia-armsbc](https://github.com/scottjg/nvidia-armsbc)**: Mainline Linux `dma-buf` / P2PDMA export and non-coherent ARM64 SBC PCIe support inspiration.
- **[NVIDIA open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules)** (MIT/GPLv2): the open kernel-module sources of each release, the reference for the interfaces and behaviour `nvdriver` matches.
- **All contributors:** [github.com/nvdriver/nvdriver/graphs/contributors](https://github.com/nvdriver/nvdriver/graphs/contributors), and everyone who sent a field report.

---

## Star history

<a href="https://www.star-history.com/#nvdriver/nvdriver&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=nvdriver/nvdriver&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=nvdriver/nvdriver&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=nvdriver/nvdriver&type=Date" />
 </picture>
</a>
