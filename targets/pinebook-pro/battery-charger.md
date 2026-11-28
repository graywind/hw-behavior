# Battery, charger and USB-C power on the Pinebook Pro

Status: draft
Board: Pinebook Pro (RK3399)
Sources consulted:
- Pinebook Pro device tree (GPL-2.0): battery, CW2015 fuel gauge, DC charger,
  FUSB302, regulators and the USB-C connector. Factual values only.
- Pinebook Pro mainboard schematic v2.1a (2022-04-19, Pine64): the battery,
  BQ24171 charger, DC input, FUSB302 and VBUS switch.
- Linux mainline: `drivers/power/supply/cw2015_battery.c` (GPL-2.0) and the
  FUSB302/TCPM drivers. The gauge register map, the voltage conversion and
  the status logic; facts that rest on this code are marked **[GPL]**.
- RK3399 TRM V1.4 Part 1: the PMU and the RK808 PMIC chapters, for the rails
  that feed the charger and the gauge.
- Observation: Pinebook Pro Debian 13, kernel 6.12.115, 2026-11-27, with the
  DC jack connected. `power_supply` sysfs, UPower, the Type-C class and a
  battery voltage trend.

Related: `pmic-rk808.md`, `gpio-rk3399.md`, `usb-rk3399-power.md`,
`thermal-power.md`, `audio-es8316.md`.

## Hardware overview

The board has three separate power-related devices:

| Device | Part | Bus / pin | Role |
|---|---|---|---|
| Fuel gauge | CellWise CW2015 | I2C4 address `0x62` | battery voltage and state of charge |
| Charger | TI BQ24171 | standalone, no data bus | 5 V input to the battery |
| USB-C controller | Fairchild/onsemi FUSB302 | I2C4 address `0x22`, IRQ GPIO1 A2 | Type-C role, PD negotiation, VBUS control |

The battery is a single-cell Li-ion pack. The device tree describes it as
10 000 mAh with a 3.0 V minimum and a 4.35 V maximum; the schematic's battery
label says 3.8 V, 9 000 mAh. The gauge and the device tree agree on 10 Ah, so
treat that as the software-visible design capacity and the schematic as the
cell marking.

The charger is **not software-controlled**. The BQ24171 is a standalone
switching charger whose input current, termination and voltage are set by
resistors; there is no I2C driver for it in the device tree or in the
observation. The SoC can only see whether input power is present, through
`DC_DET` (GPIO4 D0, active low) exposed by the `gpio-charger` node as the
`dc-charger` mains supply. The device tree notes that the same detect is
"also triggered by USB charger".

The USB-C port is a dual-role port managed by the FUSB302 and the kernel's
TCPM. The device tree gives it a 5 V / 2.5 A sink PDO and a 5 V / 1.4 A source
PDO, with `try-power-role = "sink"` and a 1 W operational sink. The port can
therefore be a charger input or a 5 V output; the charger IC and the VBUS
switch determine whether the battery actually charges from it.

The fuel gauge is voltage-based. The CW2015 measures cell voltage and
estimates state of charge from a battery profile uploaded by the driver; it
does not measure current on this board's driver. That is why UPower reports
0 W and the charge counter is not a useful energy counter.

## Observed state on Debian

Debian 13, kernel 6.12.115, 2026-11-27, DC jack connected, no USB-C cable.

`/sys/class/power_supply` contains:

- `cw2015-battery` at `i2c-4/4-0062`, compatible `cellwise,cw2015`.
- `dc-charger` at `/dc-charger`, compatible `gpio-charger`, type Mains,
  online.
- `tcpm-source-psy-4-0022` at `i2c-4/4-0022`, compatible `fcs,fusb302`, type
  USB, online 0.

Battery uevent at the time of the capture:

| Property | Value |
|---|---|
| `CAPACITY` | 58-61% (see the trend below) |
| `STATUS` | Charging |
| `VOLTAGE_NOW` | 3.741 V, later 3.763 V |
| `CHARGE_FULL` / `CHARGE_FULL_DESIGN` | 10 000 000 µAh |
| `CHARGE_NOW` | 6 100 000 µAh at 61% |
| `CHARGE_COUNTER` | 1 |
| `CURRENT_NOW` | 0 |
| `TIME_TO_EMPTY_NOW` | 0 |
| `VOLTAGE_MIN_DESIGN` / `MAX_DESIGN` | 3.0 V / 4.35 V |
| `TECHNOLOGY` | Li-ion |

UPower reported 61% at 3.741 V, then 58% at 3.724 V and 3.763 V over a
20-second interval, with the state "charging", energy 26.535 Wh, energy-full
43.5 Wh, energy-full-design 43.5 Wh, energy-rate 0 W, capacity 100%, and
charge cycles N/A. The state-of-charge moving down while the voltage rises is
normal for a voltage-based gauge under charge: the gauge's estimate and the
instantaneous voltage do not track each other exactly, and the driver ignores
small dips by hysteresis **[GPL]**.

`dc-charger` is online; `tcpm-source-psy` is offline and there is no
`/sys/class/typec/port0-partner`, so no USB-C cable was attached. The Type-C
port reported:

| Attribute | Value |
|---|---|
| `data_role` | `host [device]` (current role device) |
| `power_role` | `source [sink]` (current role sink) |
| `port_type` | `[dual] source sink` |
| `preferred_role` | sink |
| `power_operation_mode` | default |
| `usb_power_delivery_revision` | 3.0 |
| `usb_typec_revision` | 1.2 |
| `vconn_source` | no |
| `orientation` | unknown |

The bracket marks the current role in the kernel's Type-C class output
**[GPL]**. The port defaults to sink/device when nothing is attached.

A later look (2026-11-27, DC still connected) shows the gauge and the port in
a different state, and confirms the gauge's register layout:

- A direct `/dev/i2c-4` read at `0x62` returns version `0x70`, `VCELL`
  `0x34cf` (about 4.22 V at the gauge's 312.5 µV LSB) and `SOC` `0x4bd2`
  (about 75.8% at 1/256 % per count). The pack is near full, consistent with a
  long DC charge.
- The CW2015 register map has no coulomb-counter register; it holds voltage,
  state-of-charge, internal resistance and mode/status only. `CHARGE_COUNTER`
  is therefore not a hardware value.
- The FUSB302 answers at `0x22` with device ID `0x81` (FUSB302B).
- With a passive partner attached (`/sys/class/typec/port0-partner`,
  `type=not_dfp`, no identity, no USB-PD), the port now reports
  `data_role=host`, `power_role=source`: the machine is sourcing VBUS to the
  partner, not charging from it. So the USB-C path can be a power source; it
  is still unproven as a charge input.
- With the official USB-C dock attached and the DC jack still connected, the
  port registers the dock as an AMA partner, switches to `power_role = sink`
  and the battery charges through the hub (`cw2015-battery` reports `Charging`
  at about 4.08 V, `tcpm-source-psy` online). An earlier attach of the same
  dock produced no partner and no charging until the cable was replugged, so
  the attach is orientation/PD sensitive. The USB-C charge input is therefore
  **proven through the dock**; a bare USB-C charger without a dock is still
  untested. See `usb-c-dock.md`.

The relevant rails from `/sys/class/regulator`:

| Rail | State | Voltage |
|---|---|---|
| `vcc_sysin` | - | - |
| `vcc3v3_sys` | - | 3.3 V |
| `vcc_12v` | - | 12 V |
| `vcc5v0_usb` (`PA_5V`) | enabled | 5 V |
| `vbus_5vout` | disabled | 5 V |
| `vcc5v0_otg` | enabled | 5 V |
| `vcc3v3_ssd` | - | 3.3 V |
| `vcc_sdio` | enabled | 3.0 V |

The battery and charger are independent of the RK808 PMIC's rails: the PMIC
supplies the SoC and the codec, while the BQ24171 and the battery form the
power path. Do not expect to control charging through the RK808.

## CW2015 fuel gauge

The gauge is at I2C4 address `0x62`. Its register map, from the Linux driver
**[GPL]**:

| Offset | Name | Width | Meaning |
|---|---|---|---|
| `0x00` | version | 8 bit | gauge version |
| `0x02` | VCELL | 16 bit, big-endian | cell voltage; the driver converts `raw * 312 / 1024` mV, averaged over 3 samples |
| `0x04` | SOC | 16 bit, bits 12:0 | state of charge, 0-100% |
| `0x06` | RRT_ALERT | 16 bit | remaining-capacity alert threshold |
| `0x08` | config | 8 bit | update flag, alert threshold |
| `0x0a` | mode | 8 bit | sleep, quick start, restart |
| `0x10`-`0x4f` | BATINFO | 64 bytes | battery profile |

The device tree supplies the 64-byte battery profile (`cellwise,battery-profile`)
and a 5 000 ms monitor interval. The profile is board-specific and is required
for a usable state-of-charge estimate; a driver that skips it will report
wrong percentages.

The driver's status logic is not a current measurement **[GPL]**:

- If the charger is attached (`dc-charger` or the Type-C source), the status is
  "charging" unless the state of charge is stuck for 30 minutes, in which case
  the gauge is reset.
- If no charger is attached, the status is "discharging".
- A state of charge outside 0-100 triggers a gauge reset after 40 seconds.
- Small state-of-charge changes are ignored with hysteresis to suppress
  voltage dips and spikes.

Consequences for a RenkuOS driver:

- There is no current, power, temperature, health or cycle-count telemetry to
  read. Do not invent it.
- `CHARGE_COUNTER` is not a usable energy counter on this driver; the observed
  value of 1 is not 1 µAh of charge.
- The only charger input is a GPIO; the gauge itself cannot tell whether the
  battery is charging or discharging. The driver must combine the gauge's
  voltage/SOC with the charger presence.
- Charging control is not possible; the BQ24171 does it autonomously.

### Initialisation and polling

1. Confirm the gauge is not in sleep mode (`0x0a` bits 7:6). The driver refuses
   to update the profile while asleep.
2. Write the 64-byte profile at `0x10`.
3. Set the config update flag (`0x08` bit 1) and the alert threshold.
4. Set the restart bit in `0x0a`, wait about 20 ms, clear it, then poll `0x04`
   until the state of charge is a valid 0-100 value (up to 10 s in the
   reference).
5. Poll every 5 s (the device-tree interval) or every 8 s (the driver's
   default). The gauge is slow; faster polling adds nothing.
6. Read `0x02` three times and average for the voltage, as the reference does.

The gauge is on I2C4, the same bus as the FUSB302. A bus hang or a missing
gauge affects both; check the bus and the device-tree address before assuming
the gauge is dead.

## USB-C and charger detection

- `DC_DET` is GPIO4 D0, active low, with a pull-up. The `gpio-charger` node
  reports it as a mains supply. The device tree's comment says it is also
  asserted by a USB charger, so `dc-charger` online means "some 5 V input is
  present", not specifically the barrel jack.
- The FUSB302 interrupt is GPIO1 A2, active low. It is a wakeup source in the
  observed system (IRQ 73, `fsc_interrupt_int_n`), so a plug event can wake
  the machine.
- The Type-C port's current role is readable from the Type-C class. A RenkuOS
  driver that only needs charging status can ignore PD and use `DC_DET`; a
  driver that implements USB-C role switching needs the full FUSB302/TCPM
  state machine.
- VBUS is switched by `vbus_typec`; the `vbus_5vout` rail was disabled in the
  observation, consistent with no USB-C source or sink role active.

## Initialisation sequence for a RenkuOS battery driver

1. **I2C.** Attach to I2C4, address `0x62`. Read `0x00` to prove the gauge is
   present.
2. **Profile.** Upload the 64-byte board profile to `0x10`, set the config
   update flag, restart the gauge, and wait for a valid SOC.
3. **Charger input.** Configure GPIO4 D0 as an input with pull-up and read it
   as active low. Optionally read the Type-C role if a FUSB302 driver is
   present.
4. **Publish.** Expose capacity, voltage, status (charging/discharging/full),
   and the design capacity/voltage limits to the OS power daemon. There is no
   current or power to publish.
5. **Poll.** Every 5 s, read SOC and voltage; apply hysteresis; recompute the
   status from the charger input and the SOC. If the SOC is stuck while
   charging for 30 minutes, reset the gauge as the reference does.
6. **Full/empty.** Treat 100% as full and stop reporting "charging" when the
   gauge stays at 100%; treat a low-voltage/SOC condition as critical and let
   the OS shut down or suspend. The gauge has no interrupt for these events.
7. **Suspend.** The gauge keeps its profile across suspend if its rail stays
   up; if the rail drops, re-upload the profile on resume. The charger detect
   GPIO can wake the machine.

## Error handling

| Symptom | Likely cause | Check |
|---|---|---|
| no I2C acknowledge at `0x62` | gauge unpowered, I2C4 not enabled, wrong address | battery rail, I2C4 pins, device tree |
| SOC stuck at 0 or 100 | profile not uploaded or gauge asleep | `0x0a`, `0x10` profile, restart sequence |
| SOC jumps wildly | voltage-based estimate under load or charge | hysteresis, current load, profile |
| status always charging | `DC_DET` stuck low or charger actually present | GPIO4 D0, `dc-charger` online |
| status always discharging while plugged in | `DC_DET` not read, or charger not charging | GPIO, BQ24171 input, battery voltage trend |
| `CURRENT_NOW` is 0 | the gauge has no current measurement | expected; do not report power |
| Type-C role wrong | FUSB302/TCPM not running, or no cable | Type-C class, IRQ GPIO1 A2 |
| gauge resets spuriously | SOC outside 0-100 or stuck charging | profile, charge state, 30-minute reset logic |

## Quirks and unknowns

- **quirk (observed):** UPower shows 0 W and `CURRENT_NOW` is 0. The gauge is
  voltage-based; battery power cannot be measured on this board without an
  external sense resistor or a charger telemetry path.
- **quirk (observed):** the state of charge moved from 61% to 58% while the
  voltage rose from 3.741 V to 3.763 V during charging. Expect the gauge's
  estimate to lag and wobble.
- **quirk (observed):** `CHARGE_COUNTER` reads 1, which is not a meaningful
  charge count. Do not expose it as energy.
- **quirk (device tree):** `DC_DET` is described as also triggered by a USB
  charger, so its online state does not distinguish the barrel jack from
  USB-C.
- **quirk (schematic):** the BQ24171 is standalone; there is no charge-current
  or charge-voltage register to program. Charging behaviour is fixed by
  resistors.
- **unknown:** the real pack capacity. The device tree and gauge use 10 Ah;
  the schematic label says 9 Ah. A discharge test would settle it.
- **unknown:** whether the USB-C path can charge the battery on this board, or
  only power the system. The schematic's VBUS switch and charger input need to
  be traced, or a USB-C charger tested.
- **unknown:** the charge current and termination behaviour of the BQ24171 on
  this board. They are resistor-set and not visible in software.
- **unknown:** whether the gauge's profile is accurate for this specific pack.
  The profile is a board constant; comparing it with a coulomb-counted
  discharge would answer it.

## Test plan

1. **Identity.** Read `0x00` at `0x62`. Success: an acknowledge and a stable
   version byte.
2. **Profile.** Upload the 64-byte profile and restart. Success: SOC becomes a
   valid 0-100 value within 10 s and voltage is plausible for the pack.
3. **Voltage.** Compare the gauge voltage with a multimeter at the battery
   connector. Success: within the gauge's conversion tolerance (a few tens of
   mV).
4. **Charger detect.** With the DC jack in and out, read `dc-charger` online
   and GPIO4 D0. Success: the state follows the input, active low.
5. **Status.** With a charger connected, the status is charging; with it
   removed, discharging. Success: the transition happens within one poll
   interval.
6. **Endurance.** Discharge from full to the OS shutdown threshold and compare
   the gauge's SOC curve with the voltage. Success: no sudden jumps, and the
   shutdown happens before the cell is over-discharged.
7. **Suspend.** Suspend and resume with the charger in and out. Success: the
   gauge reinitialises if its rail dropped, and the charger state is correct
   after resume.
8. **Regression minimum.** Identity, one voltage/SOC read, and one
   charger-in/out transition.

## Open questions

1. Is the pack 9 Ah or 10 Ah, and does the gauge profile match it? The gauge and
   the device tree use 10 Ah; the schematic label says 9 Ah. A discharge test
   settles it.
2. Can the USB-C port charge the battery, or only power the system? **Yes,
   through the dock**: with the official dock attached (after a replug that
   produced an AMA partner) the port becomes sink and the pack charges. A bare
   USB-C charger without a dock is still untested.
3. What charge current and termination does the BQ24171 use on this board, and
   is the battery thermistor connected to its TS pin? Resistor-set and not
   visible in software.
4. ~~Is `CHARGE_COUNTER` unimplemented or a driver bug?~~ Closed as far as the
   hardware goes: the CW2015 has no coulomb counter, so the reported `1` is a
   placeholder, not a measurement. Do not expose it as energy.
5. Should RenkuOS implement the full FUSB302/TCPM role-switch state machine, or
   only use `DC_DET` and the fixed sink PDO for charging? Still a design
   decision; note the port also has to act as a source for USB-C devices.
