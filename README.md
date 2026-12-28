# NVIDIA 470.256.02 — Personal Fork for Linux Mint 27

Personal-use fork of [`joanbm/nvidia-470xx-linux-mainline`](https://github.com/joanbm/nvidia-470xx-linux-mainline) tailored for **Linux Mint 27 (X11)** on my own desktop. Not an official release or general-purpose build — provided as-is for personal testing only.

## Target PC

* **OS:** Linux Mint 27 (Ubuntu 26.04 LTS base, Cinnamon X11 session)
* **Kernel:** Linux `7.0.x` (`7.0.56-generic`)
* **CPU:** 2nd Gen Intel Core i3
* **RAM:** 4 GB
* **GPU:** NVIDIA GeForce GT 710 (2 GB DDR3)
* **Storage:** 240 GB SATA SSD
* **Display Server:** X11 (Wayland is not used as it is not supported)

## Changes in This Fork

* **`patches/nvidia-470xx-fix-uvm-flex-arrays.patch`** — Switches three trailing `[0]` arrays to C99 `[]` in `uvm_kvmalloc.c`, `uvm_mmu.h`, and `uvm_pmm_gpu.c` to address `UBSAN: array-index-out-of-bounds` warnings on `CONFIG_UBSAN_BOUNDS_STRICT=y` kernels.
* **`patches/nvidia-470xx-objtool-wrapper-objects.patch`** — Keeps per-object `objtool` enabled for open-source wrapper objects (`NVIDIA_OBJECTS` / `NVIDIA_MODESET_OBJECTS`) in `Kbuild` when `CONFIG_X86_KERNEL_IBT` or `CONFIG_KLP_BUILD` is set, avoiding `Unpatched return thunk in use` (`__warn_thunk`) warnings without touching binary blobs.
* **`patches/nvidia-470xx-fix-linux-7.4.patch`** — Updates `atomic_create_state` on Linux `7.4+` to allocate the full `nv_drm_plane_state` / `nv_drm_crtc_state` structs via `nv_drm_calloc()` and initialize `base` with `__drm_atomic_helper_*_state_init()`. Inactive on `7.0.x`, which keeps `.reset`.
* **`extract_and_patch`** — Applies both new patches right after `disable-objtool-override.patch` while keeping `NVIDIA_470XX_APPLY_STAGING_PATCHES` off by default.
* **`.github/workflows/buildtest.yml`** — Sets `fail-fast: false` and removes `mainline` (`7.5-rc0`) so CI validates `legacy`, `stable`, `ubuntu-devel`, and `xanmod_clang` without unrelated `7.5-rc0` failures canceling them.

## Current Status

* **CI compile checks:** Passing on `legacy`, `stable`, `ubuntu-devel`, and `xanmod_clang`. None of these CI containers matches Mint 27's exact `7.0.13-generic` headers, so green checks only confirm compilation on those targets.
* **Runtime testing:** Pending verification on Linux Mint 27 (`7.0.13-generic`).
* **Scope & limits:** X11 is required — Wayland and rolling-release `xorg-server 26.1+` break closed-source `470xx`. Experimental `patches/staging/` fixes (`7.5-rc0`) stay disabled by default.

## Quick Setup (Linux Mint 27)

1. Take a **Timeshift** snapshot first. Try Linux Mint's built-in **Driver Manager** on X11 before using this fork.
2. Clone and test-compile against your active kernel headers:
   ```bash
   git clone [https://github.com/Quarkin/nvidia-470xx-linux-mainline.git](https://github.com/Quarkin/nvidia-470xx-linux-mainline.git)
   cd nvidia-470xx-linux-mainline
   ./buildtest
   ```
3. Blacklist conflicting in-tree drivers and rebuild initramfs (turn off Secure Boot or enroll a MOK key):
   ```bash
   sudo install -Dm644 /dev/stdin /usr/lib/modprobe.d/nvidia-470xx-linux-mainline.conf <<'END'
   blacklist nouveau
   blacklist nova_core
   blacklist nova_drm
   END
   sudo update-initramfs -u
   ```
4. Switch to a TTY (`Ctrl+Alt+F3` or `sudo systemctl isolate multi-user.target`), log in, run `./install --dkms`, and reboot.
5. Check the result after rebooting into X11:
   ```bash
   echo "$XDG_SESSION_TYPE"
   lsmod | grep -E 'nouveau|nova'
   dkms status
   nvidia-smi
   sudo journalctl -k -b | grep -iE 'UBSAN: array-index-out-of-bounds|Unpatched return thunk|__warn_thunk'
   ```

## Credits

* Base patches and scripts: [`joanbm/nvidia-470xx-linux-mainline`](https://github.com/joanbm/nvidia-470xx-linux-mainline)
* Driver archive: `NVIDIA-Linux-x86_64-470.256.02.run` (NVIDIA Corporation)
