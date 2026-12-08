# Sleep and wake — freeze only

## Target behavior

```
echo freeze > /sys/power/state
```

That is Linux suspend-to-idle (`s2idle`). Tasks freeze, CPUs idle, selected IRQs can abort freeze.

It is **not**:

- `mem` / suspend-to-RAM (needs working BL301 / PSCI mem path this box does not have)
- Android-style power-off + CEC/IR GPIO wake via BL30
- An idle loop or Kodi screensaver that leaves the box fully running

Never enable freeze in a build that cannot resume without pulling the HDMI/USB/power cable.

## Wake sources (priority)

1. **Projector CEC RX** — `Image View On`, `Active Source`, routing. ISR must abort freeze.
2. **HDMI HPD rising** — projector/display hotplug 0→1. Backup if CEC is quiet.
3. **meson-remote IR** — extra path; not a substitute for CEC/HPD.

All of these IRQs must stay on **CPU0**. Fire Cube Toolbox freeze offlines CPU1–5. An IRQ affine to a parked CPU never fires, and the box is bricked until power is pulled.

## Why stock Amlogic drivers fail

On `common_drivers` as of the Aug 2026 pin:

- `IRQF_NO_SUSPEND` already ran `cecb_isr` during freeze, but the RX path only queued a **frozen workqueue** and never called `pm_wakeup_hard_event()`.
- `is_pm_s2idle_mode()` compared a **local `pm_state` that was never written**, so freeze-specific CEC/HPD/IR code never ran.
- IRQs were not pinned to CPU0, so Toolbox freeze parked the CPU that owned them.

## Patches already on `AndroidCloned/common_drivers` `cube-cec-wake`

Three commits on top of `f4b4897b` (the CE22 pin as of 2026-08-14):

| SHA | What |
| --- | --- |
| `57537c8bfb` | `aocec`: abort s2idle from CEC RX in ISR; save logical address before freeze restore; pin CEC IRQs to CPU0 |
| `8f2808b7c5` | `hdmitx` HPD rising + `meson-remote` ISR wakeup; `IRQF_NO_SUSPEND`; CPU0 affinity |
| `d676f53c5d` | `gx_pm.c`: `is_pm_s2idle_mode()` uses `pm_suspend_target_state == PM_SUSPEND_TO_IDLE`; pin aocec at probe |

Files:

- `drivers/media/cec/hdmi_ao_cec.c`
- `drivers/media/vout/hdmitx20/hdmi_tx_main.c`
- `drivers/media/vout/hdmitx20/hw/hdmi_tx_hw.c`
- `drivers/input/ir/meson_ir_main.c`
- `drivers/pm/gx_pm.c`

CEC freeze helpers sit behind `CEC_FREEZE_WAKE_UP`. Keep that define on.

On suspend, CEC must `cec_save_pre_setting()` **before** `cec_restore_pre_setting()`. Otherwise `AO_DEBUG_REG1` can be empty and freeze RX stops ACKing.

## Kernel config (Amlogic-no)

`projects/Amlogic-ce/devices/Amlogic-no/linux/linux.aarch64.conf`:

- `CONFIG_SUSPEND=y`, `CONFIG_PM_SLEEP=y`
- `# CONFIG_HIBERNATION is not set`
- `CONFIG_AMLOGIC_GX_SUSPEND=y`
- `CONFIG_CPU_IDLE=y`

systemd: `projects/Amlogic-ce/filesystem/usr/lib/systemd/sleep.conf.d/sleep.conf` disables hibernate (`HibernateMode=false`). That is correct.

## Forbidden experiments

| Action | Why |
| --- | --- |
| `gpio_keypad` + `KEY_POWER` + `pwr_ctrl_irq_set` | Boot hang on this board. DTS already deletes `gpio_keypad`. |
| Toolbox overclock | Green-LED loop; box does not come back cleanly. |
| Mask `aocec` / `hdmitx` IRQs | Removes the only freeze-exit paths. |
| Unbind last HID remote | Can leave no input and no IR wake. |
| Power off CEC in userspace before freeze | Projector cannot wake the box. |
| Offline CPU0, or freeze without pinning wake IRQs to CPU0 | IRQs land on offlined CPUs. |
| Enable freeze for a remote test with no proven wake | Owner has to unplug. |

## On-device checks (after a build, before calling freeze done)

```sh
# CEC adapter alive
cat /sys/kernel/debug/cec/cec0/status

# HDMI link
cat /sys/class/drm/card0-HDMI-A-1/status

# Who owns the IRQs (must be CPU0 / cpu 0)
grep -E 'cec|hdmi|remote' /proc/interrupts

# Confirm freeze target, then a short freeze with projector-on as the wake
cat /sys/power/state   # should list freeze
```

If `/proc/interrupts` shows aocec/hdmitx/meson-ir on CPU1–5, **do not freeze**.

## Design preference

Kernel PM in `common_drivers` first. Toolbox shell workarounds only as diagnostics, never as the shipped sleep path.
