# Status snapshot

Recorded **2026-12-07** (America/Denver). Re-check SHAs before rebasing; official `coreelec-22` moves daily.

## What this fork is

AndroidCloned CoreELEC tracks official `coreelec-22` and adds **one** feature branch, `cube-cec-wake`, whose only CoreELEC delta is pinning `common_drivers` at the Cube freeze-wake fork.

## SHAs

| Tree | Ref | SHA | Date | Note |
| --- | --- | --- | --- | --- |
| This repo / `origin/coreelec-22` | `coreelec-22` | `1eda3d1a23` | 2026-08-14 | `kodi: bump package to 28c1b20d` |
| This repo | `cube-cec-wake` | `c4e3657cd7` | 2026-08-14 | 3 commits on top of `1eda3d1a23` |
| Official | `CoreELEC/CoreELEC` `coreelec-22` | `3cb9597eaf` | 2026-12-07 | `ap6xxx-aml: bump package to 0d900987` |
| Official version file | `distributions/CoreELEC/version` | 22.0 Piers **rc2**, addon `22.0.13` | | Local file is still **beta1** / `22.0.10` |
| Official linux pin | `linux/package.mk` | `49a519a4ce` | | Local: `799e6a3d79` (`5.15.196_20260306`) |
| Official `common_drivers` pin | | `879e1ec97d` | | Local stock: `f4b4897b`; cube-cec-wake: `d676f53c5d` |

Counts vs official `coreelec-22`: this `coreelec-22` is **0 ahead / 2230 behind** (fast-forward possible). `cube-cec-wake` is **3 ahead / 2230 behind** (rebase required).

## `cube-cec-wake` CoreELEC commits (keep these)

1. `b16b61c074` — `common_drivers: use AndroidCloned cube-cec-wake aocec freeze wake`
2. `6775f68880` — pin HPD + IR freeze-wake (`8f2808b`)
3. `c4e3657cd7` — pin s2idle detection fix (`d676f53`)

## `common_drivers` `cube-cec-wake` commits (re-apply after syncing the official pin)

1. `57537c8bfb` — CEC RX ISR `pm_wakeup_hard_event`, save LA, CPU0
2. `8f2808b7c5` — HDMI HPD rising + meson-ir ISR wakeup, `IRQF_NO_SUSPEND`, CPU0
3. `d676f53c5d` — `is_pm_s2idle_mode()` → `pm_suspend_target_state`

`linux-amlogic` `cube-cec-wake` has **no unique commits**. Kernel PM that does not belong in `common_drivers` would start there.

## Not done / next work for a new chat

1. **Sync bases.** Fast-forward AndroidCloned `coreelec-22` to official `3cb9597eaf` (or whatever `coreelec-22` is at then). Update `linux-amlogic` and `common_drivers` default branches to the SHAs official CE22 pins.
2. **Rebase Cube patches.** Replay the three `common_drivers` commits onto official `879e1ec97d` (or newer). Resolve CEC/HPD/IR/PM conflicts carefully; `is_pm_s2idle_mode()` is the load-bearing bugfix.
3. **Re-pin.** Point CoreELEC `cube-cec-wake` `package.mk` at the new AndroidCloned `common_drivers` SHA. Keep `PKG_URL` on AndroidCloned until the patches are upstream.
4. **Build** Generic `Amlogic-no` (`BUILD.md`) and install on USB.
5. **Prove wake** before enabling freeze by default: CEC from the projector, then HPD, IRQs on CPU0 (`SLEEP-WAKE.md`).
6. Only then consider shipping freeze as the sleep path. Never a freeze that requires a power pull.

## Sync policy

- Do not merge official CE22 into `cube-cec-wake` in a way that **drops** the AndroidCloned `common_drivers` URL.
- Do not reset `cube-cec-wake` to official `coreelec-22`.
- Cube DTS edits: branch from current official `common_drivers`, then cherry-pick wake commits (or vice versa), never edit DTS only on the stale Aug 2026 pin if the goal is a current image.

## Last conversation before this KB

A prior chat asked whether this clone was synced to main. Answer then (Aug 2026): 110 commits behind. **Now (Dec 2026): 2230 commits behind.** Official picked up 22.0 Piers rc1/rc2, many LibreELEC merges, and a new `common_drivers` / linux pin. Treat the Aug `cube-cec-wake` patches as **the feature**, not as a complete current OS.
