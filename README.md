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

## Rules for the publisher of `CAN_Frames_TX`

The plugin has no send rates of its own. It sends each message at the `T_Out` of the message.
A stream with different rates (for example 20 Hz and 10 Hz) is made by the publisher.

| Rule | Reason |
| --- | --- |
| Write the messages in the sequence of their `T_Out` | The plugin holds one message at a time. A message behind a later one is sent late |
| One `T_Out` is for the whole message | Frames that must go out at different times need different messages |
| A send period of 1 ms works, with reads (build 1.0.0.5 or later) | The plugin reads between sends and does not wait in a read. Tested: 60,000 sends at 1 ms, all 60,000 echoes read. Before build 1.0.0.5: 2 ms or more |
| Write each message 0.5 ms or more before its `T_Out` (build 1.0.0.5 or later) | Tested down to 0.3 ms: 99 % of the frames are sent on time. A frame can be up to about 0.6 ms late when its send time is in the status call (one call in each second) or when the bus is busy. Since build 1.0.0.7 the status call is made only when the next send is more than 2 ms away (and at the latest after 5 s): 55 % to 78 % fewer of these late frames in the tests. Before build 1.0.0.5: 2 ms or more |
| Send rate x lead time must be below 64 messages | The input FIFO has 64 slots with the default sizes |
| At most 3 classic frames or 1 CAN FD frame with 64 data bytes in one message | The default message size is 120 bytes. A publisher that sets a larger size gets a larger FIFO |

A message with a `T_Out` in the past is sent at once. It is not lost.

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
| Lead time | 0.5 ms or more (tested down to 0.3 ms) | the plugin looks at the input FIFO each 0.1 ms when the bus is quiet, and after each read when it is not. Before build 1.0.0.5: 2 ms |
| CPU load | 10 to 30 % of one core for the plugin process (measured, up to 2,500 frames/s on the bus) | the plugin sleeps 0.1 ms when a read gives no frame |
| Frames in one output message (`CAN_Frames_RX`) | 46 | setting `Frames to read` |
| Plugin instances | one for each CANsub channel | the device permits one connection for each channel |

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
