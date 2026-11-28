# Nvidia RTX Laptop Linux Power Management

Get proper battery life on Linux laptops with NVIDIA RTX GPUs.

**TL;DR:** By default, NVIDIA GPUs stay awake and drain ~6W constantly. This
setup lets the GPU reach D3cold when idle, **doubling battery life** on hybrid
graphics laptops (tested: 20W → 10W idle). Intel drives the desktop; NVIDIA is
reserved for explicit CUDA work.

`setup.sh` is the source of truth. Every change it makes carries a comment
explaining why, what was tried and rejected, and how to undo it. This README
summarizes those comments.

## The Problem

Linux hybrid graphics laptops with NVIDIA RTX GPUs have poor battery life out
of the box. The GPU never enters deep sleep (D3cold) because:

1. **Desktop apps auto-select NVIDIA.** EGL, Vulkan and GStreamer each
   discover the NVIDIA driver and open the GPU, and so does GNOME's DRM probing.
2. **The NVIDIA driver has bugs.** CPU spin, GSP resume crashes, hibernate
   restore failures and firmware power-limit failures all need workarounds.
3. **Services hold the GPU open.** `nvidia-powerd` and `nvidia-settings` both
   do.
4. **TLP overrides runtime PM.** Its default `RUNTIME_PM_ON_AC=on` keeps
   devices awake on AC.

## Quick Start

```bash
git clone https://github.com/jvdillon/rtx-laptop-linux.git
cd rtx-laptop-linux
sudo ./setup.sh
# Reboot required
```

The script is idempotent and safe to rerun. It:
1. Installs the NVIDIA open driver from NVIDIA's CUDA repository if no driver
   is present. It never purges or replaces an existing driver.
2. Applies every workaround below.
3. Rebuilds every initramfs.
4. Prints post-reboot checks and the rollback commands for each workaround.

## What the Setup Does

### 1. Hide NVIDIA from desktop graphics and media discovery

`dpkg-divert` renames these files to `*.disabled`. The diversions survive
package upgrades; a plain rename does not.

| File | Effect |
|---|---|
| `/usr/share/glvnd/egl_vendor.d/10_nvidia.json` | No NVIDIA EGL |
| `/usr/share/vulkan/icd.d/nvidia_icd.json` | No NVIDIA Vulkan |
| `gstreamer-1.0/libgstnvcodec.so`, `libgsthip.so` | No NVIDIA/HIP GStreamer plugins |

**Lost capability:** NVIDIA-accelerated EGL/Vulkan graphics, and NVIDIA/HIP
acceleration inside GStreamer. CUDA is unaffected; it uses `libcuda` and
`/dev/nvidia*` directly.

Why each one: Chrome auto-selected NVIDIA through Vulkan, which triggered a
GSP crash on GC6 resume. GStreamer's plugin scan at login opened CUDA and
deadlocked in `RmInitAdapter`.

Older revisions renamed EGL to `90_nvidia.json`; setup migrates that diversion.

### 2. Select Mesa for GLX and PRIME

`setup.sh` owns one marked block in `/etc/environment`:

```bash
# BEGIN rtx-laptop-linux desktop policy
__NV_PRIME_RENDER_OFFLOAD=0
__GLX_VENDOR_LIBRARY_NAME=mesa
# END rtx-laptop-linux desktop policy
```

Each run rewrites the block and removes stray copies of these keys elsewhere
in the file. **Never** set `__EGL_VENDOR_LIBRARY_FILENAMES` there: it leaks a
host path into confined snaps, and they `SIGABRT` (observed with
`firmware-updater`). Setup deletes it if it is present.

### 2a. Install the Intel VA-API driver

With NVIDIA hidden, browser video decode runs on Intel, which needs the iHD
VA-API driver. Ubuntu does not install it, so setup installs
`intel-media-va-driver-non-free` and `vainfo`. Without it, Chrome loads
`libva`, finds no driver, and decodes on the CPU: a 1080p60 H.264 clip used
106% of a core, versus 36% with the driver (Chrome then reports
`VaapiVideoDecoder`). Restart Chrome after installing.

### 3. Block `nvidia_drm`

`modeset=0` was not enough. `nvidia_drm` still created `/dev/dri/card0`, and
GNOME held it open. No display connector is wired to NVIDIA, and CUDA does not
need DRM, so `/etc/modprobe.d/nvidia-kms.conf` blocks the module. Using the
same basename shadows the packaged `/usr/lib/modprobe.d/nvidia-kms.conf`:

```bash
blacklist nvidia_drm
install nvidia_drm /bin/false
```

### 4. Driver module options

| File | Option | Why |
|---|---|---|
| `nvidia-local.conf` | `NVreg_EnableNonblockingOpen=0` | `nv_open_q` spins at 20-70% CPU ([discussion 615](https://github.com/NVIDIA/open-gpu-kernel-modules/discussions/615)) |
| `nvidia-runtimepm.conf` | `NVreg_DynamicPowerManagement=0x02` | Fine runtime PM keeps D3cold. Coarse `0x01` deadlocked at boot; do not retry |
| `nvidia-profiling.conf` | `NVreg_RestrictProfilingToAdminUsers=0` | Lets non-root users run `nsys` and `ncu` |

Packaged options in `/usr/lib/modprobe.d/nvidia-graphics-drivers.conf` (S0ix,
video-memory preservation, kernel suspend notifiers) stay in effect. Setup
removes the old `/etc` copy of that file that shadowed them.

### 5. Runtime PM via udev and TLP

`/etc/udev/rules.d/80-nvidia-pm.rules` sets `power/control=auto` whenever the
NVIDIA 3D controller is added or rebound:

```bash
ACTION=="add|change|bind", SUBSYSTEM=="pci", ATTR{vendor}=="0x10de", ATTR{class}=="0x030200", ATTR{power/control}="auto"
```

If TLP is installed, setup sets `RUNTIME_PM_ON_AC="auto"` in `/etc/tlp.conf`.

Older revisions also installed `nvidia-wake.service`,
`nvidia-power-control.service` and a `nvidia-resume` drop-in. Setup removes all
three: they pushed extra transitions through the same failing firmware path,
and the udev rule already covers their job.

### 6. Services

| Unit | State | Why |
|---|---|---|
| `nvidia-persistenced` | as packaged | Its udev rule starts it even when disabled. With fine runtime PM it does not block D3cold (driver 620.70: GPU suspended while it held `/dev/nvidia0`) |
| `nvidia-powerd` | masked | See below |
| `nvidia-suspend`/`-hibernate`/`-resume` | disabled where installed | Older drivers only. Drivers 615.x and 620.x ship none and suspend through `NVreg_UseKernelSuspendNotifiers=1` |
| `nvidia-settings` autostart | hidden | Holds `/dev/nvidia*` open after login |

**`nvidia-powerd` (Dynamic Boost)** needs the SBIOS to expose the **NVPCF**
ACPI interface. This LG SBIOS does not, and asks the daemon to disable Dynamic
Boost:

```
ERROR! Client (presumably SBIOS) has requested to disable Dynamic Boost DC controller
```

When running, powerd polls the dead interface and floods the journal with
`PRH failed to update thermal limit`. Starting and stopping it has also left
the GPU stuck. Setup masks it rather than disabling it, because the driver
package's systemd preset re-enables disabled units on upgrade.

Masking ends the periodic flood, but the driver still logs PRH failures on its
own: a few at init and on D3cold wakes, and many more during GPU load. There
is no driver flag that disables the PlatformRequestHandler, and LG has no
newer BIOS than `A3ZJ3390`. Those remaining failures are what break thermald's
adaptive mode in section 7.

### 7. Run thermald Without `--adaptive` and Pin CPU Power Caps

**Symptom (2026-10-17, 23 days of uptime):** the desktop became nearly
unusable. All 16 cores sat at **400 MHz** under load with the package at 60°C.
A 10M-iteration Python loop took 3.77s; it should take about 0.35s.

**What was not the cause:** temperature (60°C, limit 105°C), TLP, the governor
(EPP `performance`, `max_perf_pct=100`, turbo on), and the HWP requests (cores
asked for max ratio 82).

**What was:** `IA32_PERF_LIMIT_REASONS` showed **PL2** as the active limit.
The firmware power caps in `intel-rapl-mmio:0` were far below the hardware
caps:

| Read at | PL1 (long-term) | PL2 (short-term) |
|---|---|---|
| first look | 26W | 0W |
| a few min later | 13W | 0W |
| one minute after a manual 45W write | 19W | 0W |

Ubuntu's `thermald` runs `--adaptive`, which executes the SBIOS DPTF policy
tables (`INTC1042` `data_vault`) and writes those caps. The policy lowers the
CPU budget when the GPU is busy, then waits for an all-clear from the NVIDIA
side. That side is the driver's PlatformRequestHandler, and it fails
constantly: `PRH failed to update thermal limit` appeared **3315 times** that
boot, more on days with heavy GPU use. Per Intel
[thermal_daemon#550](https://github.com/intel/thermal_daemon/issues/550),
adaptive mode clamps Core Ultra parts at 34–40°C with no thermal events even
without NVIDIA involved.

**Fix:**
- A drop-in runs thermald **without** `--adaptive`. It keeps its thermal-zone
  control but stops applying the SBIOS power policy. In a 55s trial, the caps
  were never overwritten.
- `rtx-laptop-cpu-power-caps.service` writes **PL1=28W** (Intel's base power
  for the Core Ultra 7 255H) and **PL2=64W** at boot and after every resume.
  A 45W PL1 reached 96°C under benchmark load, so it was rejected.
- Hosts without thermald or an `intel-rapl-mmio` package zone skip this
  section.

Results with thermald stopped and the caps pinned: clocks returned to
2.4–4.6 GHz, and the same loop took 0.32s. Idle draw stayed around 8W, because
the caps are ceilings; frequency scaling and C-states still save power at low
load. The CPU still throttles itself at TjMax−10 = 95°C and trips at 105°C.
Short PL2 bursts can briefly touch 105°C in this chassis. That is within spec;
lower `CPU_PL2_UW` in `setup.sh` if it matters.

**What adaptive mode did that is lost:** chassis-temperature limits based on
the `SEN1`/`SEN2` sensors, lower caps on battery, and CPU-yields-to-GPU budget
sharing. Expect a warmer chassis under sustained load.

```bash
# /etc/systemd/system/thermald.service.d/no-adaptive.conf
[Service]
ExecStart=
ExecStart=/usr/sbin/thermald --systemd --dbus-enable
```

### 8. Keep NVIDIA out of the initramfs

Loading NVIDIA before hibernate restore makes the kernel freeze a driver that
never finished initializing, which fails with `nv_pmops_freeze returns -5`.
Setup excludes `nvidia`, `nvidia-drm`, `nvidia-modeset`, `nvidia-uvm` and
`nvidia-peermem`, adds `i915` early so the LUKS prompt can display, and
rebuilds every image:

- **dracut** (Ubuntu 25.04+): `/etc/dracut.conf.d/nvidia-exclude.conf`,
  `/etc/dracut.conf.d/i915.conf`
- **initramfs-tools** (Ubuntu 24.04): hook
  `/etc/initramfs-tools/hooks/zz-exclude-nvidia`, plus `i915` in
  `/etc/initramfs-tools/modules`

References:
- https://bbs.archlinux.org/viewtopic.php?id=285508
- https://forums.developer.nvidia.com/t/preservevideomemoryallocations-systemd-services-causes-resume-from-hibernate-to-fail/233643

## Verification

`setup.sh` prints the full post-reboot checklist. The key checks are:

```bash
# "suspended" when no NVIDIA client is open
cat /sys/bus/pci/devices/0000:01:00.0/power/runtime_status

# no output
lsmod | grep '^nvidia_drm'

# lists "Intel iHD driver" and H.264/HEVC/VP9/AV1 VAEntrypointVLD
vainfo

# no "--adaptive"
ps -o args= -C thermald

# 28000000 and 64000000
cat /sys/class/powercap/intel-rapl-mmio:0/constraint_{0,1}_power_limit_uw

# about 8-12 W at idle
cat /sys/class/power_supply/BAT*/power_now | awk '{print $1/1000000 " W"}'
```

Running `nvidia-smi` or any CUDA call wakes the GPU on demand.

## Troubleshooting

### GPU won't enter suspended state

Check what's keeping it awake:
```bash
sudo fuser -v /dev/nvidia*
```

Common culprits are Electron apps (Discord, Slack, VS Code), OBS, and anything
that enumerates OpenCL devices: `/etc/OpenCL/vendors/nvidia.icd` is still
installed.

### CPU stuck at 400 MHz / desktop very laggy

Check the clocks and the firmware caps:
```bash
grep MHz /proc/cpuinfo
cat /sys/class/powercap/intel-rapl-mmio:0/constraint_{0,1}_power_limit_uw
ps -o args= -C thermald   # must not contain --adaptive
```
If PL1 is below 28W, PL2 is 0, or thermald is running with `--adaptive`, rerun
`sudo ./setup.sh` (see section 7).

### Hibernate resume fails

Check whether NVIDIA modules ended up in the initramfs:
```bash
lsinitramfs /boot/initrd.img-$(uname -r) | grep nvidia
```
If they appear, rerun `sudo ./setup.sh`; it rebuilds every image.

### Hybrid-sleep doesn't work

This is a known NVIDIA driver bug (`nv_restore_user_channels` fails). Use
suspend or hibernate instead.

## GPU detection

Setup auto-detects the NVIDIA GPU from sysfs: vendor `0x10de`, class
`0x030200` (3D controller). A MUX laptop running in dGPU-only mode reports
display-controller class `0x030000`. Setup exits in that mode, because this
policy assumes Intel drives the display.

## Enabling Profiling

Setup already allows non-root profiling through
`/etc/modprobe.d/nvidia-profiling.conf`. For `perf`-based tools, also run:

```bash
echo "kernel.perf_event_paranoid=2" | sudo tee /etc/sysctl.d/99-perf.conf
sudo sysctl -p /etc/sysctl.d/99-perf.conf
```

To add the CUDA toolkit to your `PATH` (`~/.bashrc`):

```bash
export PATH="/usr/local/cuda/bin${PATH:+:${PATH}}"
export LD_LIBRARY_PATH="/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}"
```

## References

- [NVIDIA Dynamic Power Management](https://download.nvidia.com/XFree86/Linux-x86_64/560.35.03/README/dynamicpowermanagement.html)
- [Arch Wiki: NVIDIA Tips](https://wiki.archlinux.org/title/NVIDIA/Tips_and_tricks#Preserve_video_memory_after_suspend)
- [Kernel PCI Power Management](https://www.kernel.org/doc/Documentation/power/pci.txt)
- [nv_open_q CPU spin bug](https://github.com/NVIDIA/open-gpu-kernel-modules/discussions/615)
- [thermald adaptive clamps Core Ultra](https://github.com/intel/thermal_daemon/issues/550)

## Tested On

- LG Gram Pro 16" 2025 (16Z90TR, Core Ultra 7 255H, RTX 5050 Laptop GPU), Ubuntu 26.04, 25.10 and 25.04, dracut
- Ubuntu 24.04 LTS supported (initramfs-tools)
- Sections 1–6 and 8 should apply to any hybrid laptop with an RTX 20-series
  or newer GPU and Intel graphics. Section 7 is specific to firmware whose DPTF
  policy misbehaves with NVIDIA's PRH failures.

## License

Apache 2.0
