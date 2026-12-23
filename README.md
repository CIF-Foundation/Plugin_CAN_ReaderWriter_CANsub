# Plugin_CAN_ReaderWriter_CANsub

CIF plugin that reads and writes CAN frames on the same channel of a CSS Electronics CANsub interface. The plugin class, gRPC service, and UI are in this repository.

The read and write API comes from [CAN_RW_Core](https://github.com/CIF-Foundation/CAN_RW_Core) and [CAN_RW_CANsub](https://github.com/CIF-Foundation/CAN_RW_CANsub).

## Use

This is the one CIF plugin for the CANsub. Use it for read only, for write only, or for read
and write on the same channel. The CANsub permits one connection for each channel, so use one
plugin instance for each channel.

| CIF channel | Direction | Content |
| --- | --- | --- |
| `CAN_Frames_TX` | input | messages to send; each message has a planned send time (`T_Out`) |
| `CAN_Frames_RX` | output | received frames; with `Echo TX` on, also one frame for each sent frame |

## Configuration: what has an effect

The plugin configuration sets the channel and the timing of the plugin. It does not set the
content or the type of the frames that the plugin sends. The port configuration is the common
CIF typedef, which was made for NI-XNET; the CANsub class does not implement all of its values.

### Values that have an effect

| Value | What it sets |
| --- | --- |
| `Interface` | Device address and channel, as `host/channel` (channel 1 to 4) |
| `Baud Rate` | Nominal bit rate |
| `Mode` | Only the data bit rate: with `CAN FD` the data bit rate is `FD Baud Rate`; with `CAN 2.0` it is equal to `Baud Rate`. `Mode` does not limit the frame types (see the caution below) |
| `FD Baud Rate` | Data bit rate, when `Mode` is `CAN FD` |
| `Nominal Sample Point (%)`, `Data Sample Point (%)` | Sample point of the nominal and the data bit rate, in percent. Default 80. Build 1.0.0.9 or later (see "Bit rates and sample points") |
| `Echo TX` | On: each sent and acknowledged frame comes back on `CAN_Frames_RX` |
| `Filter` (allow list, deny list) | Which received IDs go to `CAN_Frames_RX`. The filter is in software; the device accepts all frames |
| `Guard (us)`, `Wake Offset (us)`, `Frames to read` | Timing of the send and read loop. Keep the defaults if you have no measured reason to change them |
| `Read Timeout (ms)` | How the plugin waits for received frames. 0 (default): it does not wait in a read and looks at the channel each 0.1 ms. 1: it waits in the read for up to 1 ms, which uses less CPU (build 1.0.0.11 or later). See "Read Timeout (ms): two modes" |
| `RX Poll Interval (us)` | How frequently the plugin reads the channel when no frame came. Default 100 (0.1 ms). A larger value gives fewer and larger messages on `CAN_Frames_RX` and less CPU, and received frames are read later. Build 1.0.0.12 or later. See "RX Poll Interval (us): fewer and larger output messages" |
| `Common` (priority, processor, external clock) | Loop priority, CPU, and the time base of `T_Out` |

### Values that have no effect in this version

Since build 1.0.0.9 the plugin UI does not show the first five values of this table. They are
still in the configuration (the common CIF typedef and the JSON keys did not change).

| Value | What occurs |
| --- | --- |
| `BRS Enabled` | The bit rate switch flag of each frame decides |
| `ISO Mode` | The device uses its own CAN FD format |
| `Temination On` | Nothing. Termination is a part of the bus hardware |
| `Subordinate` | Nothing. The channel is always an active node that acknowledges frames |
| `One Shot` | Nothing. The device sends a frame again until it gets an acknowledge |
| `ACK Errors` (statistic) | Stays 0. With `Echo TX` on, the echo frames show which sends got an acknowledge |

### Bit rates and sample points

| Item | Rule |
| --- | --- |
| `Baud Rate` | 1,000,000 bit/s maximum |
| `FD Baud Rate` | 5,000,000 bit/s maximum (limit of the device). Examined only when `Mode` is `CAN FD` |
| NI custom (coded) bit rate values | Not supported. They are above the limits and give error 5305 |
| Sample points | 50 % minimum. The device clock is 80 MHz, so the real value is the nearest one that the bit timing can give: 70 % at 2 Mbit/s is exact, 80 % at 5 Mbit/s becomes 81.25 % |
| Real values | Not reported by the plugin. Read them from the device: `GET /api/can/{channel}/phy` gives `seg1` and `seg2`; sample point = (1 + `seg1`) / (1 + `seg1` + `seg2`) |

A value that is not permitted gives an error at the start. The plugin does not go to Execute:

| Error | Text | Cause |
| --- | --- | --- |
| 5305 | CAN RW CANsub: a bit rate is above the limit (nominal 1000000 bit/s, data 5000000 bit/s). ... Baud Rate / FD Baud Rate received: (values) | A bit rate above the limit |
| 5001 | invalid bit rate or sample point input | A sample point below 50 %, or a bit rate that the C library of the class does not accept. The text does not show the value |

Tested with build 1.0.0.9 (2026-12-18, 500 kbit/s and 2 Mbit/s): the default gives the same bit
timing as the builds before; 75 % and 70 % give the calculated bit timing, with 3,000 of 3,000
frames good; 10 % gives error 5001; 2,000,000 bit/s nominal gives error 5305. Not tested: a
configuration JSON from an older build that has no sample point keys.

### What is set elsewhere

| Item | Set by |
| --- | --- |
| ID, 11-bit or 29-bit ID, data, data length | The publisher of `CAN_Frames_TX`, for each frame |
| Classic frame or CAN FD frame, bit rate switch | The publisher, for each frame: the `FD Flags` byte of the SocketCAN header in the pcap packet (see below) |
| Send time (`T_Out`), send rates, cyclic traffic | The publisher |
| Frames from the CIF Manager GUI or a gRPC client (`SendCanMessage`) | The user. These frames are sent at once, with no `T_Out` |
| Automatic recovery from Bus Off (on), listen only (off) | Fixed in the class |
| Termination, cables, a second node that acknowledges | Bus hardware |

The `FD Flags` byte of each pcap packet gives the frame type: 0 = classic frame, 4 = CAN FD
frame, 5 = CAN FD frame with bit rate switch. The plugin sends each frame as this byte says. A
packet with more than 8 data bytes and a byte value of 0 is rejected and counted, not sent.
With the CIF converter `Flatten XNET CAN to pcap CAN.vi`, the frame types `CAN 2.0 Data`,
`CAN FD Data` and `CAN FD+BRS Data` always give the correct byte. The generic type `CAN Data`
takes it from the interface mode of the class object that does the conversion, so set an
explicit frame type when the bus has nodes of different types.

**Caution:** `Mode` = `CAN 2.0` does not stop a CAN FD frame. If a publisher or a GUI user sends
a CAN FD frame on a bus with classic-only nodes, those nodes send error frames and the bus
traffic is disturbed. Make sure that the publisher sends only frame types that all nodes on
the bus accept. A check in the plugin is planned.

## For authors of a publisher plugin

A publisher is a plugin whose output channel is linked to `CAN_Frames_TX`, for example an
emulation plugin. This section gives the content of a message. The two sections after it give
the timing rules and the behaviour with several frames in one message.

### Content of one message

- Data: a byte array with one or more pcap packets, one after the other, with no pcap file
  header. One packet is one CAN frame.
- Time stamps of the message: `T_Out` is the planned send time in ns, in the time of the CIF
  function `Get System Time.vi`, with `ClockID` 0. External clocks are not tested.

| Bytes of a packet | Content |
| --- | --- |
| 0 to 7 | Time of the packet. Not used for sending; the send time is `T_Out` |
| 8 to 11 | Captured length = 8 + number of data bytes (8 to 72) |
| 12 to 15 | Original length (same value) |
| 16 to 19 | CAN ID word: the ID in bits 0 to 28; bit 31 = 1 for a 29-bit ID |
| 20 | Number of data bytes |
| 21 | `FD Flags`: 0 = classic frame, 4 = CAN FD frame, 5 = CAN FD frame with bit rate switch |
| 22 to 23 | 0 |
| 24 and up | Data bytes |

Bytes 16 to 23 are the SocketCAN header. Do not build the packets by hand: use the CIF VIs
(`Flatten XNET CAN to pcap CAN.vi`, or the class `pcap_Parse_Build_CIF`). They give the byte
order that the plugin expects.

### Frame type

The publisher sets the frame type of each frame. The plugin sends each frame as `FD Flags`
says; the plugin setting `Mode` does not change or examine it.

- With `Flatten XNET CAN to pcap CAN.vi`, use the explicit frame types `CAN 2.0 Data`,
  `CAN FD Data` and `CAN FD+BRS Data`. The result of the generic type `CAN Data` depends on the
  interface mode of the converter object (with a default converter object it is a classic
  frame).
- Send only frame types that all nodes on the bus accept. A CAN FD frame on a bus with
  classic-only nodes gives error frames.
- Valid data lengths: 0 to 8 for a classic frame; 0 to 8, 12, 16, 20, 24, 32, 48 and 64 for a
  CAN FD frame. Other lengths are not tested: do not send them.

### What the plugin rejects

A rejected frame is counted and not sent; the other frames of the message are sent.

| Packet | Result |
| --- | --- |
| More than 8 data bytes with `FD Flags` = 0 | Rejected |
| More than 64 data bytes | Rejected |
| An 11-bit ID above x7FF | Rejected |
| Remote frame or error frame (bit 30 or bit 29 of the ID word) | Rejected |
| Captured length below 8 or above 72 | Error for the full message. Make sure that this cannot occur |

This table is read from the encoder code; these cases are not tested on a bench.

### Not done by the plugin

- No cyclic sending. The publisher writes one message for each send.
- No checksum and no counter (end-to-end protection). The publisher calculates them before
  it writes the frame.

### J1939: a task of the publisher

The plugin and the device handle J1939 traffic as raw classic CAN frames with a 29-bit ID.
They have no J1939 function. A publisher that sends J1939 messages must do this:

| Item | Task of the publisher |
| --- | --- |
| ID | Build the 29-bit ID from priority, PGN (with the destination address for PDU1 format) and source address. Give it as one number with the 29-bit flag (bit 31 of the ID word) |
| Frame type | Use `CAN 2.0 Data` (classic frame), also when the plugin `Mode` is `CAN FD`. A CAN FD frame on a J1939 bus gives error frames |
| Data | 8 data bytes, with the signals placed as the database says |
| Messages above 8 data bytes | Make the transport protocol frames (TP.CM, then TP.DT) and keep their timing rules. Each frame with its own send time is its own message with its own `T_Out`. For RTS/CTS the publisher must also read the answers of the other node from `CAN_Frames_RX` |
| Address claim, requests | Make and answer these frames, if the bench must act as a J1939 node |
| Counters and checksums | Calculate them for each send |

What the plugin gives: each frame on the bus at its `T_Out` (or when the bus is free after
that), and, with `Echo TX` on, each sent and acknowledged frame back on `CAN_Frames_RX` with
the device time. All received frames come on `CAN_Frames_RX` with their 29-bit ID; the split
of the ID and the assembly of transport protocol messages are tasks of the consumer.

Notes:

- The plugin does not examine J1939 content. A frame with a wrong ID or wrong data is sent as
  it is. Use the echo to compare what was sent with what was planned.
- The receive filter is a list of IDs. It has no mask, so a filter for one PGN from all source
  addresses is a task of the consumer.
- The default sample point is 80 % for all bit rates. Check what your bus needs, most of all
  at 250 kbit/s, and set `Nominal Sample Point (%)` (build 1.0.0.9 or later).
- Tested: classic frames with a 29-bit ID at 500 kbit/s. Not tested: 250 kbit/s, transport
  protocol sequences, a real J1939 node on the bus.

### Test state (2026-12-14, build 1.0.0.7, 500 kbit/s and 2 Mbit/s)

| Case | State |
| --- | --- |
| One frame in each message: classic frames with 0 to 8 data bytes; CAN FD frames with 0 to 8, 12, 16, 20, 24, 32, 48 and 64 data bytes, with and without bit rate switch; 100 sends in each second | Tested. Length, data and frame type were examined on the bus and in the echo |
| Classic frames at 1,000 sends in each second | Tested |
| Received CAN FD frames: up to 4,000 frames in each second (8 data bytes) and 2,000 (64 data bytes) | Tested, no frame lost |
| CAN FD sends at 1,000 sends in each second, data lengths 8 to 64 | Tested, no frame lost, each echo correct |
| Frames with an 11-bit ID and with a 29-bit ID | Tested |
| A message with a `T_Out` in the past | Tested: sent at once; 0.15 ms (median) from the write to the frame on the bus |
| Several CAN FD frames in one message | Not tested yet |

## CAN status and status errors

Since build 1.0.0.8 the plugin reads the channel status from the device (REST call
`GET /api/can/{channel}`) in its gRPC server loop, not in the data loop. A slow status call
thus delays only the gRPC answers, not the frames.

| Item | Behaviour |
| --- | --- |
| Rate | One call in each second while the plugin is in Execute. After a failed call, the next one comes after 5 s |
| Before the start and after the stop | No call. The plugin does not connect to the device while it is in Listening |
| Result | `Comm State` and the two error counters of the CAN status (`GetCANStatus`, plugin UI). The values are up to about 1.5 s old |
| Time limit of one call | 500 ms. A gRPC request to the plugin can wait that long when the device does not answer |
| Monitor Doubles 1 to 4 | Longest status call (us), time of day of the last call above 2 ms (s), number of calls above 2 ms, duration of the last one (us). The first call of a run takes about 80 ms, because it opens the HTTPS connection |

The plugin leaves Execute with one of these errors:

| Error | Text | Cause | What to do |
| --- | --- | --- | --- |
| 5303 | No good status from the device. Last call error: (code) | 12 status calls in sequence failed (about 60 s), or no result came for 60 s. Code 56 is a time-out | Look at the network and the REST interface of the device (`curl -k https://<address>/api/can/1`). Then start the plugin again |
| 5304 | The device reports the channel as stopped (the connection was closed) | The device closed the channel: a different client took it, the channel was closed by a REST call, or the device started again | Make sure that no other client uses the channel. Then start the plugin again |

Notes:

- These errors are in the error list of the CIF Manager ("Monitoring and Errors" > "Query All
  Errors") and in `cif_error.log`. The plugin status table does not show them.
- Error 5303 stops the plugin also when the frames still flow. This is the policy of the class
  `CAN RW CANsub`, copied into the plugin.
- The status call needs the root certificate of the device. Its path is a constant in the
  plugin (`Class/gRPC/Status Call.vi`): `/usr/lib/cif/cansub_root_cert.crt` on Linux,
  `C:\Program Files\CIF_Foundation\Libraries\cansub_root_cert.crt` on Windows. The class has
  the same two paths. If the class package changes them, change them here also.

Tested with build 1.0.0.8 (2026-12-17): no packet to the device before the start and in
Listening; one call in each second during a run; stop and start of the same instance three
times with no error; error 5303 54 s after the status connection was blocked, with the frames
still sent until then.

## Rules for the publisher of `CAN_Frames_TX`

The plugin has no send rates of its own. It sends each message at the `T_Out` of the message.
A stream with different rates (for example 20 Hz and 10 Hz) is made by the publisher.

| Rule | Reason |
| --- | --- |
| Write the messages in the sequence of their `T_Out` | The plugin holds one message at a time. A message behind a later one is sent late |
| One `T_Out` is for the whole message | Frames that must go out at different times need different messages |
| A send period of 1 ms works, with reads (build 1.0.0.5 or later, `Read Timeout (ms)` = 0) | The plugin reads between sends and does not wait in a read. Tested: 60,000 sends at 1 ms, all 60,000 echoes read. Before build 1.0.0.5: 2 ms or more |
| Write each message 0.5 ms or more before its `T_Out` (build 1.0.0.5 or later, `Read Timeout (ms)` = 0). With `Read Timeout (ms)` = 1: 2 ms or more | Tested down to 0.3 ms: 99 % of the frames are sent on time. A frame can be up to about 0.6 ms late: about one frame in each second (a limit of the device, see "Limits"), or when the bus is busy. Since build 1.0.0.8 the status call of the plugin does not delay frames (see "CAN status and status errors"). Before build 1.0.0.5: 2 ms or more |
| `T_Out` is the earliest send time, not an exact one | If the bus is in use, the frame waits for the end of the frame that is on the bus. Measured: up to 0.4 ms behind a CAN FD frame with 64 data bytes and bit rate switch, up to 1.3 ms behind one with no bit rate switch |
| Send rate x lead time must be below 64 messages | The input FIFO has 64 slots with the default sizes |
| At most 3 classic frames or 1 CAN FD frame with 64 data bytes in one message | The default message size is 120 bytes. A publisher that sets a larger size gets a larger FIFO |

A message with a `T_Out` in the past is sent at once. It is not lost. Measured: the frame is on
the bus 0.15 ms (median) after the write, 0.54 ms at most, on a free bus.

## `Read Timeout (ms)`: two modes

The value sets how the plugin waits for received frames between two sends.

| | `Read Timeout (ms)` = 0 (default) | `Read Timeout (ms)` = 1 |
| --- | --- | --- |
| How it waits | A read returns at once. With no frame, the plugin sleeps 0.1 ms and reads again | A read waits for a frame for up to 1 ms |
| CPU, one instance with no traffic | 12.5 % of one core | 3.5 % of one core |
| When a received frame is read | Up to 0.1 ms after it came | When it comes (about 0.04 to 0.05 ms earlier in the median) |
| Write each message before its `T_Out` by | 0.5 ms or more | 2 ms or more |
| Send period of 1 ms | Tested | Not tested |
| Use it for | Short lead times, fast send periods | Instances that only read, and senders that write their messages 2 ms or more before `T_Out`. Several instances on one computer |

Why the lead time is longer with the value 1: the plugin looks for a new message between two
reads. While a read waits, a new message is not seen for up to 1 ms.

Since build 1.0.0.11 a read does not run past a send: when a message waits for its `T_Out`, the
read time is limited to the time that is left before the guard window (`Guard (us)`) of that
message. Before build 1.0.0.11 the value 1 made sends late (measured: 0.33 ms in the median, up
to 1.2 ms), so use the value 1 only with build 1.0.0.11 or later, or for an instance that does
not send.

Measured with build 1.0.0.11 (2026-12-22, one run of 6,000 frames at 10 ms for each line, bus
at 500 kbit/s, a second node that sends each 7 ms):

| `Read Timeout (ms)` | Lead time | Send time error median / 99 % / max (us) | Full loop median / 99 % (us) |
| --- | --- | --- | --- |
| 0 | 100 ms | -9 / 243 / 376 | 724 / 849 |
| 0 | 2 ms | -9 / 216 / 396 | 731 / 866 |
| 1 | 100 ms | -9 / 243 / 572 | 680 / 834 |
| 1 | 2 ms | -9 / 27 / 382 | 672 / 834 |

## `RX Poll Interval (us)`: fewer and larger output messages

Build 1.0.0.12 or later. The value sets how long the plugin waits before it reads the channel
again after a read that gave no frame. The default is 100 (0.1 ms), which is the behavior of
all builds before.

Why you would change it: with the default, on a bus with traffic, almost each received frame
is its own message on `CAN_Frames_RX`. A consumer that does work for each message (for example
a decoder that updates all its tags for each message) then does that work for each frame. With
a larger value, all frames that came in one interval are in one message (at most
`Frames to read`; more frames go into the next message at once, with no loss).

| Value | Behavior |
| --- | --- |
| 0 or below | Used as 100 |
| 1 to 49 | Used as 50 |
| 50 to 999 | The plugin sleeps for that time after a read that gave no frame |
| 1,000 to 20,000 | Full milliseconds are used (2,500 is 2 ms). When no message waits to be sent, the plugin waits on the input FIFO `CAN_Frames_TX` for that time and then reads the channel. A new message to send ends the wait at once |
| Above 20,000 | Used as 20,000 |

What it costs and what it gives:

| | 100 (default) | 2,000 | 10,000 |
| --- | --- | --- | --- |
| Messages on `CAN_Frames_RX` on a busy bus (from the design, not measured) | About one for each frame | About one for each 2 ms | About one for each 10 ms |
| Time from the frame on the bus to the message, median / 99 % / max (measured) | 0.6 / 0.9 / 1.2 ms | 1.7 / 4.4 / 5.2 ms | 5.4 / 10.8 / 11.3 ms |
| CPU, one instance with no traffic (measured) | 12.4 to 13.5 % of one core | 2.0 to 2.5 % | 1.0 to 1.5 % |
| Send time error (measured, lead time 2 ms) | -9 / 163 / 397 us | -10 / 219 / 667 us | -10 / 169 / 541 us |

Rules:

- **A received frame can be up to about two intervals old** when the plugin also sends: near a
  send, the plugin waits for the send time and then for the interval, with no read between.
  Without sends it is one interval.
- **The value does not make sends late.** For values of 1,000 and above the plugin sees a new
  message to send in about 5 us (measured). The lead time rule of "Rules for the publisher"
  does not change.
- **Use it with `Read Timeout (ms)` = 0.** With the value 1 a read returns at the first frame,
  so each frame is its own message again. The two settings together are not tested.
- **No gain on a slow bus.** Frames that are further apart than the interval are one message
  each.
- An echo of a sent frame (`Echo TX`) is also read later, by up to the same time.

Measured with build 1.0.0.12 (2026-12-23, one run of 6,000 frames at 10 ms for each line, bus
at 500 kbit/s, `Read Timeout (ms)` = 0). All runs: no frame lost, no FIFO write timeout.

| `RX Poll Interval (us)` | Lead time | Second node sends each | Send time error median / 99 % / max (us) | Time to the message for frames of the second node, median / 99 % / max (ms) |
| --- | --- | --- | --- | --- |
| 100 | 100 ms | 7 ms | -10 / 238 / 363 | 0.61 / 0.90 / 1.25 |
| 100 | 2 ms | 7 ms | -9 / 163 / 397 | 0.61 / 0.92 / 1.21 |
| 2,000 | 2 ms | 7 ms | -10 / 219 / 667 | 1.66 / 4.39 / 5.18 |
| 10,000 | 2 ms | 7 ms | -10 / 169 / 541 | 5.40 / 10.85 / 11.27 |
| 10,000 | 100 ms | 1 ms | -4 / 259 / 643 | 5.48 / 10.50 / 20.79 |
| 10,000, `Frames to read` 4 | 100 ms | 1 ms | -5 / 262 / 474 | 5.54 / 10.60 / 19.59 |

Not tested: values between 100 and 2,000 and above 10,000; more than 1,000 frames in each
second with a large value; a configuration from an older build that does not have this value.

## Messages and frames

A message is one element of the `CAN_Frames_TX` FIFO. It holds one or more CAN frames (pcap
packets, one after the other) and one `T_Out`.

- The plugin sends all frames of one message together: one encode call and one send to the
  device. The device puts them on the bus one after the other, in the same sequence.
- Only the first frame is on the bus at `T_Out`. Each next frame follows as fast as the bus
  permits (about 0.25 ms for a classic frame with 8 data bytes at 500 kbit/s).
- The plugin does not combine separate messages. Two messages are two sends, also when they
  have the same `T_Out`; the second goes out directly after the first.

**Rule: put frames that are due at the same time in one message.** One message needs one
loop cycle of the plugin and one send to the device. Two messages need two, and the plugin
cannot read the channel between them. Example for 20 Hz and 10 Hz: each 100 ms the two frames
are due together, so that message has two frames; the message 50 ms later has one.

## Limits

| Limit | Value | Where it comes from |
| --- | --- | --- |
| Frames in one message | No limit from the class since build 1.0.0.4 (class package 1.0.0.1): a large message is sent in several passes. The limit is the size of one message (next line) | before build 1.0.0.4: 64 frames in the worst case, then an error |
| Size of one message | 120 bytes by default: 3 classic frames with 8 data bytes (32 bytes each), or 1 CAN FD frame with 64 data bytes (88 bytes) | default of the CIF CAN FIFO. A publisher that sets a larger size gets a larger FIFO |
| Messages that can wait | 64 by default. Send rate x lead time must be below 64 | default of the CIF CAN FIFO (50, made 64 by the FIFO) |
| Time between two send times | 1 ms is tested (build 1.0.0.5 or later). No read starts in the last 0.3 ms before a send | setting `Guard (us)`, default 300; setting `Read Timeout (ms)`, default 0. Before build 1.0.0.5: 2 ms |
| Lead time | 0.5 ms or more (tested down to 0.3 ms) with `Read Timeout (ms)` = 0. 2 ms or more with `Read Timeout (ms)` = 1 (tested at 2 ms and 100 ms) | the plugin looks at the input FIFO each 0.1 ms when the bus is quiet, and after each read when it is not. With `RX Poll Interval (us)` of 1,000 and above it waits on the input FIFO, so the lead time rule is the same (tested at 2 ms). Before build 1.0.0.5: 2 ms |
| CPU load | `Read Timeout (ms)` = 0: 10 to 30 % of one core for the plugin process (measured, up to 2,500 frames/s on the bus); 12.5 % for one instance with no traffic. `Read Timeout (ms)` = 1: about 3.5 % for one instance with no traffic (measured, build 1.0.0.11) | with the value 0 the plugin sleeps 0.1 ms when a read gives no frame; with the value 1 it waits in the read. A larger `RX Poll Interval (us)` also lowers the load: 2.0 to 2.5 % at 2,000 and 1.0 to 1.5 % at 10,000 for one instance with no traffic (measured, build 1.0.0.12) |
| Frames in one output message (`CAN_Frames_RX`) | 46. With the default `RX Poll Interval (us)` a message has 1 frame in most cases; with a larger value it has the frames of one interval | setting `Frames to read`; setting `RX Poll Interval (us)` |
| Age of a received frame in its message | About 0.6 ms in the median with the default. With a larger `RX Poll Interval (us)`: up to one interval, and up to about two intervals when the plugin also sends | see "RX Poll Interval (us): fewer and larger output messages" |
| Plugin instances | one for each CANsub channel | the device permits one connection for each channel |
| Frames late on the bus | About one frame in each second is 0.3 to 0.6 ms late. At a send period of 10 ms that is about one frame in 30 s; at 1 ms, about 40 frames in 60 s | Measured with build 1.0.0.8 on one device (firmware 02.05.00): the packet leaves the computer on time, and the frame is late on the bus. The cause is in the device; the question to the manufacturer is open |

Tested: messages with 1 frame, one send period up to 500 messages in each second, and up to
3000 frames in each second on the bus; a message with 2 classic frames in a short test.
Not tested yet: a message with more than 2 frames, a stream with mixed rates, CAN FD frames at
a high rate.

## Build

Open the LabVIEW projects in [`Build Library/`](Build%20Library/):

| Project | Output |
| --- | --- |
| `CAN_ReaderWriter_CANsub_BuildWin.lvproj` | Windows plugin packed library |
| `CAN_ReaderWriter_CANsub_BuildRT.lvproj` | Real-time plugin packed library |
| `CIF_CAN_ReaderWriter_CANsub_UI.lvproj` | Plugin UI packed library |

Build 1.0.0.9 or later needs the VI package `CAN RW CANsub` 0.1.1.10 or later (it has
`Set Sample Points.vi`).

The gRPC service definition is [`Grpc/proto/cif_can_readerwriter_cansub_plugin.proto`](Grpc/proto/cif_can_readerwriter_cansub_plugin.proto).

## Repository Layout

| Path | Description |
| --- | --- |
| `Build Library/` | LabVIEW projects that build the plugin and UI |
| `Callable Library/` | Callable plugin entry points |
| `Class/` | Plugin class |
| `Common/` | Shared types and subVIs |
| `Grpc/` | gRPC client, server, wrapper, and proto |
| `Tests/` | Interactive tests |
| `UI/` | Plugin UI |
| `LICENSE` | Apache License 2.0 |

## License

Copyright 2025-2026 CIF Foundation

Licensed under the Apache License, Version 2.0 (the "License"); you may not use this project except in compliance with the License. You may obtain a copy of the License at:

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software distributed under the License is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied. See the License for the specific language governing permissions and limitations under the License.

The full license text is in [`LICENSE`](LICENSE).
