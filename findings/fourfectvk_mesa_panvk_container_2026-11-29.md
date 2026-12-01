# Mesa PanVK (FourFectVK patch set) on stock kbase inside droidspaces container — 2026-11-29

## Result
Upstream-derived Mesa PanVK runs on the Mali-G77 MC9 (gpu_id 0x90800011, kbase UAPI 11.13)
from the Debian 13 glibc container, presenting to X11 (Termux:X11, DISPLAY=127.0.0.1:0).

| Test | Result |
|---|---|
| raw kbase WRITE_VALUE job | PASS (needs SET_FLAGS=0; 1 → EINVAL) |
| vulkaninfo | Vulkan 1.3.363, driver panvk, Mesa 26.3.0-devel |
| compute dispatch (panvk_compute_test_g57) | PASS, 0x309 written |
| vkcube | renders correctly (textured, lit) |
| vkmark --winsys xcb | **score 147**, all scenes pass (~130-200 FPS) |

Previous hand-written v9 driver (findings/vkmark_vulkan_driver_milestone_2026-08-18.md): score 48.
FPS is nearly flat across scenes → likely present-bound (X11 path), not GPU-bound.

## Setup
1. `sudo mknod -m 666 /dev/mali0 c 10 273` (container has no node; lost on restart)
2. `refs/panvk-g99-jm` (Noysz FourFectVK) → `python3 tools/prepare_source.py --output ../mesa-fourfectvk`
   (base mesa feeadb5f, 45 patches, shallow fetch)
3. apt deps: python3-mako python3-yaml glslang-tools spirv-tools libllvmspirvlib-19-dev llvm-19-dev
   libclang-19-dev libclang-cpp19-dev libclc-19-dev libdrm-dev libx11-xcb-dev libxcb-*-dev libxrandr-dev
   libxshmfence-dev libwayland-dev wayland-protocols libelf-dev libzstd-dev; vulkan-tools vkmark
4. `meson setup build-linux --wrap-mode=nodownload -Dbuildtype=debugoptimized -Dvulkan-drivers=panfrost
   -Dgallium-drivers= -Dplatforms=x11 -Dbuild-tests=false -Dpanfrost-kmds=kbase,panthor -Db_ndebug=true
   -Dglx=disabled -Dgles2=disabled -Dopengl=false -Degl=disabled -Dgbm=disabled`
   `ninja -C build-linux src/panfrost/vulkan/libvulkan_panfrost.so`
5. Run with:
   `VK_ICD_FILENAMES=refs/mesa-fourfectvk/build-linux/fourfectvk_icd.json PAN_I_WANT_A_BROKEN_VULKAN_DRIVER=1`

## Known issues / next
- G77 (0x9080) missing from panfrost model table → "unknown Valhall" conservative defaults.
- Debian vkmark default winsys fails (ErrorExtensionNotPresent); use `--winsys xcb`.
- Next: add G77 model entry, investigate present path, try DXVK/Wine, GL via Zink.

## System install (release build) — same day
- Persistent node: `/etc/tmpfiles.d/mali0.conf` → `c /dev/mali0 0666 root root - 10:273`
  (systemd-tmpfiles-setup*.service are static, run every boot). Alternative: droidspaces
  `enable_gpu_mode=1` in container.config (untested; enable_hw_access=1 does NOT expose mali0).
- Local patch `patches/mesa/0001-g77-model-and-kbase-linux-optin.patch` on top of FourFectVK:
  - G77 model entry `PAN_PROD_ID(9,0,0)` (gpu_id 0x9080xxxx), G57 tilebuffer/rates.
  - v9 env gate skipped when built with `-DPAN_KMOD_KBASE_LINUX_OPTIN` (as Android builds do);
    `PANVK_V9_REQUIRE_OPTIN=1` restores it.
- `build-release`: `-Dbuildtype=release -Dstrip=true -Dc_args=-DPAN_KMOD_KBASE_LINUX_OPTIN
  -Dplatforms=x11,wayland`, installed to `/opt/fourfectvk` (22 MB .so vs 149 MB debug).
- ICD: `/etc/vulkan/icd.d/fourfectvk_icd.json`; Debian's panfrost_icd.json diverted with
  `dpkg-divert --local --rename` (→ panfrost_icd.json.debian). Undo: `dpkg-divert --rename --remove ...`.
- Clean env: vulkaninfo shows "Mali-G77 MC9" as GPU0 (llvmpipe GPU1); vkmark --winsys xcb score 138
  (147 earlier; within noise — every scene ~130-155 FPS, still present-bound).

## Second droidspaces container — 2026-12-01
- Container already exposes `/dev/mali0` + `/dev/dma_heap/mtk_*` as group `droidspaces-gpu`
  (gpu mode on); added user to that group + same tmpfiles 0666 fallback.
- Kernel kbase UAPI here reports **11.46** (was 11.13).
- Source: `git clone https://github.com/Noysz/panvk-g99-jm refs/panvk-g99-jm` (8dac76f), then prepare_source.py.
- **Required meson option missing from notes above:** `-Dpanfrost-kmds=panfrost,panthor,kbase`.
  Without it `HAVE_PAN_KMOD_KBASE` is undefined and jm/panvk_vX_gpu_queue.c fails for v6/v7.
- Build: `-Dbuildtype=release -Dstrip=true -Dprefix=/opt/fourfectvk -Dvulkan-drivers=panfrost
  -Dgallium-drivers= -Dplatforms=x11,wayland -Dc_args/-Dcpp_args=-DPAN_KMOD_KBASE_LINUX_OPTIN`.
- vulkaninfo on UAPI 11.46: Mali-G77 MC9, panvk, Vulkan 1.3.363 — works unchanged.
- System ICD: `/etc/vulkan/icd.d/fourfectvk_icd.json`; Debian panfrost_icd.json diverted
  (→ `.distrib` here). vkcube runs 200 frames clean; vkmark --winsys xcb **score 153**
  (138–147 in old container), all scenes 140–193 FPS — still flat, present-bound.

## Chromium WebGL — 2026-12-01
- Debian chromium 156 + `/etc/chromium.d/panvk-angle`: `--use-angle=vulkan --ignore-gpu-blocklist`.
- WebGL2 renderer: `ANGLE (ARM, Vulkan 1.3.363 (Mali-G77 MC9 (0x90800011)), panvk)`; shaded triangle
  renders correctly (readPixels + screenshot), sandbox on, normal GPU process, windowed on X11 too.
- `/dev/dri/card0` (mediatek-drm, 0600) made 0660 root:video via `/etc/tmpfiles.d/dri.conf`
  to silence Mesa WSI "Opening /dev/dri/card0 failed".
- Early GPU-process SIGSEGV (null fn ptr) runs were with `--no-sandbox` + leftover chromium procs;
  not reproducible afterwards, incl. `--enable-features=Vulkan`. Watch for it.
