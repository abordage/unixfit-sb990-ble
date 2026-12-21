# FitShow bike-console protocol

The FitShow "bike console" protocol (车表设备蓝牙协议, hardware communication v1.0, 2016-05-01) as observed on this unit. The vendor document covers exercise bikes, ellipticals, rowers and steppers. It is not the FitShow treadmill protocol, see [Treadmill commands](#treadmill-commands).

Statuses: [README](../README.md#statuses). FS and YPB are the two modules, see [README](../README.md#the-bike).

## Transport

| Item           | Value                                                                         |
| -------------- | ----------------------------------------------------------------------------- |
| Service        | `FFF0`, also listed in the advertisement                                      |
| App to module  | write to `FFF2` (write and write without response)                            |
| Module to app  | notify on `FFF1`                                                              |
| Operation size | under 20 bytes per the module manual                                          |
| UART side      | 8N1, auto baud from 4800, 9600, 19200, 38400, 115200. The module relays bytes |

The module manual describes `FFF0`/`FFF1`/`FFF2` and then prints a short command table. That table is the treadmill protocol, not this one.

## Frame

```text
02 | cmd [subcmd] | data... | fcs | 03
fcs = XOR of every byte between 02 and fcs
```

Multi-byte fields are little-endian. Types in the vendor document: B byte, W 16 bit, L 32 bit, N variable.

Established: every frame received from both modules passed the XOR check, 57359 frames. One frame in the vendor document does not: the `0x41 0x02` request is printed as `02 41 02 40 03`, while XOR gives `0x43`.

Frames contain no escaping. A parser that splits the stream on the first `03` byte breaks frames whose data contains `03`.

### Empty refusal

A four-byte frame `02 cmd cmd 03` carries no subcommand and no data. The FCS of the single byte `cmd` is `cmd` itself. Established: it answers every request below, and the request changes nothing in the following `0x42`.

| Frame         | After                                                                                             | Module tested |
| ------------- | ------------------------------------------------------------------------------------------------- | ------------- |
| `02 41 41 03` | `0x41 0x04` clock                                                                                 | both          |
| `02 43 43 03` | `0x43 0x02` and `0x43 0x03`                                                                       | both          |
| `02 44 44 03` | `0x44 0x06`                                                                                       | FS            |
| `02 44 44 03` | `0x44 0x0C`                                                                                       | FS            |
| `02 44 44 03` | `0x44 0x0B` and `0x44 0x0D`                                                                       | YPB           |
| `02 44 44 03` | FTMS commands that a module turns into `0x44` frames, see [Other 0x44 frames](#other-0x44-frames) | both          |
| `02 7F 7F 03` | the unknown command `02 7F 01 02 7C 03`                                                           | both          |

Presumed: the answer means "not implemented". The vendor document does not describe the frame. One controller sits behind both modules, yet `0x44 0x06` gets this frame through FS and the ack `02 44 06 42 03` through YPB, so at least one module answers that command itself.

## Who sends what

Established: `0x42` and `0x43 0x01` come without a request on both modules. YPB sends each every 200 ms, FS every second. `0x44` frames come only after a command, except the frames in [Other 0x44 frames](#other-0x44-frames).

FS sends this stream only after the client has written the CCCD of FTMS Indoor Bike Data `2AD2` as well as the one of `FFF1`. With the `FFF1` CCCD alone FS sends no `0x42` or `0x43`, also while the pedals turn, and answers polls only. YPB notifies even without a CCCD write, see [standby.md](standby.md#after-connect). Established on FS over five connections, one of them after the console had slept and woken again. Whether the `2AD2` CCCD alone, without the one of `FFF1`, starts the stream, and whether another FTMS CCCD does the same, was not tried.

```text
FS, CCCD of FFF1 only, pedals turning
                                                         no frame in 20 s
tx FFF2  02 42 42 03
rx FFF1  02 42 02 6D 07 01 3C 00 00 94 03 00 00 80 03    answer: state 2, level 1, cadence 60, power 91.6 W

FS, CCCDs of FFF1 and 2AD2, nothing written to FFF2, every second
rx 2AD2  54 0B 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 05 00
rx 2AD2  21 00 01 00
rx FFF1  02 43 01 05 00 00 00 00 00 00 00 47 03
rx FFF1  02 42 03 00 00 01 00 00 00 00 00 00 00 40 03
```

The document tells the app to poll status three times per second. Polling `02 42 42 03` and `02 43 01 42 03` also works: the answer is a frame with the same command code.

On FS a poll during the stream adds a frame but no data. With a poll every second at 64-68 rpm, `0x42` came twice a second: the stream kept its step of 988-1020 ms, and each answer came 150-180 ms from a stream frame with the same cadence. When the polls stopped, the stream went on at the same step. Established over one 15 s window.

On both modules the ride frames arrive with no prior write to `FFF2`. FS needs the two CCCD writes first:

```mermaid
sequenceDiagram
    participant C as central
    participant M as module

    opt FS
        C->>M: ATT Write Request, CCCD of FFF1, 01 00
        C->>M: ATT Write Request, CCCD of 2AD2, 01 00
    end
    Note over C,M: nothing written to FFF2
    loop ride stream
        M->>C: ATT Handle Value Notification, FFF1, 0x42
        M->>C: ATT Handle Value Notification, FFF1, 0x43 0x01
    end
```

## 0x50, model

The app identifies the machine by brand and model codes that FitShow assigns.

```text
tx FFF2  02 50 00 50 03
rx FFF1  02 50 00 58 20 00 00 28 03     brand 0x2058, model 0x0000
```

Established: the same answer from both modules.

## 0x41, parameters

| Subcommand | Request                            | Answer                                                    |
| ---------- | ---------------------------------- | --------------------------------------------------------- |
| `0x02`     | `02 41 02` fcs `03`                | max level B, total incline B or 0, config B, segments B   |
| `0x03`     | `02 41 03 42 03`                   | cumulative counter L, or an empty answer if not supported |
| `0x04`     | 7 bytes: yy mm dd weekday hh mm ss | `02 41 04 45 03` if the device accepts the clock          |

On both modules `0x41 0x03` answers `02 41 03 00 00 00 00 42 03`, a counter of zero after hours of riding, and `0x41 0x04` answers with the [empty refusal](#empty-refusal) `02 41 41 03`. Established.

Config bits from the document: bit 0 imperial units, bit 1 pause supported, high nibble the negative incline range. Segments 1 means the app may send an 8-48 segment program, 0 means no programs.

```text
YPB
tx FFF2  02 41 02 40 03                 FCS as printed in the PDF
rx FFF1  02 41 02 24 00 00 00 67 03     max level 36, no incline, config 0, no programs
rx FFF1  02 44 0A 4E 03                 1 ms later, see Other 0x44 frames
tx FFF2  02 41 02 43 03                 FCS by the XOR rule
rx FFF1  02 41 02 24 00 00 00 67 03
rx FFF1  02 44 0A 4E 03
```

Established: YPB answers both FCS variants with the answer above. FS answers only the XOR variant, with the same bytes, and stays silent for 10 s after the printed one.

## 0x42, status

Request `02 42 42 03`. Answer `02 42` + state B + data + fcs + `03`.

| State   | Code | Data in the document                                                     |
| ------- | ---- | ------------------------------------------------------------------------ |
| Idle    | 0    | none                                                                     |
| Start   | 1    | countdown seconds B                                                      |
| Running | 2    | speed W, level B, cadence W, heart rate B, power W, incline B, segment B |
| Paused  | 3    | same fields as running                                                   |
| Sleep   | 20   | none                                                                     |
| Fault   | 21   | fault code B                                                             |

Units: speed 0.01 km/h, power 0.1 W, cadence in rpm on a bike, heart rate in bpm, segment index only in program mode.

```text
rx FFF1  02 42 02 55 04 01 23 00 00 16 02 00 00 27 03
         state 2, speed 11.09 km/h, level 1, cadence 35, hr 0, power 53.4 W, incline 0, segment 0
```

Observed on both modules:

- Running, state 2, with the layout above. Established.
- Paused, state 3, with the same fields as running: level kept, speed, cadence and power zero, heart rate still live. Established.

  ```text
  rx FFF1  02 42 03 00 00 0C 00 00 76 00 00 00 00 3B 03    level 12, hr 118
  ```

- Idle, state 0, arrives as a long frame with all running fields, not as the bare frame of the document. Established.

  ```text
  rx FFF1  02 42 00 00 00 01 00 00 00 00 00 00 00 43 03
  ```

- State 4 is not in the document. It appeared in a heart-rate test with the console on and the pedals still; the heart-rate byte kept following the sensor. Rides never showed it, also while the band stayed connected through pause, idle and sleep. Established on FS: after a ride the pedals stopped, and for at least 25 minutes every poll got state 4 with level 1 and all other fields zero. A YPB poll after that got state 0, and FS answered state 0 from then on. Presumed: state 4 is a post-ride state; what ends it is not known.

  ```text
  tx FFF2  02 42 42 03
  rx FFF1  02 42 04 00 00 01 00 00 00 00 00 00 00 47 03    state 4, level 1
  ```

- Sleep, state 20, and fault, state 21, have not been seen.

The state follows the pedals, not the commands. Established, on both modules, with or without a client connected:

| Seconds after the last crank stroke, cable unplugged | What the console does                                               |
| ---------------------------------------------------- | ------------------------------------------------------------------- |
| 5                                                    | state 3, totals kept                                                |
| 65                                                   | state 0, level 1, totals at zero                                    |
| 180                                                  | frames stop, both modules stop advertising. No state 20 comes first |

A connected client does not keep the console awake. Pedalling again before 65 s returns state 2 with the totals kept. FitShow pause `0x44 0x03` and FTMS pause `08 02` are acknowledged but leave state 2 while the pedals turn, see [0x44, control](#0x44-control).

Power is not mains: the console runs from the flywheel generator, and a battery is presumed because the console keeps its state between strokes and takes current from a USB-C cable. With the cable plugged into the console it did not sleep in 20 minutes. Plugging the cable into a sleeping console woke it without pedalling, with state 0, level 1 and totals at zero.

The level byte equals the knob number, 1-36. Established. The heart-rate byte is described in [heart-rate.md](heart-rate.md).

### Speed and power are computed

Presumed: the controller derives both from crank revolutions and the level.

- Speed in km/h = cadence * 0.317 on every level. Speed does not depend on the level.
- Power in W: `cadence * (1.42 + 0.0975 * level)`. This is a fit to the controller's own numbers, not firmware text and not crank power. It matched 13928 frames taken at least 20 s after a level change within 0.011 W/rpm: all 36 levels, 24-62 rpm, both modules.

```text
rx FFF1  02 42 02 30 06 14 32 00 00 97 06 00 00 C1 03
         speed 15.84 km/h, level 20, cadence 50, power 168.7 W
         fit: 50 * (1.42 + 0.0975 * 20) = 168.5 W
```

The fit over the cadence of a ride, in watts rounded from the formula:

| rpm | level 1 | level 5 | level 10 | level 15 | level 20 | level 25 | level 30 | level 36 | one level |
| --- | ------- | ------- | -------- | -------- | -------- | -------- | -------- | -------- | --------- |
| 60  | 91      | 114     | 144      | 173      | 202      | 231      | 261      | 296      | 5.9       |
| 65  | 99      | 124     | 156      | 187      | 219      | 251      | 282      | 320      | 6.3       |
| 70  | 106     | 134     | 168      | 202      | 236      | 270      | 304      | 345      | 6.8       |
| 75  | 114     | 143     | 180      | 216      | 253      | 289      | 326      | 370      | 7.3       |
| 80  | 121     | 153     | 192      | 231      | 270      | 309      | 348      | 394      | 7.8       |
| 85  | 129     | 162     | 204      | 245      | 286      | 328      | 369      | 419      | 8.3       |
| 90  | 137     | 172     | 216      | 259      | 303      | 347      | 391      | 444      | 8.8       |
| 95  | 144     | 181     | 228      | 274      | 320      | 366      | 413      | 468      | 9.3       |
| 100 | 152     | 191     | 240      | 288      | 337      | 386      | 435      | 493      | 9.8       |

Level 1 and level 36 are the lowest and the highest power at that cadence. At 80 rpm the bike gives 121-394 W, and one level is 7.8 W.
The level byte changes at once. Cadence, speed and power change together in one frame, about every three crank revolutions: about 5 s at 35 rpm, 4 s at 45 rpm, 3 s at 60 rpm, on both modules. Each such frame computes power from the level byte of that moment. Power therefore follows a level change at the next refresh, at most 5 s later, whatever the size of the step: 36 -> 9 took 2.3 s, 1 -> 2 took 1.2 s. Established over 132 level changes on YPB and 120 on FS. The refresh every three revolutions is presumed from the medians. The carriage travel is not visible in the frames. An example is under [0x44 0x05](#0x44-0x05-set-level).

```text
YPB, knob 36 -> 9 at 37 rpm
  0.0 s  level  9, cadence 37, power 182.3 W    = 37 * (1.42 + 0.0975 * 36)
  2.3 s  level  9, cadence 34, power  78.3 W    = 34 * (1.42 + 0.0975 * 9)
```

## 0x43, workout data

| Subcommand | Meaning                       | Answer                                                                             |
| ---------- | ----------------------------- | ---------------------------------------------------------------------------------- |
| `0x01`     | totals since workout start    | time W (s), distance W, heat W, count W                                            |
| `0x02`     | who rides and in which mode   | user id L, workout id L, mode B, segments B, target W                              |
| `0x03`     | program loaded on the console | request carries index B and length B; each answer byte is the level of one segment |

`0x43 0x02` and `0x43 0x03` get the [empty refusal](#empty-refusal) `02 43 43 03` on both modules, also right after a mode or a program was sent. Established.

Distance under 32000 is in metres. From 32000 the high bit is set and the rest is tens of metres: 50000 m is sent as 37768 (`0x9388`). Values this large were not seen.

```text
rx FFF1  02 43 01 73 03 CB 0E F8 03 CD 02 C3 03
         time 883 s, distance 3787 m, heat 1016, count 717
```

- Heat is 0.1 kcal. Established: the console showed 67 kcal when the field first reached 670, and FTMS Total Energy, in kcal by the specification, follows heat / 10 through a whole ride. The vendor document does not give the unit.
- Count is the crank revolution count the controller computes. Established for its arithmetic: distance / count is 5.28 m in every frame, and speed = 0.317 km/h per rpm is the same 5.28 m per revolution.
- Time stops while the console is paused. A pause keeps all totals until state 0 at 65 s clears them.
- Both modules carry the same totals. Heat of the two modules differs by at most 0.3 kcal: the frames are taken at different moments.

How heat accumulates, presumed. A level ladder at about 45-50 rpm gave, in kcal per km: 17.9 at level 2, 26.0 at level 10, 36.5 at level 20, 47.1 at level 30 and 52 at level 36. Level 1 gave 16.4-16.7 at 60 and 90 rpm. The values follow the power coefficient 1.42 + 0.0975 * level, so heat follows the shown work, not time or cadence. Shown work per kcal is 1041-1069 J on the long segments at levels 10, 12 and 30, and 961-1125 J on the short ones; 4184 / 4 = 1046 J lies inside. The controller behaves as if it counts four times the shown mechanical work, the usual assumption of 25 % efficiency.

## 0x44, control

The document's order is: ready, user and mode, start. During a workout `0x05` or `0x06` change the level. A device without incline ignores the incline byte.

| Sub    | Request                                                    | Meaning in the document                                                   |
| ------ | ---------------------------------------------------------- | ------------------------------------------------------------------------- |
| `0x01` | `02 44 01 45 03`                                           | ready: clears totals and restores permissions                             |
| `0x02` | `02 44 02 46 03`                                           | start or resume                                                           |
| `0x03` | `02 44 03 47 03`                                           | pause                                                                     |
| `0x04` | `02 44 04 40 03`                                           | stop                                                                      |
| `0x05` | `02 44 05` level B, incline B, fcs, `03`                   | absolute level and incline                                                |
| `0x06` | `02 44 06` level step B, incline step B, fcs, `03`         | signed step -100..+100. The answer should return actual level and incline |
| `0x0A` | `02 44 0A` id L, kg B, cm B, age B, sex B, fcs, `03`       | user. Empty ack `02 44 0A 4E 03`                                          |
| `0x0B` | `02 44 0B` workout id L, mode B, segments B, target W, ... | mode before start                                                         |
| `0x0C` | `02 44 0C` mask B, fcs, `03`                               | lock functions during the ride: bit 0 level, bit 1 incline                |
| `0x0D` | `02 44 0D` index B, length B, segment bytes, fcs, `03`     | load a program before start                                               |

Mode byte of `0x0B`: low nibble is the countdown type (0 free, 1 time, 2 distance, 3 calories, 4 count), high nibble the control loop (`0x10` level, `0x20` heart rate, `0x30` power). The document allows a control loop only together with a countdown.

What the console does, with the pedals turning. Answers and levels are the same on both modules unless the row says otherwise. `0x0A` was not sent.

| Sub    | Answer                                  | Consequence in `0x42` and `0x43 0x01`                                                          | Status      |
| ------ | --------------------------------------- | ---------------------------------------------------------------------------------------------- | ----------- |
| `0x01` | `02 44 01 00 45 03`, one data byte `00` | totals restart from zero, level and state 2 stay                                               | Established |
| `0x02` | `02 44 02 46 03`                        | none while running                                                                             | Established |
| `0x03` | `02 44 03 47 03`                        | none: state stays 2. With the pedals still the console is already in state 3 by itself         | Established |
| `0x04` | `02 44 04 40 03`                        | level 1, totals restart from zero. YPB shows one state 0 frame, then state 2: the ride goes on | Established |
| `0x05` | `02 44 05 41 03`                        | the level, see below. An incline byte 1 at level 1 is ignored: level 1, incline 0 on FS        | Established |
| `0x06` | FS `02 44 44 03`, YPB `02 44 06 42 03`  | level unchanged for steps +1, -1, +5, -5 and an incline step +1, also inside a program         | Established |
| `0x0B` | YPB `02 44 44 03`                       | after `0x02` the level stayed: 90 s with heart-rate loop `0x21`, 40 s with level loop `0x11`   | Established |
| `0x0C` | FS `02 44 44 03`                        | with mask 1, level lock, a `0x05` and the knob still changed the level                         | Established |
| `0x0D` | YPB `02 44 44 03`                       | after loading 10-16-10-16 and `0x02` the level stayed 12 for 40 s                              | Established |

Over this protocol the bike has no programs, no heart-rate loop and no lock, as `0x41 0x02` declares with segments 0. Of the FitShow commands only `0x05` changes the level. `0x0B`, `0x0C` and `0x0D` were sent through one module each.

### 0x44 0x05, set level

The level is the knob number, starting at 1. The answer is the empty ack `02 44 05 41 03`; the next `0x42` carries the new level.

| Module | Status                           |
| ------ | -------------------------------- |
| YPB    | Established for every level 1-36 |
| FS     | Established for every level 1-36 |

```text
YPB
tx FFF2  02 44 05 07 00 46 03                            level 7, incline 0
rx FFF1  02 44 05 41 03
rx FFF1  02 43 01 0E 00 2A 00 07 00 08 00 69 03
rx FFF1  02 42 02 D4 04 07 27 00 00 37 03 00 00 84 03    level 7, cadence 39, 82.3 W

FS
rx FFF1  02 42 02 75 04 23 24 00 00 CC 06 00 00 FC 03    level 35, cadence 36, 174.0 W
tx FFF2  02 44 05 24 00 65 03                            level 36
rx FFF1  02 44 05 41 03
rx FFF1  02 42 02 75 04 24 24 00 00 CC 06 00 00 FB 03    level 36, power still 174.0 W
```

A request for the level already set gets the ack too. Established on YPB: 17 of 17.

### Other 0x44 frames

These `0x44` frames on `FFF1` answer no FitShow request. Most follow FTMS commands that a module passes on to the console:

| Frame            | When                                                                                      | Meaning                                                                              |
| ---------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `02 44 05 41 03` | after FTMS `03`, `04` and `11`                                                            | The ack of a level command that the module sends to the console itself               |
| `02 44 44 03`    | after FTMS `05` on both modules, and next to the level ack after FTMS `04` and `11` on FS | The [empty refusal](#empty-refusal) of a second frame the module sends               |
| `02 44 03 47 03` | after FTMS `08 02`                                                                        | The ack of the FitShow pause the module sends                                        |
| `02 44 02 46 03` | FS, after FTMS `07`                                                                       | The ack of the FitShow start FS sends. YPB sends nothing for `07`                    |
| `02 44 0A 4E 03` | YPB, 1 ms after each `0x41 0x02` answer. `0x44 0x0A` was never sent                       | Bytes of the empty ack of the user command. Presumed tied to `0x41 0x02`: two of two |
| `02 44 44 03`    | FS, four times about 0.5 s apart after each connection, before any write to `FFF2`        | Presumed: the empty refusal of frames FS sends the console on connection. Not on YPB |

The connection row is established on FS over 15 connections in idle, state 4 and running, with the console on. The frames come 0.50-0.54 s apart, the first 0.44-0.93 s after the connection. A client sees all four only if notifications on `FFF1` are on within about 0.4 s of the connection. The usual discovery takes 1.5 s and shows the last two. A client that subscribes 3 s or 10 s after the connection sees none, and subscribing again later brings no new ones. A client should drop the frame, not count it as a refusal of its own command.

```text
FS, notifications on FFF1 enabled 0.38 s after the connection
rx FFF1  02 44 44 03    0.44 s
rx FFF1  02 44 44 03    0.95 s
rx FFF1  02 44 44 03    1.49 s
rx FFF1  02 44 44 03    1.94 s
```

Established for the other rows but the `0x44 0x0A` one, over 210 FTMS commands; the full mapping is in [ftms.md](ftms.md#control-point-2ad9). On YPB the frame arrives about 30 ms after the FTMS write. On FS the ack comes about 130 ms after the write and the refusal about 130 ms after the ack.

## Advertising

Intervals, SMP and the connection: [standby.md](standby.md). Both modules are connectable and scannable. Flags `0x06`.

FS puts the name in `SCAN_RSP`. YPB puts the name in `ADV_IND` and the manufacturer data in `SCAN_RSP`.

```text
FS ADV
02 01 06                                   flags: LE General Discoverable, BR/EDR not supported
0D FF 00 00 58 20 a1 a2 a3 04 00 00 00 14  manufacturer data, company 0x0000
05 03 F0 FF 26 18                          incomplete 16-bit services FFF0, 1826
06 16 26 18 01 20 00                       service data 1826: available, type bit 5 Indoor Bike

FS SCAN_RSP
0A 09 46 53 2D .. .. .. .. .. ..           complete local name "FS-" and six hex digits

YPB ADV
02 01 06                                   flags: LE General Discoverable, BR/EDR not supported
06 16 26 18 01 20 00                       service data 1826: available, type bit 5 Indoor Bike
03 03 26 18                                complete 16-bit service 1826
0A 09 59 50 42 4D 43 .. .. .. ..           complete local name "YPBMC" and four hex digits

YPB SCAN_RSP
08 FF 7D 02 01 05 00 FF FF                 manufacturer data, company 0x027D, 01 05 00 FF FF
```

The FS manufacturer data starts with `58 20`, the brand bytes of the `0x50` answer. `a1 a2 a3` are the first three bytes of the module address. `0x027D` is HUAWEI Technologies in the Bluetooth [Assigned Numbers](https://www.bluetooth.com/specifications/assigned-numbers/).

Established: both payloads stay the same in every capture, at rest and while riding, with and without the USB-C cable, before and after sleep. They carry no state of the ride.

## Treadmill commands

The FitShow treadmill protocol (v1.1, 2017-08-20) uses the same frame and the same `FFF0` service with other commands: `0x50` subcommands 2-4, `0x51` status, `0x52` data, `0x53` belt control.

Running is state 2 on the bike console and state 3 on the treadmill. A state byte means nothing without the command code. Treadmill commands have never been sent to this controller, see [Do not send](../README.md#do-not-send).
