# Remote MIDI CC control box: bill of materials

2026-12-13 · Timo Ruohomäki · living version: [Claude doc](https://claude.ai/artifact/DEkCNKLizzxmXdicUcWqHL)

## Overview

The box is a remote MIDI CC controller for orchestral sample libraries. It has 4 motorized, 3D-printed controllers shaped like a synth modulation wheel, plus a few switches, and it appears to the computer as a class-compliant USB MIDI device with no drivers needed.

Design goals:

- **Motor-driven and manually overridable.** The host can move a wheel to a stored CC value, and the player can grab it and take over at any time.
- **Absolute position.** Each wheel knows where it is at power-up, so no homing run is needed.
- **Pin headroom.** Room for extra switches (articulation keys, latch, bank select) without a board change.
- **Clean power split.** USB carries data and logic power; a separate 12 V rail feeds the motors.

Status: the architecture below is agreed in principle. Nothing has been ordered, and the first step is a one-motor prototype.

## Bill of materials

Quantities are for one finished box. Items marked open still need a decision or a check before ordering.

| # | Item | Qty | Purpose | Status |
| --- | --- | --- | --- | --- |
| 1 | Raspberry Pi Pico (RP2040), or Pico 2 (RP2350) | 1 | MCU: USB MIDI, FOC control, switch input | Decided: RP2040 family. Open: Pico vs Pico 2 vs Nano RP2040 Connect |
| 2 | 2208 gimbal BLDC motor with integrated AS5600, 7,4–16 V | 4 | Drives each wheel and senses its absolute angle | Decided. Open: verify sensor wiring and pole pairs on arrival |
| 3 | SimpleFOCMini BLDC driver | 4 | 3-phase driver per motor | Decided. Open: v1.x (DRV8313) or v2.3 |
| 4 | SparkFun Qwiic Mux (TCA9548A, 8 ch) | 1 | Gives each AS5600 (fixed address 0x36) its own I2C channel | Decided |
| 5 | Qwiic cable to female jumper / breadboard (100 mm) | 5 | Pico to mux, mux to each AS5600 | Decided. Open: final lengths |
| 6 | Momentary push buttons, panel mount | 4–8 | Articulation keys, latch, bank, "park" | Open: count, type, LEDs |
| 7 | 12 V 2 A DC power adapter (barrel 5,5/2,1 mm), or USB-C PD charger + 12 V PD trigger board | 1 | Motor power rail | Open: which of the two |
| 8 | Panel-mount DC barrel jack, or USB-C PD trigger board | 1 | Motor power input | Follows item 7 |
| 9 | Electrolytic capacitor 470 µF, 25 V | 1–4 | Bulk capacitance on the motor rail | Decided. Open: one central or one per driver |
| 10 | Ceramic capacitor 100 nF | 4–6 | Local decoupling at drivers and mux | Decided |
| 11 | Fuse or polyfuse, 2,5–3 A, + power switch | 1 + 1 | Protect motor rail, allow motors off with MIDI still on | Open |
| 12 | Schottky diode (e.g. 1N5822) or ideal-diode module | 1 | Reverse-polarity protection on 12 V input | Open |
| 13 | Panel-mount USB-C (or USB-B) extension to Pico | 1 | Data and logic power from the computer | Open: connector type |
| 14 | Perfboard or custom PCB, pin headers, JST-XH / Dupont connectors | 1 set | Wiring backbone | Open: perfboard for prototype, PCB later |
| 15 | Silicone wire 22 AWG (motor phases, 12 V) and 26–28 AWG (signals) | 1 set | Harness | Decided |
| 16 | 3D-printed wheels, hubs, motor mounts, enclosure | 4 wheels + housing | Mechanics | Open: design |
| 17 | M2 / M2,5 / M3 screws, heat-set inserts | 1 set | Assembly | Open: sizes follow motor mount holes |
| 18 | Rubber feet, optional wheel grip tape or TPU tyre | 1 set | Feel and stability | Optional |

## Component details

### 1. Controller board: Raspberry Pi Pico (RP2040)

The RP2040 does class-compliant USB MIDI natively through TinyUSB, has 16 PWM channels and two cores. One core runs USB MIDI, switches and the CC logic; the other runs the four FOC loops.

- **Why not the others.** Uno R3 and Mega 2560 have no native USB, so MIDI would need reflashing the 16U2 chip. The Uno R4 core disables TinyUSB MIDI. Micro and Leonardo have too few PWM pins and too little CPU for 4 FOC loops.
- **Pin budget on a Pico (26 GPIO).** 12 PWM for the motors, 1 shared enable for all drivers (or 4 separate), 2 for I2C. That leaves 8–11 GPIO for switches and LEDs.
- **Pico vs Nano RP2040 Connect.** The Pico is cheaper and exposes more free GPIO. The Nano Connect has Wi-Fi/BLE we don't need, and some of its pins are tied to the onboard IMU and radio module. Recommendation: Pico.
- **Pico 2 (RP2350) option.** Same footprint, faster, 24 PWM channels, and SimpleFOC supports it since v2.3.5. Its early silicon has an input pull-down erratum, so wire switches with pull-ups either way.
- **PWM pin caution.** GPIO n and n+16 share the same PWM channel on RP2040. Pick 12 motor pins so that no two share a channel.

### 2. Motors: 2208 gimbal BLDC with integrated AS5600

Gimbal motors have high-resistance windings for slow, smooth, precise motion, which fits a wheel that moves a few hundred degrees at most. Steppers were considered first and dropped because they cog and resist when turned by hand.

- **Manual override.** A gimbal BLDC is easy to backdrive. With FOC, the firmware can sense the player's hand as position error and either yield or add a haptic spring, detents or an end stop.
- **Absolute sensor.** The AS5600 gives 12-bit absolute angle (4.096 steps, about 0,088°), so the wheel position is known at power-up with no homing.
- **Hollow shaft.** Useful for running the sensor cable or fixing a printed hub.
- **To verify on arrival:** pole pair count (often 7), phase resistance, whether the AS5600 board runs on 3,3 V, and which pins (I2C, PWM out, analog out) are broken out.

### 3. Drivers: SimpleFOCMini

One small 3-phase driver per motor, made for the SimpleFOC library. Each needs 3 PWM inputs and an enable, so 4 drivers take 12 PWM pins.

- **Versions.** The common v1.x boards use the TI DRV8313 (about 8–30 V). The newer v2.3 is rated 5–35 V and up to 8 A. Either is plenty for gimbal motors at 12 V.
- **Logic level.** 3,3 V PWM from the Pico drives it directly.

### 4. I2C multiplexer: SparkFun Qwiic Mux (TCA9548A)

All four AS5600 sensors have the fixed address 0x36, so they can't share one bus. The mux gives each sensor its own channel, and 4 of its 8 channels stay free.

- Runs at 3,3 V, matching the Pico. Run the bus at 400 kHz.
- Selecting a channel is a single byte written to address 0x70, so the SparkFun library is optional.
- Timing estimate: one channel switch plus one 2-byte angle read takes roughly 0,1–0,2 ms at 400 kHz. Reading all four sensors takes under 1 ms, which supports a FOC loop of roughly 1 kHz per motor. That is enough for a haptic wheel but should be confirmed on the prototype.
- Alternative if I2C turns out too slow: read the AS5600 PWM output with the RP2040 PIO. The Pico has only 3 free ADC pins, so the analog output can't cover all four sensors.

### 5. Switches

4–8 panel-mount momentary buttons for articulation keyswitches, a latch or hold, bank select, and a "park" function that returns all wheels to a default. Wire them to GPIO with internal pull-ups, debounced in firmware. If more are needed later, a second I2C GPIO expander on a free mux channel adds 8–16 inputs without touching the Pico pins.

### 6. Power parts

USB from the computer powers the Pico, mux and sensors and carries MIDI. A separate 12 V rail powers the four drivers. Grounds are joined at one point. A 470 µF bulk capacitor sits on the motor rail, with 100 nF ceramics at each driver. A fuse and a switch on the 12 V input let the motors be cut while MIDI stays alive. The section Power budget below has the numbers.

### 7. Wiring and mechanics

Perfboard and Dupont/JST connectors for the prototype, a small custom PCB once the design is stable. Motor phases and 12 V use 22 AWG silicone wire; signals use 26–28 AWG. The wheels, hubs, motor mounts and enclosure are 3D-printed; a TPU tyre or grip tape on the wheel edge would make the feel closer to a real mod wheel.

### 8. Software stack

| Library | Role | Maintenance check |
| --- | --- | --- |
| [Arduino-Pico core](https://github.com/earlephilhower/arduino-pico) (Earle Philhower) | RP2040/RP2350 Arduino core with TinyUSB | Actively maintained |
| [Adafruit TinyUSB](https://github.com/adafruit/Adafruit_TinyUSB_Arduino/releases) | Class-compliant USB MIDI device | Latest release 3.8.1, 20 Nov |
| [SimpleFOC (Arduino-FOC)](https://www.github.com/simplefoc/Arduino-FOC/releases) | FOC motor control, haptics | v2.4.0, 2026-02-19; RP2040 fixes in v2.3.4, RP2350 in v2.3.5 |
| [FortySevenEffects MIDI Library](https://github.com/FortySevenEffects/arduino_midi_library) | Optional MIDI message API on top of TinyUSB | Stable, low activity |
| [Control Surface](https://github.com/tttapa/Control-Surface) | Optional higher-level alternative | Open: no recent formal release; verify RP2040 USB MIDI support |

The existing fork of lathoub/Arduino-USBMIDI is built on Arduino MIDIUSB, which doesn't run on RP2040, so it is not used here.

## Power budget

The logic side fits easily in the computer's USB port; the motors need their own 12 V supply. A computer's USB-C port gives 5 V only, so it can't run motors rated 7,4–16 V without a boost converter, and a boost from a laptop port would be noisy and marginal.

| Rail | Load | Estimate |
| --- | --- | --- |
| USB 5 V (from computer) | Pico, mux, 4 × AS5600, switch LEDs | 100–150 mA, under 1 W |
| 12 V motor rail | 4 × gimbal motor + driver, idle or holding position | about 2–5 W in total |
| 12 V motor rail | All 4 motors moving or resisting the hand at the voltage limit | about 15–25 W peak |
| 12 V supply rating | 12 V 2 A adapter (24 W) or 12 V PD profile at 1,5–3 A | covers the peak with margin |

The motor figures are approximate, based on typical 2208 gimbal winding resistance of about 8–15 Ω. They should be measured on the prototype. Setting `voltage_limit` in SimpleFOC (for example 6 V) caps the current per motor and keeps the motors cool, since gimbal motors heat up when they hold against a hand for long.

Rules for the motor rail:

- Join USB ground and 12 V ground at one point.
- Never feed 12 V into the Pico's VBUS or VSYS.
- Put the 470 µF bulk capacitor near the drivers to absorb regenerated energy when the player spins a wheel by hand.
- If the 12 V rail is off, the firmware should notice (no motor response) and fall back to sensor-only mode, so the wheels still send CC.

## Open items and prototype plan

Build one motor and one driver first, then scale to four. This proves the parts that carry the most risk before the full order.

Prototype parts: 1 Pico, 1 motor with AS5600, 1 SimpleFOCMini, the Qwiic Mux, 2 Qwiic cables, the 12 V supply, the 470 µF capacitor, a breadboard and 1 button.

1. Read the AS5600 angle through the mux and send it as a CC over USB MIDI.
2. Run the motor in SimpleFOC closed-loop angle mode with a low voltage limit.
3. Receive a CC from the DAW and move the wheel to it.
4. Test manual override: grab the wheel, detect the hand, yield, and send the new CC.
5. Measure current at 12 V, holding and fighting the hand, and check motor heat over 10 minutes.
6. Add a second sensor on the mux and measure the loop rate with two motors.

Open decisions:

- [ ] Pico or Pico 2 (RP2350)
- [ ] SimpleFOCMini v1.x or v2.3
- [ ] 12 V adapter or USB-C PD charger with trigger board
- [ ] Number and type of switches, with or without LEDs
- [ ] Panel connector for USB (USB-C or USB-B)
- [ ] I2C fast enough for 4 sensors, or switch to PWM sensor reading
- [ ] Control Surface or plain TinyUSB MIDI + MIDI Library
- [ ] Wheel, mount and enclosure design
- [ ] Override behaviour: free yield, spring back, or detents per CC

## Sources

- [SimpleFOCMini documentation](https://docs.simplefoc.com/simplefocmini)
- [SimpleFOC releases](https://www.github.com/simplefoc/Arduino-FOC/releases)
- [Adafruit TinyUSB releases](https://github.com/adafruit/Adafruit_TinyUSB_Arduino/releases)
- [Control Surface repository](https://github.com/tttapa/Control-Surface)
