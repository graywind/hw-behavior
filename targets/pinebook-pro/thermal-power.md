# Power management, thermal and housekeeping on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399), fanless, 1920x1080 eDP panel
Sources consulted:
- Pinebook Pro / RK3399 device tree (GPL-2.0): CPU OPP tables, thermal zones,
  TSADC, cpuidle, RTC, watchdog and the lid/power keys. Factual values only.
- RK3399 TRM V1.4 Part 1: the PMU, TSADC and watchdog chapters.
- Linux mainline: `drivers/thermal/rockchip_thermal.c`, the RK3399 cpufreq
  and devfreq usage, `drivers/watchdog/dw_wdt.c`, and the RK808 RTC driver.
  Reference only; facts that rest on this code are marked **[GPL]**.
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-27, idle after
  boot with the DC charger connected. Thermal, cpufreq, cpuidle, devfreq,
  RTC, watchdog, suspend and wakeup state.

Related: `battery-charger.md`, `cru-clocks.md`, `pmic-rk808.md`,
`gpu-mali-t860.md`, `audio-es8316.md`.

## Hardware overview

The Pinebook Pro is fanless. All thermal control is DVFS: the two CPU
clusters, the GPU and (in principle) the memory controller are throttled by
their cooling devices when a thermal zone crosses a trip point. There is no
fan, no active cooling device and no hardware thermal switch other than the
TSADC's emergency shutdown.

The relevant blocks:

| Block | Address | IRQ | Purpose |
|---|---|---|---|
| TSADC | `0xff260000`, 256 bytes | 97 | CPU and GPU temperature sensors |
| PMU | `0xff310000` | - | power domains and their status |
| RK808 RTC | on the PMIC's I2C | - | time of day and wake alarm |
| DesignWare watchdog | `0xff848000`, 256 bytes | 120 | SoC watchdog |

The watchdog is a Synopsys DesignWare WDT, identified at runtime as
`Synopsys DesignWare Watchdog`; its timeout is 30 s, minimum 1 s, and it is
inactive after boot. The RTC is the RK808 PMIC's RTC, exposed as `rtc0`; it
has no wake alarm set by default.

The CPU is a 2+4 big.LITTLE: four Cortex-A53 cores (CPU 0-3, part `0xd03`) and
two Cortex-A72 cores (CPU 4-5, part `0xd82`). The device tree's OPP tables and
the observed policies are:

| Policy | CPUs | Governor | Min | Max | Available |
|---|---|---|---|---|---|
| 0 | 0-3 (A53) | schedutil | 408 MHz | 1.416 GHz | 408, 600, 816, 1008, 1200, 1416 MHz |
| 4 | 4-5 (A72) | schedutil | 408 MHz | 1.8 GHz | 408, 600, 816, 1008, 1200, 1416, 1608, 1800 MHz |

The little cluster's supply is `vdd_cpu_l` (RK808 BUCK2), the big cluster's is
`vdd_cpu_b` (a separate SYR827/SYR828 buck on I2C0). The GPU has its own
`vdd_gpu` buck and an OPP table from 200 MHz to 800 MHz with
`simple_ondemand` (see `gpu-mali-t860.md`).

## Observed state on Debian

Debian 13, kernel 6.12.115, 2026-11-27, idle, DC charger connected.

### Thermal

| Zone | Type | Temperature | Trip points |
|---|---|---|---|
| `thermal_zone0` | `cpu-thermal` | 38.75 °C | 70 °C passive, 75 °C passive, 95 °C critical |
| `thermal_zone1` | `gpu-thermal` | 36.25 °C | 75 °C passive, 95 °C critical |

Cooling devices:

| Device | Type | Current state | Max state |
|---|---|---|---|
| `cooling_device0` | `cpufreq-cpu0` | 0 | 5 |
| `cooling_device1` | `cpufreq-cpu4` | 0 | 7 |
| `cooling_device2` | `devfreq-ff9a0000.gpu` | 0 | 5 |

The TSADC's hardware shutdown is 95 °C. The device tree's `otp` pin is used
to drive the emergency shutdown; do not repurpose it.

### CPU frequency and idle

At the sample, `policy0` was at 1.416 GHz (its maximum) and `policy4` at
816 MHz, with `schedutil` on both. CPU 0's idle states:

| State | Usage | Time |
|---|---|---|
| `WFI` | 338 394 | 26 047 827 µs |
| `cpu-sleep` | 8 070 | 7 988 879 µs |
| `cluster-sleep` | 24 329 | 129 910 694 µs |

The cluster-sleep state dominates idle time, so the firmware's PSCI idle
states are working. A RenkuOS cpuidle driver should expose the same states
through PSCI rather than programming the PMU directly.

### GPU devfreq

`/sys/class/devfreq/ff9a0000.gpu`:

| Attribute | Value |
|---|---|
| `available_frequencies` | 200, 297, 400, 500, 600, 800 MHz |
| `governor` | `simple_ondemand` |
| `cur_freq` | 200 MHz at idle |
| `min_freq` / `max_freq` | 200 / 800 MHz |
| `polling_interval` | 50 ms |
| `trans_stat` | 9 transitions from 200 to 800 MHz during boot |

This corrects an earlier note in `gpu-mali-t860.md`: the board **does** have a
GPU OPP table (`rk3399.dtsi`, opp-table-2) with 825 mV at 200-400 MHz, 875 mV
at 500 MHz, 925 mV at 600 MHz and 1.1 V at 800 MHz. The 500 MHz seen at probe
and the 200 MHz seen later are two points on that DVFS curve, not a firmware
inconsistency. The 600 MHz OPP actually runs at 594 MHz (GPLL / 1); the
devfreq `cur_freq` reports the nominal 600 MHz, so use a clock-rate query when
timing matters.

A 30-second GPU load (2026-11-27, `glxgears` in an 800x600 window) held the GPU
at 800 MHz and raised the GPU zone from 44.4 °C to 48.1 °C and the CPU zone
from 43.9 °C to 48.75 °C, at 640-768 frames/s. No cooling state engaged and no
thermal trip was approached.

Uncapped and multi-window glxgears does not make a thermal soak either: one
1920x1080 window ran at 166-169 frames/s with the GPU at 51.1 °C, and four
tiled 960x540 windows ran at 135-137 frames/s each with the GPU at 52.8 °C.
The extra clients add throughput but only a couple of degrees.

A shader-heavy offscreen test (2026-11-27, 1920x1080 pbuffer, 96-iteration
`sin`/`cos` fragment shader, 127 frames in 25 s) held the GPU at 800 MHz with
the GPU zone at 47.5-49.4 °C and no cooling state.

The full soak was a two-minute run with prime loops on all six CPUs plus that
offscreen shader load. The CPU zone rose from 52.8 °C at 5 s to 61.9 °C at
60 s and 65.6 °C at 120 s; the GPU zone rose from 48.1 °C to 56.7 °C and
58.9 °C over the same interval. Both clusters stayed at their maximum
(1416 MHz A53, 1800 MHz A72), no cooling device left state 0, and the
temperature fell to 52.2/51.1 °C within five seconds of stopping. The 70/75 °C
passive trips were not reached, so this fanless unit has headroom at room
temperature even under a full CPU+GPU soak. Reaching the trips needs a hotter
ambient, charging heat, or a heavier vector/compute workload.

### Suspend and wakeup

| File | Value |
|---|---|
| `/sys/power/state` | `freeze mem disk` |
| `/sys/power/mem_sleep` | `s2idle [deep]` (deep selected) |
| `/sys/power/disk` | `[shutdown] reboot suspend test_resume` |
| `/sys/power/wakeup_count` | 52-66 |

One wakeup IRQ is enabled: IRQ 73, action `fsc_interrupt_int_n`, the FUSB302
Type-C interrupt (GPIO1 A2). A USB-C plug event can wake the machine. The
lid and power keys are `gpio-key-lid` and `gpio-key-power` input devices;
UPower reported the lid as present and open. The device tree uses separate
gpio-keys nodes so wakeup can be enabled per key through sysfs.

The wakeup class lists far more capable sources than the enabled IRQs: the
lid, the power key, the DC charger, the Type-C socket, the CW2015 gauge, the
RK808 RTC, all three MMC hosts and the serial console are registered as
wakeup devices. Only the Type-C IRQ is armed to wake in the reference; the
power key arrives as GPIO0 A5, not through the PMIC interrupt, whose `PWRON`
bit is masked.

### RTC and watchdog

The RTC is `rk808-rtc rk808-rtc.2.auto`, exposed as `rtc0`. Its date/time
matches the system clock; `wakealarm` is empty, `max_user_freq` is 64. The
RTC is part of the RK808 PMIC, not a separate chip.

The watchdog is `Synopsys DesignWare Watchdog`, `/dev/watchdog0`:

| Attribute | Value |
|---|---|
| `state` | inactive |
| `timeout` | 30 s |
| `min_timeout` / `max_timeout` | 1 s / 0 (no upper limit reported) |
| `nowayout` | 0 |
| `pretimeout` | 0 |

Opening and not pinging the watchdog will reboot the machine after 30 s. A
RenkuOS driver should either leave it closed or implement the standard
watchdog interface and pet it from a supervisor.

### Memory and swap

`MemTotal` 3 916 456 KiB (about 3.7 GiB usable), `SwapTotal` 3 846 140 KiB
(the encrypted LVM swap). The RK3399 supports up to 4 GiB; this board has the
4 GiB configuration.

## Initialisation and runtime

### Thermal and DVFS

1. Enable the TSADC clock and reset, and read the CPU/GPU zones. The sensor
   needs a conversion time; do not read faster than the hardware updates.
2. Register the thermal zones with the trip points the device tree gives. The
   passive trips drive the CPU and GPU cooling devices; the critical trip
   invokes the hardware shutdown.
3. Expose cpufreq policies for the two clusters with their OPP tables and the
   `schedutil`-equivalent governor. The little cluster and the big cluster
   have separate regulators; changing one does not change the other.
4. Expose the GPU devfreq device with the 200-800 MHz OPP table and a load-based
   governor. The GPU clock change also changes `vdd_gpu`; the regulator and
   clock must be programmed together.
5. Keep the thermal zone and the DVFS device linked: a passive trip must be
   able to cap the cooling device's state. In the observed system the cooling
   devices are `cpufreq-cpu0` (max 5), `cpufreq-cpu4` (max 7) and the GPU
   devfreq (max 5).

### Suspend

- The platform supports `freeze`, `mem` (s2idle and deep) and `disk`
  (shutdown/reboot/suspend/test_resume). Deep is the selected `mem` mode.
- Before suspend: stop audio and video streams, park the GPU, quiesce the
  RGA, flush the display, and disable the speaker amplifier. The Type-C
  interrupt is a wake source; the lid and power keys can be enabled as wake
  sources through their gpio-keys nodes.
- After resume: reinitialise anything whose power domain dropped. The GPU,
  RGA and display blocks are in separate domains; do not assume their
  registers survived.
- `wakeup_count` is the standard Linux interface; a RenkuOS implementation can
  keep a simple wake-source list instead.

### RTC and watchdog

- The RK808 RTC is accessed through the PMIC's I2C registers. Set and read the
  time through the RTC interface, not by writing the PMIC's raw registers
  while the RTC is running.
- The watchdog is a standard DesignWare WDT: unlock, set the timeout, pet, and
  either leave `nowayout` clear or implement the magic-close semantics. Do not
  open it from a driver that cannot guarantee timely pings.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| thermal zone reads a fixed value | TSADC clock or reset off | TSADC gates/reset, `thermal_zone*/temp` |
| CPU stuck at minimum frequency | thermal cooling state stuck, or governor not running | cooling device state, policy `scaling_cur_freq` |
| GPU stuck at 200 MHz | devfreq governor not polling, or no load | `trans_stat`, `cur_freq`, GPU job activity |
| over-temperature shutdown at 95 °C | cooling not effective or sensor offset | trip points, fanless load, TSADC calibration |
| suspend fails immediately | wakeup source or device refuses | `/sys/power/state`, driver suspend callbacks |
| wake from suspend does not happen | wake IRQ not enabled, or Type-C/lid not armed | `/sys/kernel/irq/*/wakeup`, gpio-keys |
| RTC time wrong after boot | PMIC RTC not kept, or timezone mismatch | `hwclock`, RTC registers, NTP |
| watchdog resets during boot | watchdog left running by firmware and not petted | `watchdog0/state`, bootloader handover |
| watchdog cannot be disabled | `nowayout` set | `watchdog0/nowayout` |

## Quirks and unknowns

- **quirk (observed):** the CPU thermal zone has two passive trips (70 °C and
  75 °C) and a critical trip at 95 °C; the GPU zone has one passive trip at
  75 °C and a critical at 95 °C. The hardware shutdown is also 95 °C.
- **quirk (observed):** the GPU OPP table goes to 800 MHz, not 500 MHz. The
  500 MHz probe value and the 200 MHz idle value are both valid DVFS points.
- **quirk (observed):** the Type-C interrupt is the only enabled wake IRQ in
  the stock configuration. A RenkuOS power manager must arm the lid and power
  keys explicitly if it wants them to wake the machine.
- **quirk (observed):** the RK808 RTC has no wake alarm set and a 64 Hz maximum
  user frequency; it is a PMIC RTC, not a separate timekeeping chip.
- **quirk (observed):** Debian logs `dw_wdt ff848000.watchdog: No valid TOPs
  array specified`. The watchdog still reports a 30 s timeout and works, but a
  new driver should treat the TOPs field as board/firmware-defined rather than
  assuming the IP's full timeout range.
- **quirk (inferred):** the watchdog timeout is 30 s and `nowayout` is clear,
  but the firmware may leave the watchdog running at handover. Read the state
  before assuming it is off.
- **unknown:** the exact thermal sensor calibration and whether the CPU/GPU
  zone temperatures are offset from the silicon hotspots. The observed idle
  values (38.75/36.25 °C) are plausible but not calibrated measurements.
- **unknown:** how deep suspend interacts with the display, RGA and GPU power
  domains on this board. The observed configuration selects deep; test each
  consumer's resume path.
- **observed:** no DDR DVFS is exposed. A `rockchip,rk3399-dfi` node exists at
  `ff630000`, but the only devfreq device is the GPU, so the DDR controller
  runs at a fixed rate from the OS's point of view.

## Test plan

1. **Thermal identity.** Read both zones and their trip points. Success: cpu
   and gpu zones with the expected trips, and temperatures that respond to
   load.
2. **CPU DVFS.** Run a single-thread and a multi-thread load; read
   `scaling_cur_freq` and the cooling states. Success: the little and big
   clusters scale independently and the governors react.
3. **GPU DVFS.** Run a GPU load and read `cur_freq`/`trans_stat`. Success: the
   GPU moves above 200 MHz and returns to idle.
4. **Thermal throttle.** Hold a sustained load until a passive trip is
   crossed. Success: the cooling state rises and the frequency drops before
   the critical trip.
5. **Suspend/resume.** Suspend to deep and wake by the Type-C interrupt, the
   lid and the power key. Success: each wake source works and the display,
   audio and GPU recover.
6. **RTC.** Set an alarm, suspend, and confirm the wake. Success: the alarm
   fires and the time is correct after resume.
7. **Watchdog.** Open `/dev/watchdog0`, stop petting, and confirm the reset.
   Success: the board reboots at the timeout; with magic close it does not.
8. **Regression minimum.** Thermal read, one CPU frequency change, one
   suspend/resume, one RTC read.

## Open questions

1. ~~Is DDR DVFS available on this RK3399 revision?~~ Not in this stack: the
   device tree has a `rockchip,rk3399-dfi` node (`dfi@ff630000`, clocked by
   `pclk_ddr_mon`), but `/sys/class/devfreq/` contains only the GPU. There is
   no DMC/devfreq device, so no DDR frequency scaling is exposed.
2. Thermal margin is tabled: the two-minute prime-plus-shader soak reached
   65.6 °C CPU and 58.9 °C GPU with no cooling state, so the 70/75 °C trips
   need a hotter ambient, charging heat or a heavier compute workload.
3. Should RenkuOS use PSCI idle states directly, or a cpuidle driver with the
   same states?
4. Which wake sources should be armed by default: Type-C, lid, power key, or
   none? The hardware exposes 14 wakeup-capable sources (lid, power key,
   DC charger, Type-C/TCPM, gauge, RTC, mmc0/1/2, serial, alarmtimer); the
   reference leaves most disarmed except the Type-C interrupt.
5. Is the 30 s watchdog the right timeout for a desktop OS, and who pets it?
6. Does the RK808 RTC alarm survive a full power loss (battery removed), or
   only a suspend? The RTC is part of the PMIC and has no separate coin cell
   in the observed configuration; a battery-out test is the only answer.
