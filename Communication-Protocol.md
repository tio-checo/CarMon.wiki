# 5. Communication Protocol

[Back to the documentation home](https://github.com/tio-checo/CarMon/wiki)

This page adapts the communication reference from the [PIC32MX OBD Evaluation Board documentation on tio.cz](https://www.tio.cz/doku.php?id=projects:pic32mx_obd_evaluation_board). It describes the original PIC32 module protocol, including the CarMon logger and ECU interface. The original transport is Bluetooth; the application messages below are the protocol carried over that connection.

**Scope:** this is a reference for the documented PIC32 protocol, not a statement that every command is available in every firmware build. Availability depends on enabled modules, connected peripherals, and firmware revision. In particular, this page does not establish command or transport support in the ESP32-S3 port. Source omissions and inconsistencies are identified below rather than filled in with assumed behavior.

## Contents

- [Framing and notation](#framing-and-notation)
- [Responses and errors](#responses-and-errors)
- [CRC protection](#crc-protection)
- [Core module — P](#core-module--p)
- [CarMon logger — L](#carmon-logger--l)
- [CAN module — C](#can-module--c)
- [ECU and OBD module — E](#ecu-and-obd-module--e)
- [RFID module — R](#rfid-module--r)
- [Analog acquisition and processing — A and Q](#analog-acquisition-and-processing--a-and-q)
- [Example exchanges](#example-exchanges)
- [Open specification points](#open-specification-points)
- [Sources and attribution](#sources-and-attribution)

## Framing and notation

The host normally initiates an exchange by sending an ASCII command. Acquisition, logging, and monitoring operations may subsequently produce multiple or unsolicited messages.

```text
< ID CMD DATA [CRC] >
```

Spaces in packet layouts are for readability only: **do not transmit the spaces, field names, or square brackets**. Commands are case-sensitive: for example, `P` and `p` are different commands. Unless explicitly described as binary, numeric byte fields are represented as ASCII hexadecimal with leading zeroes.

| Notation | Meaning |
| --- | --- |
| `<`, `>` | Literal start-of-frame and end-of-frame characters. |
| `ID` | One literal module identifier. |
| `CMD` | Literal command character; some modules have an additional subcommand. |
| `1 B` | One numeric byte encoded as two hexadecimal characters, e.g. `08`. |
| `2 B`, `4 B` | Four or eight hexadecimal characters, respectively, e.g. `0014`. |
| `N B` | Variable number of bytes, each encoded by two hexadecimal characters. |
| `[CRC]` | Optional 16-bit frame checksum, transmitted as four hexadecimal characters when enabled. |
| `YYYYMMDDhhmmssmmm` | Decimal timestamp fields: year, month, day, hour, minute, second, millisecond. |

The original reference describes a data payload of up to 1 KiB, represented by up to 2 KiB of ASCII hexadecimal characters. Treat this as the documented protocol limit; confirm the receive-buffer and command limits of the target firmware before sending large messages.

### Module identifiers

| ID | Module |
| --- | --- |
| `A` | PIC analog-to-digital converter. |
| `C` | Controller Area Network (CAN). |
| `E` | ECU communication and OBD operations. |
| `L` | CarMon logger. |
| `M` | Reserved. |
| `P` | PIC core services. |
| `Q` | Analog data acquisition and post-processing. |
| `R` | RFID reader and log access. |

## Responses and errors

The generic response forms are:

| Outcome | Packet layout |
| --- | --- |
| Success without data | `< ID A [CRC] >` |
| Failure | `< ID N ERR [CRC] >` |
| Immediate data, or final packet of a generic transfer | `< ID 00 DATA [CRC] >` |
| Data will follow | `< ID D [CRC] >`, followed by data packets. |
| Intermediate data packet | `< ID PKT DATA [CRC] >` |

`ERR` and `PKT` are each 1 B. In the generic packet scheme, `00` marks the final packet. Streaming modes may instead use sequence numbers `01`–`FF`; apply the rules for the particular module. Some modules add a response subtype before the packet number, such as `< E P 00 ... >` for a PID reply.

### Shared negative acknowledgements

| Response suffix | Meaning |
| --- | --- |
| `N01` | Unknown module identifier or command. |
| `N02` | Invalid value or parameters. |
| `N03` | Underlying module busy. |
| `N04` | I/O error. |
| `N05` | CRC error. |

For example, `<PN02>` is a core-module invalid-parameter response with CRC disabled. The source also uses symbolic errors such as `EINVAL` and `EIO`; these are descriptions of errors, not literal strings to place on the wire. Module-specific errors are listed where the source defines them.

## CRC protection

Frame CRC protection is disabled by default. When enabled, calculate the checksum over the exact ASCII bytes between `<` and `>`, excluding the checksum field itself. Append the result as four hexadecimal characters before `>`.

The website calls this CRC-CCITT. The [PIC32 framing implementation](https://github.com/tio-checo/CarMon/blob/master/fw/common/Source/master_comm.c) and [CRC utility](https://github.com/tio-checo/CarMon/blob/master/fw/common/Source/utils.c) clarify the frame-checksum parameters:

| Parameter | Value |
| --- | --- |
| Width | 16 bits |
| Polynomial | `0x1021` |
| Initial value | `0xFFFF` |
| Input/output reflection | None |
| Final XOR | `0x0000` |
| Additional zero-byte padding | None |
| Check value for ASCII `123456789` | `29B1` |

These are the CRC-16/IBM-3740 parameters, also commonly called CRC-16/CCITT-FALSE. A Python example for preparing a frame is:

```python
from binascii import crc_hqx

def encode_frame(body, use_crc=False):
    data = body.encode("ascii")
    checksum = f"{crc_hqx(data, 0xFFFF):04X}" if use_crc else ""
    return f"<{body}{checksum}>".encode("ascii")

assert crc_hqx(b"123456789", 0xFFFF) == 0x29B1
assert encode_frame("AA08", True) == b"<AA0804BB>"
```

The literal checksum values in the website's introductory diagrams differ from this implementation; they are not reproduced here as test vectors. The values above have been recalculated for the published PIC32 framing code.

### Enabling or disabling frame CRC

```text
Request: < P C CRCEN [CRC] >
```

`CRCEN` is 1 B: `00` disables CRC and a nonzero value enables it. This controls frame protection, separately from the `Pc` checksum-calculation service. Send the configuration request using the current CRC mode. The PIC32 handler changes the mode while processing the request, so its acknowledgement uses the new mode; see the [core handler](https://github.com/tio-checo/CarMon/blob/master/fw/common/Source/pic_core.c).

The framing code exempts `Pc` requests from frame-CRC validation because that command is itself a checksum helper. Other requests must match the current protection setting.

## Core module — P

The core provides communication settings, EEPROM parameters, date/time services, temperature measurement, and low-level I²C access.

| Command | Operation |
| --- | --- |
| `c` | Calculate a checksum for supplied data. |
| `C` | Configure frame CRC protection. |
| `d` / `D` | Get / set date and time. |
| `t` | Read the MCP9801 temperature sensor. |
| `e` / `E` | Get / set an EEPROM parameter. |
| `i` / `I` | Read / write an I²C device. |

### Calculate a checksum

```text
Request: < P c TYPE P1 P2 P3 P4 DATA >
Reply:   < P 00 CRCVALUE TIME [CRC] >
```

| Field | Size | Meaning |
| --- | --- | --- |
| `TYPE` | One literal character | `s`: software CRC-CCITT; `d`: PIC32 DMA checksum calculation. |
| `P1` | 1 B | `00`: input not reflected; nonzero: input reflected for DMA. |
| `P2` | 1 B | CRC polynomial length, 1–32 bits. |
| `P3` | 4 B | CRC polynomial. |
| `P4` | 4 B | CRC seed. |
| `DATA` | N B | Input bytes encoded as ASCII hexadecimal. |
| `CRCVALUE` | 4 B | Calculated checksum. |
| `TIME` | 2 B | Calculation time in microseconds. |

All four parameter fields are present. Software mode uses `P4` with its fixed CRC algorithm; DMA mode uses the configurable parameters. Invalid parameters produce `N02`. Unlike the outer frame CRC, this service operates on the decoded data bytes supplied in `DATA`.

### EEPROM parameters

```text
Set:       < P E NUM VALUE [CRC] >
Get:       < P e NUM [CRC] >
Get reply: < P 00 VALUE [CRC] >
```

`NUM` is 1 B. The value size depends on the parameter.

| Parameter | Value size | Meaning |
| --- | --- | --- |
| `01` | 2 B | PID autoscan sampling period in milliseconds. |
| `02` | N B | PID autoscan groups. |

The website does not separately specify the stored encoding of parameter `02`. An invalid parameter number is reported as `EINVAL` in the source documentation.

### Date and time

```text
Set:       < P D YYYY MM DD hh mm ss [CRC] >
Get:       < P d [CRC] >
Get reply: < P 00 YYYY MM DD hh mm ss mmm [CRC] >
```

These are fixed-width **decimal ASCII** fields, not hexadecimal byte fields: year has four digits, milliseconds have three, and all other fields have two. Months are `01`–`12`, days `01`–`31`, hours `00`–`23`, minutes `00`–`59`, and milliseconds `000`–`999`. The source permits seconds `00`–`61` when setting time to account for leap seconds, but describes `00`–`59` in replies; verify acceptance in the target firmware. Invalid date/time values are documented as `EINVAL`.

### Temperature

```text
Request: < P t [CRC] >
Reply:   < P 00 TTTT [CRC] >
```

`TTTT` is a 2 B two's-complement temperature word. Bit 15 is the sign, bits 14–8 carry weights 64 through 1 °C, bits 7–4 carry weights 1/2 through 1/16 °C, and bits 3–0 are zero in the documented format. Interpreting the word as a signed 16-bit value and dividing by 256 gives degrees Celsius. Sensor resolution may limit the available fractional bits.

### I²C access

```text
Read:       < P i A1 A2 LN [CRC] >
Read reply: < P 00 DATA [CRC] >
Write:      < P I A1 A2 DATA [CRC] >
```

`A1` is the device address, `A2` the register address, and `LN` the requested read length; each is 1 B. The documented read-length range is 0–255 bytes. Write length follows from the payload. The source does not define whether `A1` is a 7-bit address or a shifted address byte, nor does it enumerate errors for these operations.

## CarMon logger — L

| Command | Operation |
| --- | --- |
| `C` | Select logger operating mode. |
| `l` | Get the last written sector number; listed in the source without a detailed packet layout. |
| `R` | Configure and read blocks from log storage. |
| `r` | Continue reading with the parameters previously supplied by `R`; detailed layout omitted in the source. |

### Operating mode

```text
Request: < L C MODE [CRC] >
Ack:     < L A [CRC] >
```

`MODE` is 1 B: `00` = configuration, `01` = autonomous, `02` = assisted.

### Read log storage

```text
Request: < L R CONF SECSTART BLKNUM [CRC] >
```

| Field | Size | Meaning |
| --- | --- | --- |
| `CONF` | 1 B | Transfer options below. |
| `SECSTART` | 4 B | First sector to read. |
| `BLKNUM` | 4 B | Number of blocks to read. |

| CONF bits | Meaning |
| --- | --- |
| 7–5 | Not assigned in the source. |
| 4 | `1`: binary transfer; `0`: ASCII transfer. |
| 3 | `1`: compressed block; `0`: uncompressed. |
| 2–0 | Sectors per block, described as 1–8; the encoding of eight sectors is not specified. |

For each block, the documented ASCII format is:

```text
< L A SN BLOCKDATA [CRC] >
```

`SN` is a 1 B sequence number in the range `01`–`FF`, incremented for each packet to help detect loss. This response contains data after `A`; do not parse it as an empty generic acknowledgement.

Binary mode is an exception to ASCII framing:

```text
DLE STX SN BLOCKDATA CHSUM DLE ETX
```

Each DLE byte occurring in the data is escaped by doubling it. The source does not fully define the compression method, binary checksum encoding/coverage, transfer completion, or retry behavior. Implementations of this path need confirmation against the selected firmware.

## CAN module — C

| Command / response | Meaning |
| --- | --- |
| `A` | Bus analysis. |
| `C` | CAN configuration. |
| `s` | Read status. |
| `S` | Transmit a frame. |
| `R` | Received-frame notification. |

### Configure mode and bitrate

```text
< C C 01 MODE SPEED [CRC] >
```

Both fields are 1 B.

| MODE | Meaning | SPEED | Bitrate |
| --- | --- | --- | --- |
| `00` | Normal | `00` | 1 Mbit/s |
| `01` | Disabled | `01` | 500 kbit/s |
| `02` | Loopback | `02` | 250 kbit/s |
| `03` | Listen only | `03` | 125 kbit/s |
| `04` | Listen all messages | — | — |

### Configure the acceptance filter

```text
< C C 02 MODE FILTER MASK [CRC] >
```

`MODE` is 1 B; `FILTER` and `MASK` are each 4 B. A set bit in `MASK` means the corresponding identifier bit is compared with `FILTER`.

- `MODE` bit 0: compare the identifier type when set; when clear, accept both standard and extended types subject to the ID mask.
- `MODE` bit 1: when type comparison is enabled, `0` selects standard IDs and `1` selects extended IDs.

### Analysis modes

```text
Start/configure: < C A MODE PARAMETERS [CRC] >
Stop:            < C A 00 [CRC] >
```

The configured acceptance filter applies to the documented snooping and analysis operations.

| MODE | Purpose | Additional parameters | Output |
| --- | --- | --- | --- |
| `01` | Forward received frames. | 1 B field-selection mask. | Selected fields from the frame layout below. |
| `02` | Discover identifiers. | None. | `< C R 00 ID [CRC] >` |
| `03` | Report changes in selected data bits. | 8 B comparison mask. | `< C R 00 ID DATA [CRC] >` |
| `04` | Collect timing statistics. | None. | Timing report when analysis is stopped. |

In mode `01`, mask bits 0–4 select `TSTAMP`, `TYPE`, `ID`, `DLC`, and `DATA`, respectively. With all fields selected, the notification is:

```text
< C R 00 TSTAMP TYPE ID DLC DATA [CRC] >
```

| Field | Size | Meaning |
| --- | --- | --- |
| `TSTAMP` | 2 B | Timestamp; its unit and wrap behavior are not stated in the source. |
| `TYPE` | 1 B | Bit 0 = remote frame (RTR); bit 1 = extended identifier (EID). |
| `ID` | 4 B | 11-bit standard or 29-bit extended identifier. |
| `DLC` | 1 B | Data length code, 0–8. |
| `DATA` | 0–8 B | Frame payload. |

Mode `02` discovers up to 100 identifiers. An all-ones identifier (`FFFFFFFF`) reports that the discovery buffer is full. In mode `03`, each set bit in the comparison mask selects a data bit whose change triggers a notification.

Mode `04` returns:

```text
< C 00 FNUM TTIME TMIN TMAX [CRC] >
```

`FNUM` is a 4 B received-frame count. `TTIME` is a 2 B duration in milliseconds. `TMIN` and `TMAX` are each 2 B intervals between successive frames in units of 100 microseconds.

### Read status

```text
Request: < C s [CRC] >
Reply:   < C 00 ERRSTS TERRCNT RERRCNT RXDROP [CRC] >
```

All four reply fields are 1 B. `TERRCNT` and `RERRCNT` are the transmit and receive error counters; `RXDROP` counts packets dropped on the path to the host under high load.

| ERRSTS bit | Flag | Meaning |
| --- | --- | --- |
| 6 | RXOVF | Receive buffer overflow. |
| 5 | TXBO | Transmitter bus-off state. |
| 4 | TXBP | Transmitter error-passive state. |
| 3 | RXBP | Receiver error-passive state. |
| 2 | TXWARN | Transmitter warning state. |
| 1 | RXWARN | Receiver warning state. |
| 0 | EWARN | Transmitter or receiver warning state. |

The original description associates passive states with error counts of at least 128, warning states with counts 96–127, and bus-off with a transmit error count of at least 256. Do not infer an encoding of 256 in the 1 B counter; use the bus-off status flag.

### Transmit a frame

```text
Request: < C S TYPE ID DLC DATA [CRC] >
Ack:     < C A [CRC] >
```

The fields use the sizes and type bits defined above. The source does not separately define the payload encoding for RTR frames or command-specific CAN errors.

## ECU and OBD module — E

The source lists top-level `C` (communication parameters) and `O` (OBD operations). The detailed commands below use the OBD selector `O`. Its following subcommand is a literal character, not the numeric OBD service identifier.

### Select the vehicle protocol

```text
Request: < E O C PROTO [CRC] >
Reply:   < E C A [CRC] >    (as shown in the original documentation)
```

`PROTO` is 1 B:

| Value | Protocol |
| --- | --- |
| `00` | Automatic selection. |
| `01` | KWP2000 normal. |
| `02` | KWP2000 debug. |
| `03` | KWP2000 combined with CAN; configure CAN separately. |
| `04` | CAN, 11-bit standard IDs, 250 kbit/s. |
| `05` | CAN, 11-bit standard IDs, 500 kbit/s. |
| `06` | CAN, 29-bit extended IDs, 250 kbit/s. |
| `07` | CAN, 29-bit extended IDs, 500 kbit/s. |

The source's configuration reply has an extra `C` compared with the generic acknowledgement. Confirm the response used by the selected firmware; do not assume every successful command returns the same header.

### Read a current PID value

```text
Request: < E O P MODE PID [CRC] >
Reply:   < E P 00 PID DATA [CRC] >
```

`MODE` and `PID` are each 1 B. `MODE=01` requests a standard OBD PID; `MODE=21` requests a Toyota-specific PID. `DATA` has the size and conversion defined for that PID and engine.

### Start or stop periodic acquisition

```text
Start:  < E O p SR NF NM NS LIST_F LIST_M LIST_S [CRC] >
Stream: < E p SN PID DATA [CRC] >
Stop:   < E O p [CRC] >
Ack:    < E A [CRC] >    (stop acknowledgement)
```

`SR` is a 2 B sampling period in milliseconds. `NF`, `NM`, and `NS` are 1 B PID counts for the fast, medium, and slow groups. Each list contains that group's PID bytes in order. Streaming messages use a 1 B sequence number `SN` in the range `01`–`FF`, followed by the 1 B PID and its value. The website does not define the exact scheduling ratio between the three groups.

### Freeze-frame data

```text
Request: < E O F FFN PID [CRC] >
Reply:   < E F 00 FFN PID DATA [CRC] >
```

`FFN` is the 1 B freeze-frame number, and `PID` is 1 B.

### Read confirmed diagnostic trouble codes

First read current PID `01` to obtain the stored DTC count. If the count is nonzero, request each DTC by its zero-based index:

```text
Request: < E O D DTCN [CRC] >
Reply:   < E D 00 DTC [CRC] >
```

`DTCN` is 1 B and the returned `DTC` is 2 B. A nonexistent index is documented as `EINVAL`. Decode the DTC count within PID `01` according to that PID's definition; the complete PID value is not simply the count.

### Clear emission-related diagnostic information

```text
< E O R [CRC] >
```

This operation clears diagnostic information, including the malfunction indicator lamp, stored trouble codes, and freeze-frame data. It is **not a read-only operation**. The source documents `EIO` when the ECU cannot perform it under current conditions, such as while the engine is running.

## RFID module — R

| Operation | Request | Response |
| --- | --- | --- |
| Enable live reports | `< R E [CRC] >` | `< R A [CRC] >` |
| Disable live reports | `< R D [CRC] >` | `< R A [CRC] >` |
| Read first logged record | `< R R F [CRC] >` | `< R 00 TIMESTAMP RFIDDATA [CRC] >` |
| Read next logged record | `< R R N [CRC] >` | Same record format; `< R 00 [CRC] >` marks the end. |
| Read all logged records | `< R R A [CRC] >` | Numbered records, then `< R 00 [CRC] >`. |
| Delete logged records | `< R C [CRC] >` | `< R A [CRC] >` |

Live reports use:

```text
< R SN YYYY MM DD hh mm ss mmm RFIDDATA [CRC] >
```

The timestamp is decimal ASCII with millisecond resolution. `RFIDDATA` is 12 ASCII hexadecimal characters. During bulk log reads, the sequence starts at `01`, increments through `FF`, and wraps to `01`; an empty `00` packet terminates the transfer. Reading the first record again restarts sequential reading.

Reads may return `RN03` when the module is busy reading or writing a record. For deletion, the original source specifically lists `RN10` for busy and `RN13` for unavailable log storage. Deletion truncates the log to zero length.

## Analog acquisition and processing — A and Q

These are PIC evaluation-board functions documented alongside CarMon. Their presence here does not imply that they are enabled in the CarMon logger build.

The introductory ADC example is `<AA08>` with CRC disabled: read channel `08` through module `A`. A complete standalone `A` command reference is not provided by the source.

### Acquisition configuration

The source describes a 10-bit PIC ADC with up to 16 analog inputs, a 16-word result buffer, channel scanning, selectable triggers, and up to 1,024 samples per acquisition cycle. The acquisition sampling interval is described as 200 microseconds to 1 second.

```text
Configure: < Q C CH AM TM TE TP SR RR PREN POSTN [CRC] >
Run:       < Q R [CRC] >
Stop:      < Q S [CRC] >
```

| Field | Size | Meaning |
| --- | --- | --- |
| `CH` | 1 B | ADC channel. |
| `AM` | 1 B | `01`: single acquisition; `02`: continuous. |
| `TM` | 1 B | `01`: normal trigger; `02`: automatic, without waiting for a trigger. |
| `TE` | 1 B | `01`: rising edge; `02`: falling edge. |
| `TP` | 2 B | Trigger parameter, dependent on `TE`. |
| `SR` | 2 B | Sampling interval encoded as `0xVVVU`. |
| `RR` | 2 B | Refresh interval encoded as `0xVVVU`. |
| `PREN` | 2 B | Pre-trigger sample count, `0000`–`0400`. |
| `POSTN` | 2 B | Post-trigger sample count, `0000`–`0400`. |

For `SR` and `RR`, the low hexadecimal digit `U` selects microseconds (`0`), milliseconds (`1`), or seconds (`2`); `VVV` is the value. Normal acquisition collects pre-trigger samples, waits for the trigger, and then collects post-trigger samples. Auto mode returns all acquired data. The source also says normal mode returns all acquired data when `PREN=0`.

The source does not fully specify raw sample packets or the relationship between individual pre/post-trigger limits and the total buffer limit. Invalid configuration is documented as `EINVAL`; run/stop error descriptions are incomplete.

### Post-processing

```text
Generic:             < Q P M PARAMETERS [CRC] >
Disable:             < Q P 00 [CRC] >
Signal analysis:     < Q P 02 A [CRC] >
FFT acquisition:     < Q P 01 A LOG2N [CRC] >
FFT with test input: < Q P 01 T DATA [CRC] >
```

`M` is a 1 B processing-module identifier. `A` and `T` here are literal action characters. `LOG2N` is 1 B, with FFT sample count `N = 2^LOG2N`. Test data are supplied as hexadecimal-encoded bytes.

Signal analysis returns:

```text
< Q 00 MEAN RMS MIN MAX F1 F2 F3 F4 F5 [CRC] >
```

`MEAN`, `RMS`, `MIN`, and `MAX` are each 2 B. The source defines `RMS` as the **square of the RMS value of the AC component**, and `MIN`/`MAX` as extrema of the AC component. Each frequency entry is `FREQ` (2 B) followed by `MAG` (2 B), for 20 B across all five entries. Scaling, signedness, and a complete FFT response format are not specified by the source.

## Example exchanges

These examples show formatting, not recorded hardware sessions. CRC is disabled unless explicitly noted. Whitespace and arrows are explanatory, not transmitted.

```text
Read standard OBD PID 0C (engine speed):
Host   -> <EOP010C>
Device -> <EP000C1AF8>    illustrative payload: PID 0C, raw value 1AF8

Read CAN status:
Host   -> <Cs>
Device -> <C0000000000>  illustrative reply with all four status fields zero

Stop periodic PID acquisition:
Host   -> <EOp>
Device -> <EA>

ADC channel 08, with frame CRC already enabled:
Host   -> <AA0804BB>     CRC of the ASCII body AA08 is 04BB
```

## Open specification points

The website is a useful historical reference, but several details need firmware-specific confirmation:

- Its introductory checksum literals do not match the published PIC32 frame-CRC implementation; use the recalculated check vectors above for that implementation.
- The logger's three-bit sector-count field is described as supporting 1–8 without explaining the encoding of eight. Compression, binary-transfer checksum details, and completion/retry rules are also incomplete.
- I²C addressing convention, CAN snoop timestamp units, some response layouts, and several error tables are not specified.
- The OBD configuration acknowledgement differs from the generic format in the source; it is retained and explicitly labelled above.
- Exact periodic PID scheduling and some acquisition/FFT formats remain unspecified.

These gaps have not been treated as evidence of successful implementation or hardware verification. When documenting a particular firmware build, record its version or commit and any observed differences from this reference.

## Sources and attribution

Adapted from the **tio-wiki, “PIC32MX OBD Evaluation Board”** communication documentation, [original page](https://www.tio.cz/doku.php?id=projects:pic32mx_obd_evaluation_board), accessed 26 November 2026. The page displays a [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) license. This adapted page is provided under the same license.

Changes include Markdown conversion, reorganization, rewritten explanations, explicit field notation, implementation-based CRC clarification, new illustrative examples, and identification of gaps in the original specification. This documentation license does not assign a license to the CarMon source code or hardware files.

Implementation references used for CRC clarification: [PIC32 framing](https://github.com/tio-checo/CarMon/blob/master/fw/common/Source/master_comm.c), [core command handler](https://github.com/tio-checo/CarMon/blob/master/fw/common/Source/pic_core.c), and [CRC utilities](https://github.com/tio-checo/CarMon/blob/master/fw/common/Source/utils.c).
