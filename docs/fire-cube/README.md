# Fire TV Cube 2nd gen CoreELEC knowledge base

This folder is the hand-off for a new chat. The device is a Fire TV Cube 2nd gen (Amazon `raven`, Amlogic S922Z) running CoreELEC 22 Generic (`Amlogic-no`).

Start with [../AGENTS.md](../AGENTS.md), then these pages:

| File | What it is |
| --- | --- |
| [HARDWARE.md](HARDWARE.md) | Box identity, DTB IDs, ports, BL301 limit |
| [SLEEP-WAKE.md](SLEEP-WAKE.md) | Freeze-only sleep, CEC/HPD/IR wake, forbidden tests |
| [REPOS.md](REPOS.md) | Forks, branches, which tree owns which files |
| [BUILD.md](BUILD.md) | How to build Generic `Amlogic-no` images and iterate on kernel/DTB |
| [STATUS.md](STATUS.md) | What is already done, how far behind official CE22 we are, next work |

## One-sentence product goal

The owner almost never uses the Cube. Sleep must be real freeze, and the projector (CEC, with HDMI HPD as backup) must wake it so nobody has to pull power.

## Do not lose

- Work on `cube-cec-wake`, not stock `coreelec-22`.
- Fork `common_drivers` **before** editing Cube DTS.
- Pin CoreELEC `projects/Amlogic-ce/packages/linux-drivers/amlogic/common_drivers/package.mk` at the AndroidCloned SHA.
- Keep at least one wake IRQ on CPU0 while freeze is enabled.
