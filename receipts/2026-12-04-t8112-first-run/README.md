
# T8112 (M2, j493): it runs. Two changes were needed: PWGATE open and keeping power through s2idle


## Setup
- MacBook Pro 13" M2 (j493), Fedora Asahi 44, kernel `7.3.4-401.asahi.fc44.aarch64+16k`
- linux-ane at `ae18911`, `ane_t6021` built out of tree by DKMS
- The device-tree nodes from `packaging/dt/t8112-ane.dts` were added to the stock j493 DTB and loaded via m1n1
- Firmware `h14_ane_fw_bia_j4xx.macho` from the 13.5 IPSW (sha256 `af587dfa…0dd`, matches the pin)

## 1. PWGATE is closed at boot; writing 0 opens it
With default parameters the probe refuses, as designed:

    ane_t6021 26a000000.ane: error -ENODEV: PWGATE closed (word 0x30000000, ane_cpu 0x1f0003ff); refusing before any engine read

I followed the kext's `EnableANEClocksAndPower` (type 0x70) row in `receipts/2026-10-01-t8112-ane`. A module parameter writes 0 to set+0x8b8 before the genpd raise and polls for bits 29:28 to clear (10 ms). If they don't clear, it restores the old value and refuses. The gate opens at once, and everything after it works:

    PWGATE opened: 0x30000000 -> 0x0
    fwload: chip revision 0x11 (fuse 0x23d2c8060: 48300000 00000002)
    BOOT-PHASE sequence returned 0 (cpu_started=1 fw_alive=1 booted=1) CPU_STATUS=0x2c
    chman: table VALIDATED (mismatch mask 0x0)
    loaded ane_t6021 ... legacy_only=1 chman_ok=1 booted=1; state HELD
    omarchy-ane-smoke: add-fixture on t8112: 20/20 calls bit-exact, min 0.174 ms, median 0.180 ms

Notes:
- The set window must be mapped only once. The existing check's second `devm_of_iomap` of index 2 would fail with -EBUSY.
- Once the gate is open, I treat any later probe failure as a hardware touch: the module pins itself and there is no same-boot retry. This keeps the "early exits only read" guarantee.

The gate opened first time on four cold boots, all followed by a successful load.

## 2. After s2idle the firmware stops answering
With the driver loaded, a lid close followed by wake leaves the ANE dead:

    LEGACY timeout ch=1 io=00000000fbffc000
    EXCH op=0x200 failed -110

The smoke test then gives 0/20. genpd's own counters (`/sys/kernel/debug/pm_genpd/ane_*/idle_states`) show why: each suspend adds exactly one power-off to all seven ANE domains (`ane_sys_cpu` … `ane_set4`), while `disp0_cpu0` stays at 0. The driver has no system-sleep ops, so `genpd_finish_suspend` powers the domains off.

The fix copies Asahi DCP's `dcp_platform_suspend`. A `.suspend` callback calls `device_set_wakeup_path()` on the device and on each per-domain virtual device. It also sets `GENPD_FLAG_ACTIVE_WAKEUP` on the ANE domains: pmgr-pwrstate only sets that flag on domains that were on at its probe, and none of the seven were. With that change the ANE survives a lid close, and the smoke test passes 20/20 after wake. The cost is that the ANE domains stay powered while asleep, which is how DCP already behaves.

## Patches
Both are against `ae18911` and sit next to this README. They're written as an out-of-tree series, so this PR only adds them as a receipt; no driver source changes. Happy to turn them into a PR shaped the way you prefer: a T8112 soc flag instead of a module parameter, and dev_pm_ops placement.

- [0001-t8112-pwgate-open.patch](0001-t8112-pwgate-open.patch): module parameter `pwgate_open` (default 0), the gate open, and a single mapping of the set window.
- [0002-keep-power-through-sleep.patch](0002-keep-power-through-sleep.patch): `.suspend` with wakeup_path and ACTIVE_WAKEUP, plus the module parameter `sleep_keep_power` (default 1).

Apply from the repository root with `patch -p1 < receipts/2026-12-04-t8112-first-run/000N-….patch`, in order. They're kept as a receipt so you can decide how they should land in the driver.
