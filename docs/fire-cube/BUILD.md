# Building CoreELEC for the Fire Cube

## Target

```
PROJECT=Amlogic-ce
DEVICE=Amlogic-no
ARCH=aarch64
DISTRO=CoreELEC
```

Those are also the defaults in `config/options` on this tree. Still pass them so a new environment cannot silently build `Amlogic-ng`.

- Kernel: Amlogic vendor **5.15** (`LINUX="amlogic-5.15"`), clang, `Image.lzo` wrapped as Android `kernel.img`
- Image flavor: **Generic** (USB boot, unlocked Cube bootloader)
- DTB name on the USB `COREELEC` partition / `device_trees/`: `g12b_s922z_amazon_2nd_gen_cube.dtb`
- Output: `target/`

Official compile notes: [CoreELEC build-system wiki](https://wiki.coreelec.org/coreelec:build_ce) (Ubuntu **24.04** for CE22, ~50 GB, several hours). Docker: `tools/docker/README.md`.

## Host

- Ubuntu 24.04 (or `tools/docker/noble`)
- Not root, no spaces in the path
- `./scripts/checkdeps` then install whatever it lists
- `git`, `make`, `gcc`, `python3`, plus the rest of `build-essential`

Do not build as root (`config/options` aborts).

## Branches to check out

1. CoreELEC: `cube-cec-wake` (or rebase it onto a synced `coreelec-22` first — see [STATUS.md](STATUS.md))
2. `common_drivers`: `cube-cec-wake` — this is what `package.mk` must download
3. `linux-amlogic`: only if you change kernel code; DTS/CEC wake are in `common_drivers`

Confirm the pin before a long build:

```
grep -E 'PKG_VERSION|PKG_URL' \
  projects/Amlogic-ce/packages/linux-drivers/amlogic/common_drivers/package.mk \
  projects/Amlogic-ce/packages/linux/package.mk
```

`common_drivers` `PKG_URL` must be `https://github.com/AndroidCloned/common_drivers/archive/${PKG_VERSION}.tar.gz` while Cube wake patches are not upstream.

## Full image

```bash
PROJECT=Amlogic-ce DEVICE=Amlogic-no ARCH=aarch64 make image
```

`make` / `make release` produces the `.tar` update. `make image` produces the disk image used to flash USB.

Docker equivalent:

```bash
docker build --pull -t coreelec tools/docker/noble
docker run --rm -v "$(pwd)":/build -w /build -it \
  -e PROJECT=Amlogic-ce -e DEVICE=Amlogic-no -e ARCH=aarch64 \
  coreelec make image
```

## Iterate on kernel / common_drivers without a 1-hour rebuild

`common_drivers` is unpacked into the linux build dir. Patches under `projects/Amlogic-ce/devices/Amlogic-no/patches/common_drivers/` are easy to miss; the reliable loop is:

1. Change files in the unpacked linux tree  
   `build.CoreELEC-Amlogic-no.aarch64-22/build/linux-<sha>/common_drivers/...`
2. Drop the linux stamp and rebuild the package:

```bash
rm -f build.CoreELEC-Amlogic-no.aarch64-22/.stamps/linux/build_target
PROJECT=Amlogic-ce DEVICE=Amlogic-no ARCH=aarch64 ./scripts/build linux
```

3. Kernel image:  
   `build.CoreELEC-Amlogic-no.aarch64-22/build/linux-<sha>/arch/arm64/boot/Image.lzo`  
   Copy to the device as `kernel.img` on the CoreELEC boot partition and reboot.

4. When the change is good, commit it on `AndroidCloned/common_drivers` `cube-cec-wake`, then set `PKG_VERSION` in CoreELEC `common_drivers/package.mk` to that full 40-char SHA (`STANDARDS.md`).

Forum context: [How to develop for NO without excessive build times](https://discourse.coreelec.org/t/how-to-develop-for-no-effectively-without-excessive-build-times/57722).

## DTS-only

Cube DTS is compiled as part of `linux` `dtbs`. After editing the `.dts` in `common_drivers` (or in the unpacked linux `common_drivers/arch/arm64/boot/dts/amlogic/` copy):

```bash
PROJECT=Amlogic-ce DEVICE=Amlogic-no ARCH=aarch64 ./scripts/build linux
```

Installed DTBs: `usr/share/bootloader/device_trees/*.dtb` inside the image. On a running Generic USB install they appear under `/flash/device_trees/` (or the CoreELEC partition `device_trees/`).

Do not invent pin numbers from `meson-g12a-gpio.h`. See [HARDWARE.md](HARDWARE.md).

## Install on the Cube

1. Unlocked bootloader (required for USB boot).
2. Flash the Generic `Amlogic-no` image to USB.
3. Put/keep `g12b_s922z_amazon_2nd_gen_cube.dtb` as the selected device tree (CoreELEC Settings → device tree, or copy over `dtb.img` / kernel as you already do for Generic).
4. For kernel-only tests, replace `kernel.img` on the CoreELEC partition; DTB is packed with that kernel build’s `device_trees/`.

`inject_bl301` / `ceemmc` internal-install BL301 injection is **not** a Cube wake strategy. USB Generic is the supported path for this work.

## Addons

```bash
PROJECT=Amlogic-ce DEVICE=Amlogic-no ARCH=aarch64 \
  ./scripts/create_addon firecube.toolbox
```

Toolbox overclock is forbidden on this box. Lightbar: `firecube_lightbar`.

## Sanity before calling a freeze build “done”

See [SLEEP-WAKE.md](SLEEP-WAKE.md). If CEC/HPD IRQs are not on CPU0, do not freeze.
