# Fire TV Cube 2nd gen — agent brief

Read this first, then `docs/fire-cube/`. That folder is the knowledge base for building CoreELEC for this Fire Cube. Do not rediscover it from chat history.

## Goal

Reliable **wake from freeze (suspend-to-idle)** on a Fire TV Cube 2nd gen (`raven` / S922Z). The owner rarely uses the box and must not need to unplug it to wake.

Primary wake: projector CEC (`Image View On` / `Active Source` / routing). Backup: HDMI HPD rising.

## Hard limits (do not fight these)

- Bootloader **BL301 is encrypted**. `inject_bl301`, real mem-S3, and power-off CEC/IR/GPIO wake are **impossible**.
- Deepest sleep this hardware can actually resume from is **freeze** (`echo freeze > /sys/power/state`). Do not replace freeze with an idle-wait that leaves the box fully running.
- Never ship a freeze that cannot be exited without pulling power. Before enabling freeze, the kernel must have at least one working wake IRQ on **CPU0**.
- Do not mask `aocec`/`hdmitx` IRQs, unbind the last HID remote, power off CEC, or offline the CPU that owns those IRQs.

## Forbidden on this device

- `gpio_keypad` `KEY_POWER` + `pwr_ctrl_irq_set` (boot hang). Cube DTS already does `/delete-node/ gpio_keypad`.
- Fire Cube Toolbox **overclock** (green-LED loop).
- DTB pin numbers copied from `meson-g12a-gpio.h` (CE22 pinctrl is off-by-one).
- Remote freeze tests with no guaranteed wake path.

Prefer kernel PM wake in `common_drivers` over Toolbox shell hacks.

## Where the code lives

| Repo | Role | Work branch |
| --- | --- | --- |
| [AndroidCloned/CoreELEC](https://github.com/AndroidCloned/CoreELEC) (this tree; Origin mirror `androidclone/CoreELEC`) | Image build, pin `common_drivers` | `cube-cec-wake` off `coreelec-22` |
| [AndroidCloned/common_drivers](https://github.com/AndroidCloned/common_drivers) | **CEC/HPD/IR freeze-wake + Cube DTS** | `cube-cec-wake` (fork **before** Cube DTS edits) |
| [AndroidCloned/linux-amlogic](https://github.com/AndroidCloned/linux-amlogic) | Kernel tree; NO copies DTS from `common_drivers` | `cube-cec-wake` currently identical to `5.15.196_20260306` |

CE22 target: `PROJECT=Amlogic-ce DEVICE=Amlogic-no ARCH=aarch64`. Kernel 5.15. DTS file: `common_drivers/arch/arm64/boot/dts/amlogic/g12b_s922z_amazon_2nd_gen_cube.dts`. Image flavor: **Generic**.

## Current snapshot (2026-12-07 America/Denver)

- This `coreelec-22` tip: `1eda3d1a23` (2026-08-14) `kodi: bump package to 28c1b20d`.
- Official `CoreELEC/CoreELEC` `coreelec-22`: `3cb9597eaf` (2026-12-07) — **2230 commits ahead**, 0 behind. Fast-forward of stock `coreelec-22` is possible; `cube-cec-wake` is **not** a fast-forward (3 unique commits).
- Official stage: 22.0 Piers **rc2**. Local `distributions/CoreELEC/version` is still **beta1**.
- Do **not** drop the three `cube-cec-wake` commits when syncing. Rebase them onto a refreshed official `common_drivers` pin.

Details: [docs/fire-cube/STATUS.md](docs/fire-cube/STATUS.md), [docs/fire-cube/BUILD.md](docs/fire-cube/BUILD.md), [docs/fire-cube/SLEEP-WAKE.md](docs/fire-cube/SLEEP-WAKE.md).
