# UNIX Fit SB-990 PRO Bluetooth protocols

Protocol notes for the UNIX Fit SB-990 PRO spin bike. The bike has one controller and two radio modules. Each module speaks two protocols: the FitShow bike-console protocol on service `FFF0` and the standard Fitness Machine Service (FTMS) `1826`.

The notes describe one unit. Another bike with a FitShow module may behave differently: the two modules on this bike already do.

Not affiliated with UNIX Fit or FitShow.

## The bike

| Part       | What it is                                                                                            |
| ---------- | ----------------------------------------------------------------------------------------------------- |
| Resistance | permanent magnets on a plate moved by a 6 V motor, 36 levels, set from a knob on the handlebar        |
| Console    | the knob display: level, speed, time, distance, calories, heart rate. No cadence or power             |
| Power      | a generator on the flywheel and, presumed, a battery; no mains. A USB-C cable also powers the console |
| Controller | board `PCB-V1.0`. Computes speed, power and calories from crank revolutions and the level             |
| FS         | module `FITSHOW` `FS-BT-D2`, software 1.3.9. Advertises as `FS-` and six hex digits                   |
| YPB        | module `YPB`, firmware 4.0.1.3, Telink chip. Advertises as `YPBMC` and four hex digits                |
| Heart rate | bundled arm band `HW401L`. YPB connects to it; the value reaches the frames of both modules           |

```mermaid
flowchart LR
  app[App or watch]
  fs["FS<br/>FITSHOW FS-BT-D2"]
  ypb["YPB<br/>YPB 4.0.1.3"]
  ctrl[Controller PCB-V1.0]
  band[Heart-rate sensor]
  app -->|"FTMS 1826, FitShow FFF0"| fs
  app -->|"FTMS 1826, FitShow FFF0"| ypb
  fs -->|"bike-console frames"| ctrl
  ypb -->|"bike-console frames"| ctrl
  ypb -->|"BLE 180D, as central"| band
```

## Main results

- Both modules stream the same controller values without polling: FitShow `0x42` and `0x43 0x01`, and FTMS Indoor Bike Data. YPB sends about 5 frames of each kind per second, FS one. FS streams only once the CCCD of `2AD2` is written next to the one of `FFF1`; subscribed to `FFF1` alone, it answers polls and sends nothing else. [fitshow.md](docs/fitshow.md#who-sends-what)
- FitShow `0x44 0x05` sets the level by the knob number, all 36 levels on both modules. It is the only FitShow command that moves the level: step `0x06`, modes `0x0B`, lock `0x0C` and programs `0x0D` do not. [fitshow.md](docs/fitshow.md#0x44-control)
- FTMS Set Target Resistance encodes the level differently: YPB takes units of 0.1 as the specification says, two bytes for levels above 25; FS takes a 0-255 scale, `level = parameter * 36 // 255`. [ftms.md](docs/ftms.md#set-target-resistance)
- FTMS Indoor Bike Simulation moves the level by grade only, by a different rule on each module. Set Target Inclination put YPB on level 5 for every inclination tried and leaves the level on FS. Target power, target heart rate and pause change nothing. [ftms.md](docs/ftms.md#control-point-2ad9)
- The pedals drive the state: pause after 5 s still, idle with totals cleared after 65 s. Without the USB-C cable the console sleeps after 180 s, also with a client connected; with the cable it stayed awake for 20 minutes. [fitshow.md](docs/fitshow.md#0x42-status)
- Speed and power are computed, not measured: `speed = 0.317 * cadence` km/h, `power = cadence * (1.42 + 0.0975 * level)` W, checked on all 36 levels at 24-62 rpm. [fitshow.md](docs/fitshow.md#speed-and-power-are-computed)
- In `0x43 0x01` the heat field counts 0.1 kcal and the count field counts crank revolutions of 5.28 m. [fitshow.md](docs/fitshow.md#0x43-workout-data)
- YPB reports a level change in FTMS `2ADA` as the size of the step, not the new level. [ftms.md](docs/ftms.md#fitness-machine-status-2ada)
- YPB connects to the heart-rate sensor as a BLE central and copies `2A37` notifications. Name, appearance and vendor fields of the sensor did not matter. The knob shows the same value. [heart-rate.md](docs/heart-rate.md)
- At rest both modules advertise as connectable. YPB asks for bonding and for connection parameters; FS does neither. YPB notifies without a CCCD write; FS does not. [standby.md](docs/standby.md)

## Using the bike from an app

- Read one module: both carry the same values. YPB sends five frames per second, FS one. On FS subscribe to `2AD2` as well, also to read FitShow frames only.
- Each module takes one connection, so a watch and an app can share a ride: the watch on YPB, the app on FS. Established with a [Garmin Venu X1](https://www.garmin.com/en-US/p/1510465/) as a smart trainer on YPB, recording cadence, speed and power, and the FitShow app or [MyWhoosh](https://www.mywhoosh.com/) on FS; FitShow changed the level. The watch did not add FS. On FS a simulation climbs steeply: a 4 % grade is level 36, see [ftms.md](docs/ftms.md#indoor-bike-simulation).
- Set the level with FitShow `0x44 0x05` and the knob number, the same on both modules. FTMS Set Target Resistance works too, but the encoding depends on the module.
- Do not rely on target power (ERG mode) or target heart rate: neither moves the level. A simulation moves the level by grade only.
- Treat power, speed and calories as computed values. After a level change power follows at the next refresh, up to 5 s later.
- Expect the console to sleep 180 s after the last crank stroke when the USB-C cable is not plugged in, also with a client connected.

## Statuses

Every statement in the documents carries one of two statuses.

| Status      | Meaning                                                                                                                               |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Established | Observed on this unit. Confirmation is a field change in the next frame or a match with the console display, not a success code alone |
| Presumed    | Rests on few points, on an analogy or on a fit. The text says what it rests on                                                        |

## How the data was obtained

A Linux host with BlueZ connected to each module as a GATT client, one connection per module, and logged every advertisement, read, write, notification and error with its raw bytes. Values were decoded afterwards from the same bytes. Console numbers were read from the display and logged next to the frames. For the heart-rate tests a second adapter played a BLE heart-rate sensor, and `btmon` recorded the ATT exchange. In the standby connection tests the host itself answered or ignored the Security Request and the connection-parameter request.

Byte dumps in the documents are hex, one frame per line, as received. `tx` is a write to the module, `rx` a notification from it. Device addresses and serial numbers are masked. This repository holds protocol notes only: no scripts, no captures and no device addresses.

## Do not send

These were never sent to this controller, on purpose.

| What                                      | Why                                                                                      |
| ----------------------------------------- | ---------------------------------------------------------------------------------------- |
| FitShow treadmill commands `0x51`-`0x53`  | Another protocol on the same frame. State 3 means running on a treadmill and paused here |
| Anything to the Telink OTA service on YPB | Firmware update service                                                                  |
| `0x44 0x0A` (user record)                 | Writes user data into the controller                                                     |

## Documents

| File                                     | What is in it                                                          |
| ---------------------------------------- | ---------------------------------------------------------------------- |
| [docs/fitshow.md](docs/fitshow.md)       | Frame, commands `0x41`-`0x44` and `0x50`, computed values, advertising |
| [docs/ftms.md](docs/ftms.md)             | The two modules, GATT, FTMS features, data layouts, control results    |
| [docs/standby.md](docs/standby.md)       | Idle advertising, SMP, connection parameters, MTU                      |
| [docs/heart-rate.md](docs/heart-rate.md) | The arm band, the heart-rate byte, which sensors are accepted          |

## Sources

Vendor documents from [fitshow.com/download](https://fitshow.com/download/), in Chinese. Copies in [sources/](sources/):

| File                                                                                                           | Document                               |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [fitshow-bike-console-protocol-v1.0-2016-05-01.pdf](sources/fitshow-bike-console-protocol-v1.0-2016-05-01.pdf) | Bike console protocol v1.0, 2016-05-01 |
| [fitshow-bluetooth-module-manual.pdf](sources/fitshow-bluetooth-module-manual.pdf)                             | Bluetooth module manual                |
| [fitshow-treadmill-protocol-v1.1-2017-08-20.pdf](sources/fitshow-treadmill-protocol-v1.1-2017-08-20.pdf)       | Treadmill protocol v1.1, 2017-08-20    |

FTMS: [Fitness Machine Service 1.0](https://www.bluetooth.com/specifications/specs/fitness-machine-service-1-0/), Bluetooth SIG.

## License

Copyright (c) 2026 Pavel Bychko.

[CC BY 4.0](LICENSE), except the vendor documents in `sources/`, which belong to FitShow.
