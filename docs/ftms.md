# FTMS and the two modules

Both modules expose the Fitness Machine Service `1826` as an indoor bike next to the FitShow service `FFF0`. Data fields come from one controller. Control commands do not: the same FTMS opcode encodes the level differently on the two modules.

Bit names and field layouts are from the [Fitness Machine Service 1.0](https://www.bluetooth.com/specifications/specs/fitness-machine-service-1-0/) specification. Statuses: [README](../README.md#statuses).

## The modules

|                     | FS                                                               | YPB                                                                  |
| ------------------- | ---------------------------------------------------------------- | -------------------------------------------------------------------- |
| Address             | random static                                                    | public, Telink OUI `A4:C1:38`                                        |
| Manufacturer `2A29` | `FITSHOW`                                                        | `YPB`                                                                |
| Model `2A24`        | `FS-BT-D2`                                                       | `YPB`                                                                |
| Hardware `2A27`     | `1.0`                                                            | `1.0`                                                                |
| Firmware `2A26`     | not present                                                      | `4.0.1.3`                                                            |
| Software `2A28`     | `1.3.9`                                                          | `4.0.1`                                                              |
| Serial `2A25`       | present                                                          | 12 hex digits; the name ends with the last four                      |
| System ID `2A23`    | ASCII of the last two address bytes                              | the serial bytes in reverse order                                    |
| Other in `180A`     | `2A46` = `FS-Update_1.0`; `2A51` and `2A5D` = the module address | -                                                                    |
| Services            | `1800`, `180A`, `FFF0`, `1826`                                   | `1800`, `1801`, `180A`, `FFF0`, `1826`, `F8C0`, `MRK-HR`, Telink OTA |

`2A46`, `2A51` and `2A5D` are standard UUIDs of other services; FS puts them in Device Information.

The module housing visible through the oval window of the bike frame reads `BC850运动秀-20251011ML` and `Ver:4.0.4`. The string `FS-BT-D2` is not printed on it.

Each module accepts one connection. A phone app connected to a module blocks every other client of that module. Advertising, SMP, connection parameters and MTU: [standby.md](standby.md).

## Declared features and ranges

| Characteristic                 | FS                        | YPB                       |
| ------------------------------ | ------------------------- | ------------------------- |
| `2ACC` Fitness Machine Feature | `84 56 00 00 0E 00 00 00` | `87 52 00 00 04 00 00 00` |
| `2AD4` speed range             | not present               | `00 00 0F 27 01 00`       |
| `2AD5` incline range           | not present               | `00 00 00 00 00 00`       |
| `2AD6` resistance range        | `0A 00 68 01 0A 00`       | `0A 00 68 01 0A 00`       |
| `2AD7` heart-rate range        | `00 00 FA 00 01 00`       | `00 00 00 00 00 00`       |
| `2AD8` power range             | `0A 00 0F 27 0A 00`       | `00 00 E8 03 01 00`       |
| `2AD3` training status         | `01 01`                   | `01 01`                   |

Decoded by the specification:

| Field            | FS                                                            | YPB                                                                       |
| ---------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Machine features | distance, resistance, energy, heart rate, elapsed time, power | average speed, cadence, distance, resistance, energy, elapsed time, power |
| Target settings  | inclination, resistance, power                                | resistance                                                                |
| Resistance range | 1.0-36.0, step 1.0 (units of 0.1)                             | same                                                                      |
| Power range      | 10-9999 W, step 10                                            | 0-1000 W, step 1                                                          |
| Heart-rate range | 0-250, step 1, read as three uint16                           | all zero                                                                  |
| Speed range      | -                                                             | 0.00-99.99 km/h, step 0.01                                                |

- FS does not declare cadence, but its Indoor Bike Data carries cadence. It declares inclination as a target; the bike has no incline mechanism.
- Both modules declare the same resistance range, yet FS does not read Set Target Resistance in those units, see [Set Target Resistance](#set-target-resistance).
- `2AD7` has 6 bytes on both modules; the specification defines three uint8 fields, 3 bytes. Read per the specification, FS would give minimum 0, maximum 0, increment 250.
- `2AD3` notifies with each console state change. The second byte: `0x01` Idle, `0x0D` Manual Mode (Quick Start). The first byte sets the "string present" flag, but no string follows. Established:

  | Console event               | FS                    | YPB                   |
  | --------------------------- | --------------------- | --------------------- |
  | pedalling starts or resumes | `01 0D`, `2ADA 04`    | `01 0D`, `2ADA 04`    |
  | pause, 5 s after the pedals | `01 01`, `2ADA 02 02` | `01 0D`, `2ADA 02 02` |
  | idle, 65 s after the pedals | `01 01`, `2ADA 02 01` | `01 01`, `2ADA 02 01` |
  | FTMS Reset `01` through FS  | `01 0D`, `2ADA 04`    | -                     |

## Indoor Bike Data, 2AD2

Established: each module alternates two frames. One carries heart rate and energy, the other does not. Bit `0x0100` adds expended energy (total kcal W, per hour W, per minute B). Bit `0x0200` adds one heart-rate byte.

Level 20, 50 rpm, the same second on both modules:

```text
YPB
rx 2AD2  75 00 64 00 CB 0E 00 14 00 A8 00
         flags 0x0075: no speed, cadence 50.0, distance 3787 m, resistance 20, power 168 W
rx 2AD2  00 0B 30 06 66 00 00 00 00 00 74 03
         flags 0x0B00: speed 15.84 km/h, energy 102 kcal, hr 0, elapsed 884 s

FS
rx 2AD2  54 0B 30 06 64 00 CB 0E 00 A8 00 65 00 00 00 00 00 73 03
         flags 0x0B54: speed 15.84, cadence 50.0, distance 3787 m, power 168 W,
         energy 101 kcal, hr 0, elapsed 883 s
rx 2AD2  21 00 14 00
         flags 0x0021: no speed, resistance 20
```

The resistance field equals the knob number on both modules. Cadence and power change at the same refresh as in FitShow, about every three crank revolutions, see [fitshow.md](fitshow.md#speed-and-power-are-computed).

Energy is the heat counter of FitShow `0x43 0x01` in whole kilocalories. The modules convert it differently. YPB rounds heat / 10, FS drops the remainder. Established. That is why the frames above show 102 and 101 at heat 1016.

## Cross Trainer Data, 2ACE

FS notifies `2ACE` next to `2AD2` although it advertises an indoor bike; YPB has no `2ACE`. Decoded by the specification, the fields match the `0x42` frame of the same second: step rate is the cadence, resistance the level, power in whole watts. Total energy and elapsed time stay 0. A client that reads FS as a cross trainer gets cadence as steps per minute and no distance. Established.

## Fitness Machine Status, 2ADA

`04` is Started or Resumed by user, `02 01` and `02 02` Stopped and Paused by user. Both modules send them with `2AD3` at each console state change, see [the table above](#declared-features-and-ranges).

`07 xx` is Target Resistance Level Changed. By the specification the parameter is the new target level in units of 0.1. YPB sends the size of the level change instead, in units of 0.1 and without sign: `07 0A` for one step, `07 6E` for the drop 12 -> 1. Established on 132 notifications. YPB sends `07` when the level byte changes, whatever changed it: the knob, FitShow, FTMS or a command through FS. FS sends no `07`; its `2ADA` carries only `04`, `02 01` and `02 02`.

No `07` comes:

- after a command that leaves the level, such as resistance 14 at level 1. Established;
- when the console goes idle and drops to level 1. Established;
- after a change of more than 25 levels, whose value from 260 up does not fit one byte. Presumed from one change, 36 -> 9.

A series of level changes on YPB. Each `07` came with the new level byte in `0x42`:

```text
level byte in 0x42   12      18      20      22      27      36      9       12
rx 2ADA                  07 3C   07 14   07 14   07 32   07 5A   -       07 1E
step x 10                60      20      20      50      90      270     30
```

## Control Point, 2AD9

Answers are `80` + opcode + result: `01` success, `02` opcode not supported, `04` invalid parameter. Request Control `00` and Start or Resume `07` succeed on both modules.

YPB indicates the answer about 30 ms after the write, before the stack reports the write done. FS answers about 130 ms after the write. A client that starts listening only after its write returns misses the YPB answer.

```mermaid
sequenceDiagram
    participant C as central
    participant M as module

    C->>M: ATT Write, 2AD9, FTMS opcode
    Note over C,M: YPB about 30 ms, FS about 130 ms
    M->>C: ATT Handle Value Indication, 2AD9<br/>80 + opcode + result
```

A success code says only that the module took the command. What the console did is in the next `0x42`:

| Opcode | Command                   | FS                                                                 | YPB                                 |
| ------ | ------------------------- | ------------------------------------------------------------------ | ----------------------------------- |
| `01`   | Reset                     | `01`; `2AD3` `01 0D` and `2ADA` `04`, level and totals stay        | `01`, level stays                   |
| `03`   | Set Target Inclination    | `01`; sends a level command, level stays for -1, 0.5, 1, 2 and 4 % | `01`; level 5, see below            |
| `04`   | Set Target Resistance     | `01`, see below                                                    | `01`, see below                     |
| `05`   | Set Target Power          | `01`, level stays, see below                                       | `01`, level stays, see below        |
| `06`   | Set Target Heart Rate     | `01`, level stays for 60 s at target 121 with the pulse at 98-102  | `02`, not supported                 |
| `08`   | Stop or Pause, `02` pause | `01`, state 2 stays while pedalling                                | `01`, state 2 stays while pedalling |
| `11`   | Indoor Bike Simulation    | `01`, see below                                                    | `01`, see below                     |

Established for every cell. The module passes some commands on to the console, and the console acknowledges them on `FFF1`, see [fitshow.md](fitshow.md#other-0x44-frames). Over 210 commands:

| Opcode | FitShow frames on `FFF1`, FS              | FitShow frames on `FFF1`, YPB |
| ------ | ----------------------------------------- | ----------------------------- |
| `00`   | none                                      | none                          |
| `03`   | level ack `02 44 05 41 03`                | level ack                     |
| `04`   | level ack and empty refusal `02 44 44 03` | level ack                     |
| `05`   | empty refusal                             | empty refusal                 |
| `06`   | none                                      | none                          |
| `07`   | start ack `02 44 02 46 03`                | none                          |
| `08`   | pause ack `02 44 03 47 03`                | pause ack                     |
| `11`   | level ack and empty refusal               | level ack                     |

The pause of both protocols comes from the pedals, see [fitshow.md](fitshow.md#0x42-status). YPB declares only resistance as a target setting, and the rejected heart rate agrees with that. FS declares inclination, resistance and power, and its heart-rate success changes nothing.

Set Target Inclination on YPB: 0.5 % and 1 %, each sent from level 12, gave level 5. 1, 2, 4 and -1 % sent after that left level 5. Presumed: YPB sets level 5 for any inclination.

### Set Target Resistance

On YPB the parameter is the level in units of 0.1, as the specification defines it, with the range 1.0-36.0 that `2AD6` declares. The remainder is dropped: level = parameter // 10. Established on 43 accepted parameters, each followed by the level byte: 10, 14, 15, 16, 19, 20, 21, 45, 55, 95, 99, 101, 105, each multiple of 10 from 30 to 250, 251, 255, 256, 260, 300, 350 and 360. 361 and 3 are rejected with `80 04 04`. Each accepted parameter is passed to the console as a FitShow level command, also when the level stays.

| Level    | Parameter | Level | Parameter | Level    | Parameter     |
| -------- | --------- | ----- | --------- | -------- | ------------- |
| rejected | 0-9       | 13    | 130-139   | 26       | 260-269       |
| 1        | 10-19     | 14    | 140-149   | 27       | 270-279       |
| 2        | 20-29     | 15    | 150-159   | 28       | 280-289       |
| 3        | 30-39     | 16    | 160-169   | 29       | 290-299       |
| 4        | 40-49     | 17    | 170-179   | 30       | 300-309       |
| 5        | 50-59     | 18    | 180-189   | 31       | 310-319       |
| 6        | 60-69     | 19    | 190-199   | 32       | 320-329       |
| 7        | 70-79     | 20    | 200-209   | 33       | 330-339       |
| 8        | 80-89     | 21    | 210-219   | 34       | 340-349       |
| 9        | 90-99     | 22    | 220-229   | 35       | 350-359       |
| 10       | 100-109   | 23    | 230-239   | 36       | 360           |
| 11       | 110-119   | 24    | 240-249   | rejected | 361 and above |
| 12       | 120-129   | 25    | 250-259   |          |               |

Parameters up to 255 fit one byte; from 256 the parameter takes two bytes.

```text
tx 2AD9  04 32         50 -> level 5
rx FFF1  02 44 05 41 03
rx 2AD9  80 04 01
tx 2AD9  04 68 01      360 -> level 36
rx FFF1  02 44 05 41 03
rx 2AD9  80 04 01
tx 2AD9  04 69 01      361
rx 2AD9  80 04 04      rejected, outside 1.0-36.0
```

On FS the parameter is a 0-255 scale: level = parameter * 36 // 255. Established at both edges of every level 1-28 and at 255, in the forms `04 xx` and `04 xx 00` alike, and for 64, 128 and 192.

```text
tx 2AD9  04 40                                           64
rx 2AD9  80 04 01
rx FFF1  02 44 05 41 03
rx FFF1  02 42 02 B4 04 09 26 00 00 DA 03 00 00 06 03    level 9, from 12
rx FFF1  02 44 44 03
```

| Level | Parameter | Level | Parameter | Level | Parameter |
| ----- | --------- | ----- | --------- | ----- | --------- |
| -     | 0-7       | 10    | 71-77     | 20    | 142-148   |
| 1     | 8-14      | 11    | 78-84     | 21    | 149-155   |
| 2     | 15-21     | 12    | 85-92     | 22    | 156-162   |
| 3     | 22-28     | 13    | 93-99     | 23    | 163-169   |
| 4     | 29-35     | 14    | 100-106   | 24    | 170-177   |
| 5     | 36-42     | 15    | 107-113   | 25    | 178-184   |
| 6     | 43-49     | 16    | 114-120   | 26    | 185-191   |
| 7     | 50-56     | 17    | 121-127   | 27    | 192-198   |
| 8     | 57-63     | 18    | 128-134   | 28    | 199-205   |
| 9     | 64-70     | 19    | 135-141   | 36    | 255       |

Parameters 0 and 7 at level 12 got `80 04 01`, the level ack and the refusal like any other parameter, and level 12 stayed. Presumed: FS sends level 0 and the console ignores it. A simulation grade of -4 % behaves the same, see [Indoor Bike Simulation](#indoor-bike-simulation).

The same bytes mean different levels on the two modules: `04 32` gives level 5 on YPB and level 7 on FS. A client has to pick the encoding per module.

### Set Target Power

Established on both modules: Set Target Power does nothing on this bike. Each target got `80 05 01` and the [empty refusal](fitshow.md#empty-refusal) `02 44 44 03`, the level byte stayed, and power stayed on the [fit](fitshow.md#speed-and-power-are-computed) for the level and cadence. Three series, each at level 12 after Request Control and Start or Resume `07`, 15 s per target:

| Module | Targets, W             |
| ------ | ---------------------- |
| YPB    | 179, 110, 220, 69, 138 |
| YPB    | 182, 112, 224, 70, 140 |
| FS     | 150, 90, 180, 60, 110  |

```text
YPB, level 12, 54 rpm, 140.2 W
tx 2AD9  05 B6 00                                        182 W, +30 %
rx FFF1  02 44 44 03
rx 2AD9  80 05 01
rx FFF1  02 42 02 B2 05 0C 2E 00 00 AA 04 00 00 7B 03    level 12, 46 rpm, 119.4 W = 46 * 2.59
```

### Stop or Pause

Both modules answer `08 02` (pause) with `80 08 01` and pass the FitShow pause to the console, but state 2 stays while the pedals turn. With the pedals still the console is in state 3 anyway. Established: the command does not pause.

### Indoor Bike Simulation

Only the grade moves the level. Established on FS: with a 1 % grade at level 22, wind speed -5 and 5 m/s, rolling resistance 0 and 0.0255 and wind coefficient 0 and 2.55 left level 22.

| Grade, % | -4    | -2  | -1  | 0   | 0.25 | 0.5 | 1   | 1.5 | 2   | 3   | 4   | 8        |
| -------- | ----- | --- | --- | --- | ---- | --- | --- | --- | --- | --- | --- | -------- |
| FS       | stays | 1   | 9   | 18  | 19   | 20  | 22  | 25  | 27  | 32  | 36  | 36       |
| YPB      | 1     | 1   | 1   | 1   | 2    | 3   | 5   | 7   | 9   | 13  | 17  | not sent |

Established. FS row: grades -4 % to 4 % in one series from level 12, 8 % in another. YPB row: -4 % to 4 % in one series from level 12. Every grade got `80 11 01` and a level command to the console, also when the level stayed.

YPB: level = 1 + 4 * grade, at least 1. FS: level 18 on a flat road, about 9 levels per percent down to -2 % and 4-5 levels per percent up, capped at 36. At -4 % sent from level 12, FS sent a level command that the console acknowledged, and the level stayed 12: the grade was ignored, not clamped to 1. Grades -2.5 %, -3 %, -3.5 % and -4 % sent one after another from level 1 left level 1, which does not tell the two apart. Presumed: below about -2 % FS computes a level below 1 and the console ignores it, as with resistance parameters 0-7.

For a rider the same road feels different on the two modules: a 4 % climb is level 17 on YPB and level 36 on FS, a flat road level 1 on YPB and level 18 on FS. Apps often scale the grade before they send it, so the level follows the grade the app sends, not the grade of the route.

## Private services of YPB

Nothing was written to any of them.

| Service                                                                       | Content                                                                                                                                                  |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `F8C0`                                                                        | eight read-only strings: `F8C1` `ThinkFIT`, `F8C2` `BIKE`, `F8C3` `TFCKIT`, `F8C4` a serial, `F8C5` `1.0`, `F8C6` `4.0.1`, `F8C7` `YPB`, `F8C8` `0x0000` |
| `59554c55-8000-6666-8888-4d4552414348` ("MRK-HR", ASCII `MERACH` in the tail) | characteristic `59554c55-0000-6666-8888-4d4552414348`, write and indicate. Subscribed 20 s while pedalling: nothing                                      |
| `d18d2c10-c44c-11e8-a355-529269fb1459`, inside `1826`                         | Fitness Extension Data, write and indicate. Subscribed 20 s: nothing                                                                                     |
| Telink OTA `00010203-0405-0607-0809-0a0b0c0d1912`                             | not opened                                                                                                                                               |
