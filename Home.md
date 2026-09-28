# EIC7700X Upstreaming Status

Tracking the ESWIN EIC7700X port's path into Apache NuttX master, for the
PINE64 StarPro64 and the ESWIN EIC7700 EVB.

`develop` is a build product, regenerated from a manifest rather than
committed to. Each row below is one branch of that manifest, in merge
order. A branch becomes a pull request carrying **only its own commits**,
with prerequisites declared through `Depends-On:` so CI composes them
without the review diff dragging in other branches. See
[Pull Request Dependencies](https://nuttx.apache.org/docs/latest/testing/nuttx-ci.html)
in the NuttX CI documentation.

**Last updated: 2026-09-28**

## Legend

| Status | Meaning |
|---|---|
| **merged** | in Apache master; branch retired from the manifest |
| in review | PR open, awaiting a reviewer |
| **approved** | PR open and approved, waiting to merge |
| changes requested | PR open, review comments outstanding |
| draft | PR open but not for review yet |
| ready to open | verified on hardware, no unopened prerequisite |
| blocked | complete, but a prerequisite is not upstream yet |

A dependency struck through in the last column is already in master.  A row
whose dependencies are all struck through has nothing left to wait for.

Row numbers are stable: a merged branch leaves a gap rather than
renumbering, and a branch split out of another takes its number with a
letter, so 14b came out of 15.

Dependencies were re-derived from the code on 2026-09-06, by mapping every
`eic7700x_*` symbol to the branch that defines it and checking which ones
each branch's own diff uses.  Fourteen rows were understating; rows 5 and 6
were missing almost everywhere, since nearly every driver configures a pad
or releases a reset.  The method adds dependencies it can prove and never
removes recorded ones: it sees only EIC7700X symbols, so a dependency
carried through Kconfig or a generic framework does not show up.
| WIP | works, but not finished enough to offer upstream |

## Upstream (generic) changes

These touch no EIC7700X code and can be reviewed by anyone.

| # | Branch | Cmts | PR | Status | Depends on |
|---|--------|-----:|----|--------|------------|
| 21 | `upstream-regulator-mpq8785-pr` | 1 | [#20378](https://github.com/apache/nuttx/pull/20378) | in review, opened 2026-09-28; row 22 folded in, so the driver arrives with its uORB topics rather than as two PRs. Only the read paths are exercised on hardware: the rail it is fitted to supplies an NPU core, so no voltage was ever commanded | ~~12~~, ~~20~~ |
| 24 | `upstream-sensors-ina226-uorb-pr` | 1 | [#20379](https://github.com/apache/nuttx/pull/20379) | in review, opened 2026-09-28; adds the uORB interface beside the existing character driver, which is already in master | ~~20~~ |
| 38 | `upstream-xhci-hubs` | 5 | [#19862](https://github.com/apache/nuttx/pull/19862) | in review, out of draft 2026-09-28 now that ~~37~~ is in master. Rebased onto master, which dropped the twenty-one commits of ~~37~~ and left the five that are its own; the body's stale prerequisite-commit paragraph and its satisfied `Depends-On` were removed | ~~37~~ |
| 42 | `upstream-edid-cea-physaddr` | 1 | — | ready to open | — |
| 43 | `upstream-cec-framework` | 7 | — | ready to open | — |

### nuttx-apps branches

`upstream-arch-libc-string` merged as
[apps#3706](https://github.com/apache/nuttx-apps/pull/3706) on 2026-08-18,
rebased so the local commits carry different SHAs. The local branch and its
duplicate `fix/3706` are retired.

**The fix it needs is still owed.** Its per-function tests call
`perf_gettime()`, which is arch-internal and still absent from
`syscall.csv`, so the app does not link in a kernel build. The benchmark
itself is fine with `CONFIG_TESTING_ARCH_LIBC_BENCH=y` and the per-function
options off. Verified still true 2026-09-06.

Apps work, three commits across three independent branches, none opened:

| Branch | Cmts | Change | PR / status |
|--------|-----:|--------|-------------|
| `feat-uorb-listener-usage` | 1 | `system/uorb`: correct the listener help's argument order | not opened; cherry-picks onto master cleanly |
| `upstream-cec-app` | 1 | `system/cec`: a CEC library and `cec-ctl` | not opened; pairs with 42, 43 |
| `upstream-lvgldemo-keypad` | 1 | `examples/lvgldemo`: offer a keyboard to the demos | not opened |

`feat-uorb-power-types` is retired: apps master added the voltage, current
and power topics itself in `b93c94760`, and its sensortest rows went up as
apps#3793.

## EIC7700X port

| # | Branch | Cmts | PR | Status | Depends on |
|---|--------|-----:|----|--------|------------|
| 6 | `eic7700x-feature-pinctrl-pr` | 4 | [#20063](https://github.com/apache/nuttx/pull/20063) | in review; row 8 folded in, so the procfs work ships with the driver that provides it. Opening it unblocks 13. Rebased 2026-09-28 after ~~5~~ merged: both had added a block at the same anchor in the Kconfig, both Make.defs, `eic7700x_start.c`, `eic7700x_boot.c` and both defconfigs | ~~3~~, ~~4~~ |
| 13 | `eic7700x-feature-gpio` | 2 | — | blocked | 6, ~~3~~, ~~11~~ |
| 15 | `eic7700x-feature-mshc-pr` | 2 | — | blocked on 6 and 13.  Reset goes through the provider rather than the control register and the core clock rates come from the clock tree; the L3 cache driver it needs split out as 14b and merged | ~~3~~, ~~4~~, ~~14b~~, ~~14~~, ~~5~~, 6, 13 |
| 16 | `eic7700x-feature-ethernet` | 2 | — | blocked | ~~3~~, ~~4~~, ~~14b~~, ~~5~~, 13, 15 |
| 17 | `eic7700x-feature-leds` | 1 | — | blocked | ~~3~~, 6, 13, 15 |
| 18 | `eic7700x-feature-i2c` | 2 | — | blocked | ~~5~~, 6, 13, 15, 17 |
| 25 | `eic7700x-feature-i2c-devices` | 1 | — | blocked | ~~19~~, ~~23~~, 6, 18, 21, 24 |
| 26 | `eic7700x-feature-spi-devices` | 2 | — | blocked | ~~3~~, ~~4~~, ~~5~~, 6, 13 |
| 27 | `eic7700x-feature-pvt` | 1 | — | **ready to open** | ~~3~~, ~~4~~, ~~5~~ |
| 28 | `eic7700x-feature-pwm` | 1 | — | blocked | ~~3~~, ~~4~~, ~~5~~, 6, 13 |
| 29 | `eic7700x-feature-fan` | 1 | — | blocked | ~~5~~, 6, 27, 28 |
| 31 | `eic7700x-feature-watchdog-pr` | 2 | [#20380](https://github.com/apache/nuttx/pull/20380) | in review, opened 2026-09-28. Rebuilt master-based and split by layer, arch driver then board registration, matching how ~~5~~ and 6 went up. Watchdog bite, `board_reset()` and all three reset causes verified on the EVB | ~~3~~, ~~4~~, ~~5~~ |
| 32 | `eic7700x-feature-rtc` | 1 | — | blocked | ~~3~~, ~~4~~, 13 |
| 33 | `eic7700x-feature-timer` | 1 | — | blocked | ~~3~~, ~~4~~, ~~5~~, 13 |
| 34 | `eic7700x-feature-hdmi` | 2 | — | **WIP** — EDID is unreadable on this board | ~~3~~, ~~4~~, ~~5~~ |
| 39 | `eic7700x-feature-usb` | 2 | — | blocked | ~~3~~, ~~4~~, ~~35~~, ~~36~~, ~~5~~, 6, 15, 16, ~~37~~, 38 |
| 41 | `eic7700x-feature-devfreq` | 1 | — | blocked; calls `eic7700x_cpuclk_setrate()`, so 30 was missing from the list below | ~~3~~, ~~30~~, ~~40~~, 27, 29 |
| 44 | `eic7700x-feature-hpd` | 3 | — | blocked | 34 |
| 45 | `eic7700x-feature-cec` | 2 | — | blocked | ~~3~~, ~~4~~, 6, 34, 42, 43, 44 |

## Merged

| Merged | PR | Branch | Change |
|--------|----|--------|--------|
| 2026-09-21 | [#20062](https://github.com/apache/nuttx/pull/20062) | `eic7700x-feature-reset` | the CRG reset provider and `/proc/reset`, with the procfs branch folded in |
| 2026-09-20 | [#20203](https://github.com/apache/nuttx/pull/20203) | `upstream-uorb-electrical-b16` | declare the five electrical uORB quantities as `sensor_data_t` rather than `float` |
| 2026-09-20 | [#19861](https://github.com/apache/nuttx/pull/19861) | `upstream-xhci-datapath` | make xHCI transfers work with real devices; twenty-one fixes across the data path |
| 2026-09-07 | [#20065](https://github.com/apache/nuttx/pull/20065) | `eic7700x-feature-cpuclk` | measure the cores against the crystal and set them to the vendor's operating points; corrects the core selector's parent in the clock tree |
| 2026-09-07 | [#20064](https://github.com/apache/nuttx/pull/20064) | `eic7700x-feature-cache` | maintain the data cache through the L3 controller, the SoC not being cache coherent |
| 2026-09-04 | [#19865](https://github.com/apache/nuttx/pull/19865) | `eic7700x-feature-clk` | describe the EIC7700X clock tree; 264 clocks, the startup clock report, and the starpro64 UART clock corrected to 200000000 |
| 2026-08-24 | [#19857](https://github.com/apache/nuttx/pull/19857) | `upstream-libc-string-align` | copy and compare by words when pointers agree on alignment, across all nine BSD string functions |
| 2026-08-21 | [#19876](https://github.com/apache/nuttx/pull/19876) | `upstream-reset-procfs` | reset line read-back and a /proc/reset entry |
| 2026-08-21 | [#19871](https://github.com/apache/nuttx/pull/19871) | `upstream-pinctrl-procfs` | pad read-back via a structured get_pad op, PINCTRLC_GETPAD, and /proc/pinctrl |
| 2026-08-19 | [#19878](https://github.com/apache/nuttx/pull/19878) | `upstream-gpio-procfs` | list the registered pins in /proc/gpio |
| 2026-08-19 | [#19863](https://github.com/apache/nuttx/pull/19863) | `eic7700x-feature-bringup` | EIC7700 EVB board, common board layout, kernel memory map, PLIC routing, enter on any hart |
| 2026-08-18 | [#19893](https://github.com/apache/nuttx/pull/19893) | `upstream-thermal-devfreq` | cool a devfreq device instead of a cpufreq policy; INVALID table entries earn no cooling state |
| 2026-08-18 | [#19890](https://github.com/apache/nuttx/pull/19890) | `upstream-sensors-tmp112-uorb` | TMP112 uORB interface |
| 2026-08-18 | [#19889](https://github.com/apache/nuttx/pull/19889) | `upstream-rtc-pcf8563` | PCF8563 external I2C RTC driver |
| 2026-08-18 | [#19879](https://github.com/apache/nuttx/pull/19879) | `upstream-regulator-procfs` | describe the regulators through procfs, with an optional `describe` op |
| 2026-08-18 | [#19860](https://github.com/apache/nuttx/pull/19860) | `upstream-xhci-pci-split` | separate the xHCI driver from the PCI bus |
| 2026-08-18 | [#19883](https://github.com/apache/nuttx/pull/19883) | `upstream-mmcsd-sd-highspeed` | switch SD cards into high speed; CMD6 negotiation, the three parties that must agree on timing, and a documentation page for the MMC/SD drivers |
| 2026-08-17 | [#19745](https://github.com/apache/nuttx/pull/19745) | `upstream-xhci-conformance` | xHCI fixes for a conforming controller: register access widths, optional scratchpad, halt and PORTSC handling, command completion |
| 2026-08-17 | [#19856](https://github.com/apache/nuttx/pull/19856) | `upstream-riscv-strlcpy-align` | correct the RISC-V optimized string functions; align `strlcpy`'s destination, compare a register at a time on equal offsets |
| 2026-08-16 | [#19864](https://github.com/apache/nuttx/pull/19864) | `upstream-debug-levels` | `drivers/pinctrl`, `drivers/clk`: debug output levels |
| 2026-08-09 | [#19744](https://github.com/apache/nuttx/pull/19744) | `upstream-usbhost-hidkbd` | do not unregister a HID keyboard twice |
| 2026-08-09 | [#19733](https://github.com/apache/nuttx/pull/19733) | `upstream-sched-mutex-holder` | keep a negative task id out of the holder |
| 2026-08-08 | [#19751](https://github.com/apache/nuttx/pull/19751) | `upstream-usbhost-announce` | report each device as it is enumerated |
| 2026-08-08 | [#19750](https://github.com/apache/nuttx/pull/19750) | `upstream-usbhost-msc-partitions` | register the partitions on a mass storage device |
| 2026-08-08 | [#19743](https://github.com/apache/nuttx/pull/19743) | `upstream-usbhost-xhci-trace` | define the xHCI endpoint-allocation trace |
| 2026-08-08 | [#19742](https://github.com/apache/nuttx/pull/19742) | `upstream-usbhost-registry` | refuse to register the same class driver twice |
| 2026-08-08 | [#19734](https://github.com/apache/nuttx/pull/19734) | `upstream-sigtimedwait` | unblock `sigtimedwait` through kernel memory |
| 2026-08-08 | [#19732](https://github.com/apache/nuttx/pull/19732) | `upstream-ramlog` | survive writes made before the OS is up |
| 2026-08-08 | [#19731](https://github.com/apache/nuttx/pull/19731) | `upstream-fat-lfn-blank-alias` | restore the no-short-name marker |
| 2026-08-08 | [#19730](https://github.com/apache/nuttx/pull/19730) | `upstream-netdb-dns-answer-bounds` | size an answer by its header |

### nuttx-apps

| Merged | PR | Branch | Change |
|--------|----|--------|--------|
| 2026-09-20 | [apps#3793](https://github.com/apache/nuttx-apps/pull/3793) | `upstream-sensortest-electrical-rows` | sensortest rows for the voltage, current and power topics |
| 2026-09-20 | [apps#3792](https://github.com/apache/nuttx-apps/pull/3792) | `upstream-uorb-format-extension` | `UORB_FORMAT` selects the printf extension its format strings need |
| 2026-08-08 | [apps#3709](https://github.com/apache/nuttx-apps/pull/3709) | `upstream-lvglterm-shell` | lvglterm shell fixes |
| 2026-08-08 | [apps#3708](https://github.com/apache/nuttx-apps/pull/3708) | `upstream-fbcon-builtin` | fbcon as a builtin |
| 2026-08-08 | [apps#3707](https://github.com/apache/nuttx-apps/pull/3707) | `upstream-import-libnx` | import libnx |

## Closed without merging

| Closed | PR | Why |
|--------|----|-----|
| 2026-08-15 | [#19735](https://github.com/apache/nuttx/pull/19735) | superseded by [#19856](https://github.com/apache/nuttx/pull/19856) and [#19857](https://github.com/apache/nuttx/pull/19857) |
| 2026-08-09 | [#19737](https://github.com/apache/nuttx/pull/19737) | RFC for a cpufreq framework; withdrawn |

## TODO

Work we know we want, not yet a branch.

| # | Item | Why | Relates to |
|---|------|-----|------------|
| T1 | A lower half for external RTC chips, so an I2C clock can be a `/dev/rtcN` again | Every external RTC driver in `drivers/timers` (`ds3231`, `pcf85263`, `mcp794xx`, `rx8010`, and ours) implements only the `up_rtc_*` hooks. That gives the system clock and nothing else: no way to read or set the chip without moving `CLOCK_REALTIME` with it, and no `RTC_RD_TIME`/`RTC_SET_TIME` ioctl. Of 57 `rtc_initialize()` call sites in the tree, not one uses an external I2C chip as the lower half. The PCF8563 driver originally had one and it was removed rather than be the only driver of its kind, so the right fix is at framework level and all five drivers gain it at once. On the EVB that brings the PCF8563 back as `/dev/rtc1` beside the on-die clock at `rtc0`. | 19, 32 |
| T2 | `CONFIG_RTC_ARCH` cannot coexist with any external RTC driver | Both `drivers/timers/arch_rtc.c` and each external chip driver define `volatile bool g_rtc_enabled`, so enabling both fails to link with `multiple definition of 'g_rtc_enabled'` (confirmed on RISC-V ELF). Nothing in Kconfig prevents the combination. Pre-existing and identical across all five drivers, and probably has to be settled as part of T1, since `arch_rtc.c` is the existing bridge between a lower half and the `up_rtc_*` hooks. | T1, 19 |
| T3 | `clock_initialize()` calls `up_rtc_initialize()` even when the clock is external | It does so under `#if defined(CONFIG_RTC)`, immediately below its own comment saying an external clock must be brought up after the system has booted. A board whose only timekeeper is external therefore does not link without a stub. `boards/arm/stm32u5/nucleo-u5a5zj-q` carries one with a comment saying it should not be there, and ours carries one in `eic7700x_rtc.c` for the same reason. Fixing it upstream removes both. | 19, 32 |
| T4 | apps#3706 does not link in a kernel build | The per-function tests in `arch_libc_test_main.c` call `perf_gettime()`, which is arch-internal and absent from `syscall.csv`. The benchmark itself is fine, so the table in #19857 is reproducible with `CONFIG_TESTING_ARCH_LIBC_BENCH=y` and the per-function options off. #19857's body promises this fix. | 1, apps#3706 |

## Notes

The numbers are stable identifiers in the manifest's original merge order.
A branch keeps its number for life, so a merged and retired branch leaves a
gap rather than renumbering everything below it and invalidating every
`Depends on` reference. Number 2 is such a gap.

`Depends-On:` composes textually independent changes only: CI cherry-picks
the dependency's commits on top of the PR branch, so it cannot express a
series where a later PR restructures what an earlier one touched. Those
merge in sequence, each rebasing as its predecessor lands (verified by
experiment on 36 vs 35, 2026-08-18).

Dependencies are code-level: a branch is listed as depending on another
only when it calls into it or needs its Kconfig symbol. Branches that
merely touch the same board files (defconfigs, `eic7700x_bringup.c`, the
board documentation) are not listed, since every port branch touches
those.

`build-html` is the CI gate that catches documentation mistakes, and it is
worth running before pushing any branch that edits an `.rst` file: install
the `Documentation/Pipfile` packages plus `sphinxcontrib-plantuml`, then
`sphinx-build -W -b html . <out>`. RST heading levels are assigned by order
of first use within a file, so a new subsection has to reuse the underline
character that file already uses at that depth.

The whole stack builds for both boards and boots on the EIC7700 EVB;
"blocked" means only that a prerequisite is not upstream yet.
