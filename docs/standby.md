# Standby and the connection

While the console is awake and the pedals are still, both modules stay on air. Connection behaviour differs. Statuses: [README](../README.md#statuses). Advertising bytes: [fitshow.md](fitshow.md#advertising).

## Advertising at rest

Established: both modules send legacy `ADV_IND` and `SCAN_RSP`, connectable and scannable. Flags `0x06`: LE General Discoverable, BR/EDR not supported. Payload did not change in a 900 s window. Neither advertisement lists `1816`, `1818` or `180D`.

|                     | FS              | YPB             |
| ------------------- | --------------- | --------------- |
| Interval            | about 0.08 s    | about 0.24 s    |
| Name                | in `SCAN_RSP`   | in `ADV_IND`    |
| Manufacturer data   | in `ADV_IND`    | in `SCAN_RSP`   |
| Services in the air | `FFF0`, `1826`  | `1826`          |

The interval of YPB is the median outside pauses longer than 2 s. Outside a connection YPB also paused for 2.0-2.6 s; the payload after a pause was the same.

While a module holds a connection, that module stops advertising and returns after the disconnect: YPB in 0.15-1.44 s, FS in 0.07 s. The other module keeps advertising.

## After connect

Nothing was written to `2AD9` or `FFF2` in these connection tests.

|                                   | FS                | YPB                                                                  |
| --------------------------------- | ----------------- | -------------------------------------------------------------------- |
| SMP Security Request              | none              | Bonding, No MITM, Legacy, auth `0x01`                                |
| Pairing Failed                    | -                 | link stays, no encryption                                            |
| No SMP reply                      | -                 | link stays                                                           |
| Just Works, no bonding asked      | -                 | link encrypts. Whether YPB stores the keys was not checked           |
| L2CAP parameter request           | none              | one request: interval 8-8, latency 99, timeout multiplier 400        |
| Reject or silence of that request | not sent by FS    | link stays 180 s; interval stays the host start value, 100 ms        |
| `2A04`                            | -                 | `08 00 08 00 00 00 E8 03`: 10 ms, latency 0, 10 s                    |
| After accepted parameters         | start values kept | 10 ms, latency 99, 4000 ms                                           |
| Server ATT MTU                    | 508               | 23                                                                   |
| LE Data Length Change             | none              | none                                                                 |
| Notify without a CCCD write       | none              | `FFF1` and `2AD2`                                                    |
| FitShow stream after CCCD writes  | `FFF1` and `2AD2` | none needed                                                          |
| Bluetooth sign on the knob        | off               | on                                                                   |

Established for every cell that has a value. FS was not asked to reject or ignore a parameter request: it sent none. One BlueZ connection to FS ran at 45 ms and 420 ms; later connections started at 100 ms, latency 0, 4 s kept those start values.

The Bluetooth sign on the knob follows the YPB connection. It stayed off through four FS connections, with and without polls on `FFF2` and with every CCCD of FS written. It came on for a YPB connection, and it was on with both modules connected. FitShow stream after CCCD writes: see [fitshow.md](fitshow.md#who-sends-what).

The same connect to YPB, with pairing refused and the parameter request left unanswered:

```mermaid
sequenceDiagram
    participant C as central
    participant YPB

    C->>YPB: connect
    YPB->>C: SMP Security Request (0x0B)<br/>Bonding, No MITM, Legacy
    C->>YPB: SMP Pairing Failed (0x05)
    Note over C,YPB: link stays, no encryption
    YPB->>C: L2CAP Connection Parameter Update Request<br/>interval 8-8, latency 99, timeout 400
    Note over C,YPB: no reply. Interval stays the start value, 100 ms
```

`2A04` of YPB does not match the L2CAP request: the request asks for latency 99, the characteristic lists latency 0.

Idle frames of YPB without a CCCD write:

```text
rx FFF1  02 42 00 00 00 01 00 00 00 00 00 00 00 43 03    state 0, level 1
rx FFF1  02 43 01 00 00 00 00 00 00 00 00 42 03          time 0, distance 0, heat 0, count 0
rx 2AD2  75 00 00 00 00 00 00 00 00 00 00                flags 0x0075, all values 0
rx 2AD2  00 0B 00 00 00 00 00 00 00 00 00 00             flags 0x0B00, all values 0
```

YPB has no Cycling Power, Cycling Speed and Cadence, or Heart Rate service. Pulse in the console frames is a separate path, see [heart-rate.md](heart-rate.md).

A host that answers the Security Request and the parameter request itself sees the same SMP and L2CAP frames. Pairing keys are not in these notes.

## Effect on the console

Established on FS, watched through YPB: an FS connection and its end change neither the level, nor the state, nor the totals. The ride ran at level 12, state 2, 62-79 rpm. YPB stayed connected and sent `0x42` and `0x43 0x01` every 200 ms. FS was connected three times. Twice the host held the link 10 s and closed it, reason `0x16`. Once the link failed with `0x3E` 0.16 s after it opened. Over 15 s after each closed link every YPB frame kept level 12 and state 2, and time, distance and heat kept rising.

The FitShow module manual of 2016 says the module sends the device a stop command when it loses the app. A stop `0x44 0x04` sets level 1 and restarts the totals, see [fitshow.md](fitshow.md#0x44-control). FS showed neither after a link closed by the host. A link lost by supervision timeout was not tested.
