# Heart rate

The bike reads a Bluetooth heart-rate sensor itself and puts the value into the frames of both modules. The link to the sensor is opened by YPB: it acts as a BLE central next to its peripheral role. The bundled sensor is an arm band.

Statuses: [README](../README.md#statuses).

## The bundled arm band

Read while the bike did not hold the band. It looks like the [Fitcare HW401](https://www.fitcare.com/product/hw401-armband-heart-rate-monitor); the name adds a suffix `L` that the product page does not show.

| Field                  | Value                                                                                                |
| ---------------------- | ---------------------------------------------------------------------------------------------------- |
| Name, also `2A00`      | `HW401L-` and seven digits                                                                           |
| Advertisement          | service `180D`; manufacturer data `FF 05: 01 <battery> 06 <bpm>`                                     |
| Appearance `2A01`      | `0x0481`, Cycling Computer                                                                           |
| Sensor location `2A38` | `04`, Hand                                                                                           |
| `2A37`                 | notify only, flags `00`, value 0 off the arm. No contact bit                                         |
| Battery `2A19`         | present                                                                                              |
| Device Information     | firmware `V1.0.0`, hardware `V1.0.0`, software `V1.2.4`, model `0x0102030405`, manufacturer `0xFFFF` |
| Vendor service `FD00`  | `FD09` notify, silent at rest; `FD0A` write, never written                                           |

No Heart Rate Control Point `2A39`, no PnP ID. Company `0xFF05` is not in the Bluetooth Assigned Numbers. The second advertisement byte equals Battery Level `2A19`: `64` at 100 %, `38` at 56 %. The last byte follows `2A37`: on the arm it ran 91-94 in the advertisements and 91 in the first notification after connecting. A client can therefore read pulse and battery without a connection.

While the bike holds the band, the band does not advertise. Presumed, one scan.

## The byte in bike frames

FitShow `0x42`: one byte after cadence, bpm, on both modules. FTMS `2AD2`: one byte when flag `0x0200` is set, see [ftms.md](ftms.md#indoor-bike-data-2ad2).

Established with the band, nothing written to either module: the byte is 0 until the band connects, then follows the band on both modules and in FTMS. The two modules carry the same value, at most 1-2 bpm apart: one controller, different sampling moments.

```text
rx FFF1  02 42 02 F3 04 01 28 00 5D 62 02 00 00 A3 03
         running, 12.67 km/h, level 1, cadence 40, hr 93, 61.0 W
```

Established: the knob display shows the byte. Two readings of the display, 91 and 97, matched the byte of the same second on both modules. With the band on the arm before the console woke, the first frame after connecting already carried the pulse: 92 on YPB, 93 on FS. After the pedals stopped the byte kept following the band through pause and idle, from 118 to 84 bpm, until the console slept.

The byte only reports. FTMS Set Target Heart Rate and the FitShow heart-rate loop do not move the level, see [ftms.md](ftms.md#control-point-2ad9) and [fitshow.md](fitshow.md#0x44-control).

## Which sensor is accepted

A second adapter played a BLE peripheral with one sensor profile at a time while another adapter read `0x42` from YPB. Each profile notified a constant "beacon" value in `2A37`. A profile counts as accepted when its beacon appears in the heart-rate byte in at least three frames while `2A37` notifications flow. The console was on, the pedals still, state 0 or 4. In a ride the console display showed the beacon too.

### What the bike does

Every connection to a probe came from the YPB address, with the probe in the peripheral role. Interval 100 ms, latency 0, supervision timeout 4 s.

Probe layout: service `180D` at `0x0016`, `2A37` declaration `0x0017`, value `0x0018`, CCCD `0x0019`. YPB enables notifications with a Write Command and receives notifications:

```mermaid
sequenceDiagram
    participant YPB
    participant sensor

    YPB->>sensor: ATT Write Command (0x52)<br/>handle 0x0019 · 01 00
    sensor->>YPB: ATT Handle Value Notification (0x1B)<br/>handle 0x0018 · 00 79
    Note over sensor,YPB: flags 00, hr 121 becomes the 0x42 heart-rate byte
```

- YPB remembers the descriptor handle it wrote last and writes it first, before any discovery, also for a sensor on a new address. When that brings no notifications, it runs discovery.
- With handles assigned by BlueZ it wrote `01 00` once to `0x0019`, found nothing there, walked the attribute table, subscribed to the real descriptor and copied the beacon.
- It does not look up the descriptor: for a `2A37` without CCCD it wrote to the value handle + 1.
- It never read `2A37` and never started pairing.

### Accepted

Every profile with a notifying `2A37` under `180D` and an open CCCD was accepted. Tested on that base:

| Profile                       | Difference from the band                                                                                                                              |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| clone                         | none: name, appearance `0x0481`, `FF05`, `FD00`, battery, location                                                                                    |
| band minus one field          | without one of `FD00`, Device Information, battery, location, `FF05`, name, appearance                                                                |
| band with strap traits        | a Polar name, strap appearance, or no `180D` in the advertisement                                                                                     |
| chest strap                   | modelled on a [Polar H10](https://www.polar.com/en/sensors/h10-heart-rate-sensor): Polar name, strap appearance, chest location, no `FF05`, no `FD00` |
| strap minus fields            | without name, appearance, location or `180D` in the advertisement, one at a time; without the first three together                                    |
| strap, replayed packet        | flags `0x10`, RR interval `0x031E`, company `0x006B`                                                                                                  |
| strap with locked services    | Polar PFTP and PMD need authenticated encryption, `2A37` open. YPB never touched them                                                                 |
| strap with handles from BlueZ | layout not pinned                                                                                                                                     |

### Not accepted

| Profile                      | What happened                                                                                                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `2A37` read only             | 15 writes `01 00` to the value handle + 1, no reads, no notifications. Heart rate 0                                                                                                    |
| `2A37` needs encryption      | 15 Write Commands `01 00` on the CCCD, no pairing request, no notifications. Heart rate 0. One 16 s window                                                                             |
| no `180D`, battery only      | No discovery: YPB wrote the remembered handle, which here was the Battery Level CCCD, and received battery notifications `64`. The heart-rate byte showed 200 and 80, never the beacon |
| no `180D`, nothing to notify | writes to `0x0019`, heart rate 0                                                                                                                                                       |

A Write Command gets no ATT response. YPB therefore never sees Insufficient Encryption and has no error that could start pairing.

### Result

Established: YPB copies the value of `2A37` notifications. A notifying `2A37` with an open CCCD under `180D` is enough. Name, appearance, `FF05`, `FD00`, battery, Device Information, sensor location and `180D` in the advertisement do not matter.

## Polar H10

The bike never pairs: it subscribes with a Write Command and never starts pairing, see [What the bike does](#what-the-bike-does). What a [Polar H10](https://www.polar.com/en/sensors/h10-heart-rate-sensor) offers depends on its firmware. From the Polar release notes:

| Firmware                                                                      | Released   | Bluetooth security in the release notes                 |
| ----------------------------------------------------------------------------- | ---------- | ------------------------------------------------------- |
| [4.0.4](https://support.polar.com/en/updates/polar-h10-firmware-update-404)   | 04.12.2025 | adds secure pairing for BLE connections                 |
| [4.1.10](https://support.polar.com/en/updates/polar-h10-firmware-update-4110) | 04.12.2025 | nothing                                                 |
| [4.2.0](https://support.polar.com/en/updates/polar-h10-42-firmware-update)    | 04.03.2026 | nothing                                                 |
| [4.3.2](https://support.polar.com/en/updates/polar-h10-43-firmware-update)    | 18.11.2026 | Secure mode switch in the Polar Flow app, on by default |

With Secure mode on, pairing is required to access protected sensor data. Polar advises turning it off when fitness equipment does not connect, see the [sensor settings](https://support.polar.com/e_manuals/h10-heart-rate-sensor/polar-h10-user-manual-english/sensor-settings.htm).

Established on this bike: a live H10 on firmware 4.2.0 did not reach the heart-rate byte, twice, with the bundled band off and both H10 Bluetooth slots free. A BlueZ client connected to the same H10 without pairing and received `2A37` notifications.

Right after the connection the H10 on 4.2.0 sends a Security Request. When the central refuses, it keeps the link and notifies `2A37` whichever way the CCCD is written:

```mermaid
sequenceDiagram
    participant H10 as H10
    participant C as central

    H10->>C: SMP Security Request (0x0B)<br/>Bonding, No MITM, SC
    C->>H10: SMP Pairing Failed (0x05)<br/>Pairing not supported
    C->>H10: ATT Write Command (0x52)<br/>handle 0x0011 · 01 00
    H10->>C: ATT Handle Value Notification (0x1B)<br/>handle 0x0010 · 14 in 15 s
```

About 6 s after the connection the H10 extends the data length to 236 bytes. About 30 s after it, it asks for new connection parameters with an L2CAP Connection Parameter Update Request: interval 311.25-500 ms, latency 1, supervision timeout 6 s. Its Peripheral Preferred Connection Parameters `2A04` give 40-62.5 ms instead. The bike connects with 100 ms, latency 0, 4 s, see [What the bike does](#what-the-bike-does).

Copies of its advertisement and attribute table were accepted, also with the Polar PFTP and PMD services locked behind authentication. A copy whose `2A37` needs encryption was not. No copy sent a Security Request or a parameter update request.

Presumed: an H10 on 4.3.2 with Secure mode turned off connects, because it then offers an open `2A37` like the accepted copies. With Secure mode on, the default, it does not, because the bike does not pair.
