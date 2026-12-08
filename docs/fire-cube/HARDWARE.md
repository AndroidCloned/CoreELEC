# Hardware — Fire TV Cube 2nd gen

## Identity

| Field | Value |
| --- | --- |
| Product | Amazon Fire TV Cube, 2nd generation |
| Codename | `raven` |
| SoC | Amlogic **S922Z** (G12B rev B, S922X-class with Dolby Vision/Audio licensed) |
| CPU | 4× A73 ~2.2 GHz + 2× A53 ~1.9 GHz |
| RAM | 2 GB DDR4 |
| Storage | 16 GB eMMC; **no SD card** |
| Video out | 1× HDMI |
| USB | 1× micro-USB 2.0 |
| IR | Internal receiver, IR extender, IR blasters |
| Ethernet | none |
| Boot | Unlocked bootloader required for USB CoreELEC |

Android DT id on the box: `g12brevb_raven_2g`. CoreELEC will not accept a DTB that does not use that `amlogic-dt-id`.

## CoreELEC device tree

On CE22 `Amlogic-no` the DTS lives in **`common_drivers`**, not in `linux-amlogic`:

`arch/arm64/boot/dts/amlogic/g12b_s922z_amazon_2nd_gen_cube.dts`

| Property | Value |
| --- | --- |
| `model` | Amazon Fire TV 2nd gen Cube |
| `coreelec-dt-id` | `g12b_s922z_amazon_2nd_gen_cube` |
| `amlogic-dt-id` | `g12brevb_raven_2g` |
| Include | `g12b_a311d_w400_linux.dts` + `coreelec_g12b_common.dtsi` |

Image flavor is **Generic** (`subdevice_config.sh` case `Generic` → `Generic_cfgload`). There is no Cube-specific u-boot subdevice.

Relevant DTS facts for PM work:

- `/delete-node/ gpio_keypad` — do not reintroduce GPIO power-key wake.
- `/delete-node/ bl30_manager` — no CoreELEC BL30 management on this board.
- `meson-remote { demod_enable; }` — IR is present; keep that IRQ.
- HDMI TX vendor string is Amazon / Fire TV Cube 2.
- Lightbar is `is31fl3236@3f` on I2C (addon `firecube_lightbar`).

## Bootloader / BL301

CoreELEC `inject_bl301` patches **BL30** so CEC/IR/GPIO can wake from **mem / power-off**. That path needs a matching unencrypted BL301 blob.

`projects/Amlogic-ce/packages/sysutils/inject_bl301/config/bl301.conf` has no Amazon / raven entry. Cube BL301 is **encrypted**. Therefore:

- `inject_bl301` cannot be used.
- Real mem-S3 and power-off CEC-IR-GPIO wake **cannot** be enabled.
- `config.ini` `remotewakeup=` / `decode_type=` comments that say “requires injected bl30 blob” do **not** apply here.

Best achievable sleep is kernel **freeze** (suspend-to-idle). The SoC stays powered; Linux freezes tasks and waits on IRQs.

## Pinctrl pitfall

Do not copy GPIO numbers from `meson-g12a-gpio.h` into CE22 Cube DTS. CE22 pinctrl numbering is **off-by-one** relative to that header. Wrong pins have already caused hangs. Prefer existing Cube DTS hog/pinctrl nodes and measured GPIO lines.

## Userspace addons already in this tree

- `projects/Amlogic-ce/packages/addons/script/firecube.toolbox` — [Pro-me3us/script.firecube.toolbox](https://github.com/Pro-me3us/script.firecube.toolbox). Useful for Cube-specific scripts. **Do not use Toolbox overclock** (green-LED loop). Prefer kernel PM over Toolbox sleep hacks.
- `projects/Amlogic-ce/packages/addons/service/firecube_lightbar` — LED bar.

## References

- [Fire TV 2nd gen Cube (s922z) — CoreELEC forum](https://discourse.coreelec.org/t/fire-tv-2nd-gen-cube-s922z/31516)
- [Generic devices wiki](https://wiki.coreelec.org/coreelec:devgeneric) (Amlogic-no, G12B / S922X family)
