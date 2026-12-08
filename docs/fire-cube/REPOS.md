# Repositories and branches

GitHub is the source of the forks. Origin (`androidclone/…`) mirrors them for Cursor.

## Trees

| GitHub | Origin | Default branch | Why it exists |
| --- | --- | --- | --- |
| [AndroidCloned/CoreELEC](https://github.com/AndroidCloned/CoreELEC) | `androidclone/CoreELEC` | `coreelec-22` | Image, packages, pins `linux` + `common_drivers` |
| [AndroidCloned/common_drivers](https://github.com/AndroidCloned/common_drivers) | `androidclone/common_drivers` | `5.15.196_20260225` | Amlogic out-of-tree drivers **and CE22 DTBs** |
| [AndroidCloned/linux-amlogic](https://github.com/AndroidCloned/linux-amlogic) | `androidclone/linux-amlogic` | `5.15.196_20260306` | Vendor 5.15 kernel. Cube DTS is **not** here on NO |

Upstream (do not push Cube work here unless submitting a PR):

- [CoreELEC/CoreELEC](https://github.com/CoreELEC/CoreELEC) `coreelec-22`
- [CoreELEC/common_drivers](https://github.com/CoreELEC/common_drivers)
- [CoreELEC/linux-amlogic](https://github.com/CoreELEC/linux-amlogic)

## Work branches — always `cube-cec-wake`

Fork `common_drivers` **before** any Cube DTS edit. Then point CoreELEC at that fork.

| Repo | `cube-cec-wake` vs its CE22-era base (as of 2026-12-07) |
| --- | --- |
| CoreELEC | 3 commits ahead of local `coreelec-22` (`1eda3d1a23`). Only change: `common_drivers/package.mk` URL + SHA |
| common_drivers | 3 commits ahead of `5.15.196_20260225` (`f4b4897b`). CEC/HPD/IR/PM freeze-wake |
| linux-amlogic | **Identical** to `5.15.196_20260306` (`799e6a3d`). No Cube delta yet |

CoreELEC `cube-cec-wake` pin:

```
PKG_VERSION="d676f53c5d30e7dc7df021503e44846c5d6cab53"
PKG_URL="https://github.com/AndroidCloned/common_drivers/archive/${PKG_VERSION}.tar.gz"
```

Stock `coreelec-22` in this clone still has:

```
PKG_VERSION="f4b4897b7461265db83e1dc172a379d05d4e1b9c"
PKG_URL="https://github.com/CoreELEC/common_drivers/archive/${PKG_VERSION}.tar.gz"
```

Official CE22 (2026-12-07) has moved the pin to `CoreELEC/common_drivers` `879e1ec97d` and linux to `49a519a4ce`. Syncing means: update bases, **re-apply** the three driver commits, then re-pin.

## What lives where (CE22 / Amlogic-no)

| Change | Tree | Path |
| --- | --- | --- |
| Cube DTS | `common_drivers` | `arch/arm64/boot/dts/amlogic/g12b_s922z_amazon_2nd_gen_cube.dts` |
| CEC freeze wake | `common_drivers` | `drivers/media/cec/hdmi_ao_cec.c` |
| HDMI HPD freeze wake | `common_drivers` | `drivers/media/vout/hdmitx20/` |
| IR freeze wake | `common_drivers` | `drivers/input/ir/meson_ir_main.c` |
| `is_pm_s2idle_mode()` | `common_drivers` | `drivers/pm/gx_pm.c` |
| Kernel config | CoreELEC | `projects/Amlogic-ce/devices/Amlogic-no/linux/linux.aarch64.conf` |
| Driver SHA pin | CoreELEC | `projects/Amlogic-ce/packages/linux-drivers/amlogic/common_drivers/package.mk` |
| Kernel SHA pin | CoreELEC | `projects/Amlogic-ce/packages/linux/package.mk` (`PKG_URL` CoreELEC/linux-amlogic) |
| DTB packing | CoreELEC | `projects/Amlogic-ce/devices/Amlogic-no/bootloader/dtb.conf` |
| Generic boot | CoreELEC | `devices/Amlogic-no/bootloader/subdevice_config.sh` (`Generic`) |

`linux/package.mk` `post_unpack` copies the unpacked `common_drivers` tree into `linux-*/common_drivers`. DTS compile is `KERNEL_MAKE_EXTRACMD="dtbs"` from that overlay. A DTS-only change still needs a `common_drivers` bump **and** a linux rebuild (linux unpacks drivers).

Older CE (`Amlogic-ng`, kernel 4.9) kept Cube DTS in `linux-amlogic`. Do not put CE22 Cube DTS there unless NO packaging changes.

## How CoreELEC consumes the forks

`projects/Amlogic-ce/packages/linux/package.mk`:

- `PKG_VERSION` / `PKG_URL` → `github.com/CoreELEC/linux-amlogic` (or AndroidCloned if you change it)
- `PKG_DEPENDS_UNPACK="bl30 common_drivers"`
- `post_unpack` copies `common_drivers` into the kernel tree

To use AndroidCloned linux as well, change `PKG_URL` the same way `cube-cec-wake` already changed `common_drivers`.

## Other AndroidCloned repos (not this project)

`KB16B-02`, `zmk-keyboard-toucan`, `DataCrack-android-build` are unrelated.
