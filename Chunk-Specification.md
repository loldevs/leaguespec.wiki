# Header

```
| 00          04 |
|----------------|
| AA BB BB BB BB |
```

* **AA** Seems to be *03* or *04* all the time
* **BB BB BB BB** Timestamp in seconds as 32bit float in little endian byte order (IEEE-754)

The time will be all zero for champion select / loading chunks. 

# Item Purchase
- **blocktype:** ``0x6F``
- **length:** ``0x8``

```
13
3F 89 29 42 // time
08 // length
6F // blocktype
19 00 00 40 // Entity ID
E9 03 00 00 // Item ID
00 // Slot ID
01 00 // Item count on slot
40
```

# Champion Ability Spending Segment

```
03 15 PP XX XX XX ...
```

* **PP** Entity ID, it might be 1 or 4 bytes, it varies if it is inside an action block or not.
* **XX** Ability ID

_PS: it may contains more bytes, to be more precise, 12 bytes, but this is the most important part._

# Experience Gain
- **blocktype:** ``0x22``
- **length:** ``0x12``

```
22
19 00 00 40 // Player Entity ID
19 00 00 40 // Entity ID that died giving XP
00 00 96 43 // XP gained as a float
```

# Jungle Spawn - Not fully decoded, only extracting Entity ID from creep name
- **blocktype:** ``0x63``
- **length:** ``0x152``

```
63
19 00 00 40 // Entity ID
?? ?? ?? ?? // x for entity
?? ?? ?? ?? // y for entity
?? ?? ?? ?? // z for entity
?? ?? ?? ?? // x for camp
?? ?? ?? ?? // y for camp
?? ?? ?? ?? // z for camp
?? ?? ?? ?? // x for camp rounded?
?? ?? ?? ?? // y for camp rounded?
?? ?? ?? ?? // z for camp rounded?
?? // camp id
??????????????? // ASCII chars for Jungle Creep name
```
