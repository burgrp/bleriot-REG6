# BleRiot REG6

REG6 is a six-channel solid-state-relay controller built around a
PY32F030 and PAN2110. This repository contains the KiCad hardware and a
standalone TinyGo/BleRiot module under `fw/` that exposes one integer percentage
for each channel.

![REG6 - top](top.png)
![REG6 - bottom](bot.png)

## Hardware

The firmware targets a PY32F030x8 at 24 MHz. TIM1 and TIM3 generate all six
PWM outputs in hardware at a common 24 kHz frequency. Each analog path uses a
loaded two-stage 1.5 kOhm/100 nF RC ladder, whose poles are approximately
405 Hz and 2.78 kHz, followed by an LM358 with a nominal gain of 1.56. At 50%
duty, the ideal nominal filter model predicts about 12 mV peak-to-peak ripple
at 24 kHz, compared with about 2.56 V peak-to-peak at 1 kHz. The PAN2110 uses the
BleRiot three-wire SPI driver, and six chained WS2812B LEDs report channel and
link state.

| Function | MCU pin | Peripheral | Alternate function |
|---|---|---|---:|
| PWM channel 1 | PA8 | TIM1_CH1 | AF2 |
| PWM channel 2 | PA9 | TIM1_CH2 | AF2 |
| PWM channel 3 | PA10 | TIM1_CH3 | AF2 |
| PWM channel 4 | PB4 | TIM3_CH1 | AF1 |
| PWM channel 5 | PB5 | TIM3_CH2 | AF1 |
| PWM channel 6 | PF3 | TIM3_CH3 | AF13 |
| PAN2110 CSN | PF1 | GPIO | - |
| PAN2110 SCK | PA2 | GPIO, bit-banged SPI | - |
| PAN2110 DATA | PA3 | GPIO, bidirectional SPI | - |
| WS2812B data, D1-D6 | PF4 | GPIO | - |

The development inventory uses raw RF channel 37 with BLE Coded PHY S8. Its
address and XTEA key were generated offline with BleRiot's `node new` command
and are baked into the image by `node build`. This checked-in identity is public
bench provisioning; deployments must use a separately generated private
inventory identity and key.

## Registers

The `ssr` inventory instance publishes exactly these writable Registry
registers:

| Registry name | Wire tag | Registry type | Range |
|---|---:|---|---:|
| `ssr.channel.1` | 1 | int | 0..100 |
| `ssr.channel.2` | 2 | int | 0..100 |
| `ssr.channel.3` | 3 | int | 0..100 |
| `ssr.channel.4` | 4 | int | 0..100 |
| `ssr.channel.5` | 5 | int | 0..100 |
| `ssr.channel.6` | 6 | int | 0..100 |
| `ssr.watchdog` | 7 | int | 0..60 seconds |

Values are direct integer percentages on the Registry and `int32` wire protocol.
Firmware clamps assignments to 0..100, and a Registry NULL assignment clears
that channel to zero. `ssr.watchdog` is a lease counter. Positive writes arm it
for up to 60 seconds, with larger values clamped to 60; zero, negative, and NULL
writes expire it. Reads return the remaining whole seconds rounded up, or zero
at and after the monotonic deadline.
Register tags are permanent wire identities and must not be renumbered or
reused.

## Status And Safety

While BleRiot is online and the watchdog is armed, each LED represents its
matching channel level. Status indicators use the WS2812 driver's global
brightness of 128/255 (approximately 50%); normal channel colors render at half
that, approximately 25%.

The watchdog starts expired. While it is expired, channel SET requests are
acknowledged but ignored. Expiry clears all six retained channel levels and
forces both PWM timers to 0% duty. Writing a positive watchdog value re-arms
channel writes but does not restore cleared levels; every active channel needs
a fresh SET. While the radio remains online and the watchdog is expired, only
D2 blinks pure blue using the BleRiot heartbeat phase.

The node starts offline. After valid reception stops for the configured
timeout (10 seconds by default), firmware clears all six channels.
D1 pulses orange-red for 200 ms each second.
This indication has priority over blue D2.

The [shared BleRiot adapter](https://github.com/burgrp/bleriot/tree/main/lib/node/pan211x)
handles PAN2110 recovery. It reinitializes the radio after 30 seconds
without a locally completed reply transmission.
After an initialization failure, it retries after five seconds.
Before recovery, REG6 clears PWM outputs and cancels the watchdog lease.
Output operation requires a new positive watchdog write and fresh channel commands.
RTT reports a reply timeout after previous contact and the first
initialization error in each series. Verify restored contact at the hub.

## Build And Run

The prepared recovery version uses released PAN211x `v1.0.2` and
BleRiot `lib v1.14.0` modules from `fw/go.mod`.
`go mod tidy` and `go test ./...` passed with `GOWORK=off`.
The target firmware tag, `fw/v0.2.3`, is not yet published.
Use only released dependencies with `GOWORK=off`.
Do not use `replace`, `go.work`, or local module copies as dependencies.
Preparation used `GOPROXY=direct` and a temporary
`GONOSUMDB=github.com/burgrp/tinygo-drivers/pan211x` exception because public
checksum verification was unavailable for the driver.
The public database verified the BleRiot library.
`fw/go.sum` contains the dependency checksums.
Install TinyGo and the PY32 pyOCD pack, then run:

```sh
go -C fw test ./...
make -C fw build
make -C fw install-pack
make -C fw flash
```

Firmware v0.1.0 was built with Go 1.26.3, TinyGo commit
`f8e1f465ecae33c58772c099f9b7667c00cea9c1`, LLVM 18.1.8, pyOCD 0.44.0, and
the Puya PY32F030 CMSIS pack 1.2.8.

`make -C fw flash` builds the `ssr` inventory instance, programs it through
pyOCD, and opens RTT under reset. Confirm the intended board and probe before
using that target. To inspect generated firmware without flashing:

```sh
go -C fw run ./cmd/dev node build --name ssr
go -C fw run ./cmd/dev node gen --name ssr
```

Run the hub against a Registry service with:

```sh
go -C fw run ./cmd/dev hub --registry http://localhost:8080 --diagnostics rf
```

With the hub and Registry running, `./fw/color-test.sh` continuously renews a
five-second watchdog lease before writing the six demonstration channel levels.
Set the `REGISTRY` environment variable to use a URL other than
`http://localhost:8080`.

`make -C fw new` prints another random inventory stub; it does not update the
checked-in development identity automatically.

## Bench Validation

Perform initial validation with low-voltage loads only and no mains connected:

1. Build and flash the firmware, then verify D1 pulses orange-red and every PWM pin
   is low before the hub sends a valid packet.
2. Start the hub, arm `ssr.watchdog`, and write 0, 50, and 100 to each Registry
   channel in turn.
   Scope PA8, PA9, PA10, PB4, PB5, and PF3; expect a constant low at 0%, a
   24 kHz waveform at 50%, and a constant high at 100% duty.
3. Confirm D1-D6 track their corresponding values using the configured level
   colors, with the chain limited to approximately 25% brightness.
4. Set a short watchdog lease and all channels nonzero, then stop renewing the
   watchdog while RF stays online. Verify every PWM output goes low, all channel
   GETs return zero, and only D2 blinks pure blue. Confirm channel SETs remain
   ineffective until the watchdog is re-armed, and that re-arming alone does
   not restore outputs.
5. Set nonzero channel levels and stop RF traffic for at least 30 seconds.
   Verify that outputs go low and D1 pulses orange-red.
   Verify the radio recovery attempt in RTT.
6. Restore RF traffic without writes and verify that outputs stay low.
   Verify that lease renewal alone does not enable outputs.
   Only fresh channel commands may change outputs.
7. With PAN2110 unavailable at startup, verify zero PWM, orange-red D1,
   and the first initialization error in RTT.
   Make the radio available and verify restored hub contact without a node restart.

After logic-level validation, verify the complete channel output stages and
load polarity against the schematic before connecting actual SSR loads.