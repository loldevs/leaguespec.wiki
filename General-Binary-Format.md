# General Binary Format
 * Each keyframe and chunk is a sequence of blocks.
 * Each block starts with a marker byte, which determines its structure.
 * A block encapsulates a game packet

## Marker byte

### Marker bits (high to low):

|       | 1 2 3 4 |
|-------|---------|
| **0** | 0 0 0 0 |
|   1   | 0 0 0 1 |
| **2** | 0 0 1 0 |
| **3** | 0 0 1 1 |
|   4   | 0 1 0 0 |
|   5   | 0 1 0 1 |
|   6   | 0 1 1 0 |
| **7** | 0 1 1 1 |
|   8   | 1 0 0 0 |
| **9** | 1 0 0 1 |
| **A** | 1 0 1 0 |
| **B** | 1 0 1 1 |
|   C   | 1 1 0 0 |
|   D   | 1 1 0 1 |
|   E   | 1 1 1 0 |
| **F** | 1 1 1 1 |

|   | 5 6 7 8 |
|---|---------|
| **0** | 0 0 0 0 |
| **2** | 0 0 1 0 |
| **3** | 0 0 1 1 |
| **4** | 0 1 0 0 |
| **5** | 0 1 0 1 |
| **7** | 0 1 1 0 |

### Bitflags

Bit 1: Time format
 * 0 => 4-bytes (float, absolute timestamp, in seconds)
 * 1 => 1 byte (uint8, milliseconds since last block)

Bit 2: Include blocktype byte
 * 0 => yes
 * 1 => no (same as previous block)

Bit 3: Blockparam length
 * 0 => 4 bytes
 * 1 => 1 byte (relative to previous block)

Bit 4: Bytes reserved for the contentlength
 * 0 => 4 bytes
 * 1 => 1 byte

Bits 5-8: Channel (?)
 * as defined [here](https://github.com/spudgy/IntWars/blob/master/common.h#L106)
 * 2 only occurs with 0x76, param is always 0
 * 3 is most common, it may have an entityId as param
 * 4 only occurs with 0x61 and 0xc4, param is always 0
 * 7 only occurs at 0s time, param is unknown
   
## Block structure

marker + [time] + [contentlength] + (blocktype) + [blockparam] + [blockcontent]
```
B3 [00] [C3] (4B) [00] ...
83 [00] [12 02 00 00] (29) [19 00 00 40] ...
A3 [00] [28 01 00 00] (45) [00] ...
F3 [00] [03] [00] ...
93 [00] [07] (FE) [00 00 00 00] ..
73 [XX XX XX XX] [03] [00] ...
```

### Blocktype
 * A blocktype is a certain kind of message, or packet
 * They usually have the same size, or at least share structure
 * They are shared across keyframes and chunks
 * The blocktype ``0xFE`` seems to be a container for various different types, determined by the first 2 bytes of the content. (They probably ran out of types with only 1 byte for type.)

### Time
 * In seconds of gametime, specifies when the block (like an event) occurred and should be replayed.
 * It does not (significantly) change in a keyframe.

### Blockparam
 * Most of the time, the 32-bit values are entity ID.
 * The 8-bit values are, like with time, relative to the previous entity ID.

Example: Towers(0x9d) in a keyframe
```
[0x7ce]	marker: 0x93	time: 0.000801043s	size: 0x4a	type: 0x9d	param: 0x40000001
[0x820]	marker: 0xb3	time: 0.000801043s	size: 0x98	type: 0xfe	param: 0x0
[0x8bd]	marker: 0xb3	time: 0.000801043s	size: 0x4a	type: 0x9d	param: 0x1
[0x90c]	marker: 0xb3	time: 0.000801043s	size: 0x98	type: 0xfe	param: 0x0
[0x9a9]	marker: 0xb3	time: 0.000801043s	size: 0x4a	type: 0x9d	param: 0x1
[0x9f8]	marker: 0xb3	time: 0.000801043s	size: 0x98	type: 0xfe	param: 0x0
[0xa95]	marker: 0xb3	time: 0.000801043s	size: 0x4a	type: 0x9d	param: 0x1
[0xae4]	marker: 0xb3	time: 0.000801043s	size: 0x98	type: 0xfe	param: 0x0
[0xb81]	marker: 0xb3	time: 0.000801043s	size: 0x4a	type: 0x9d	param: 0x1
[0xbd0]	marker: 0xb3	time: 0.000801043s	size: 0x98	type: 0xfe	param: 0x0
[0xc6d]	marker: 0xb3	time: 0.000801043s	size: 0x4a	type: 0x9d	param: 0x1
[0xcbc]	marker: 0xb3	time: 0.000801043s	size: 0x98	type: 0xfe	param: 0x0
[0xd59]	marker: 0xb3	time: 0.000801043s	size: 0x4a	type: 0x9d	param: 0x1
[0xda8]	marker: 0xb3	time: 0.000801043s	size: 0x98	type: 0xfe	param: 0x0
[etc...]
```

# Example keyframe
## Keyframe header
```
03 // flags correct
D4 00 FF 44 // float: 2040.02 [time]
02 00 00 00 // [contentlength]
62 // [blocktype]
00 00 00 00 // [blockparam]
00 00 // [blockcontent]
```

## PlayerSegment header
```
B3 // flags correct
00 // [time]
C3 // [contentlength]
4C // [blocktype]
00 // [blockparam]
[... 0xC3 bytes ...]
```

## Runes and Masteries
```
83 // flags correct
00 // [time]
12 02 00 00 // [contentlength]
2A // [blocktype]
19 00 00 40 // EntityID [blockparam]
[... 0x212 bytes ...]
```

## Items
```
B3 // flags correct
00 // [time]
98 // [contentlength]
FE // [blocktype]
00 // [blockparam]
[... 0x98 bytes ...]
```

## PlayerData
```
A3 // flags correct
00 // [time]
28 01 00 00 // [contentlength]
46 // [blocktype]
00 // [blockparam]
[... 0x128 bytes ...]
```

## Abilities
```
B3 // flags correct
00 // [time]
03 // [contentlength]
15 // [blocktype]
00 // [blockparam]
00 05 00 // [blockcontent] 5 points in q
F3 // flags correct
00 // [time]
03 // [contentlength]
00 // [blockparam]
01 05 00 // [blockcontent] 5 points in w
[etc...]
```