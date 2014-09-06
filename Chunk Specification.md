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
- **length:** ``12``

```
22
19 00 00 40 // Player Entity ID
19 00 00 40 // Entity ID that died giving XP
00 00 96 43 // XP gained as a float
```

# Gold gain
- **blocktype:** ``0xE4``
- **length:** ``0x8``

This is sent at least 2 times every 0.5sec for each player. One contains minion gold (?) and one GP5.

```
F3 00 08 00 // Block header 
19 00 00 40 // Entity ID receiver
33 33 73 3F // Amount gained as float, here 0.95 (default gold per 0.5 sec)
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

# Start Deathtimer
- **blocktype:** ``0x5E``
- **length:** ``0x12``

```
B3 00 12 5E 00 // Block header
1A 00 00 40 // Player entity ID
00 00 00 00
07 00 00 00
00 00 70 41 // 15.0, deathtimer in seconds
00 4C
```

# Movement commands (Waypoints)
- **Shows unit location when they start a new movement, and the location they are headed**
- **Mostly useful for extracting position data but isn't updated constantly, i.e. when someone clicks to move across the map and waits the entire time to arrive (though you could calculate this given the movement speed)**

- **blocktype:** ``0x61``

```
// x and y coords are relative to the center of the map (i.e. the middle of the map is x=0, y=0)
ff ff ff ff // time as a float from game begin
01 // number of units associated with this packet (numUnits)
00 // magic zero?, or maybe will populate if the number of units > 0xff somehow
// repeated struct : numUnits
  02 // number of coordinates for unit (numCoords)
     // if 3 coords, 2 coords expected?
     // if odd number of coords (besides 3), first bitmask byte will be 0xff and will not start with lsb, but numCoords%8 lsb (so if 5 coordinates, will start with the 5th lsb), corner case, may be incorrect
  19 00 00 40 // entity id
  // repeated struct : (floor((numCoords - 2)/8))
    ff // bit mask for absolute or relative position
  ff ff // starting x coords, signed 2byte
  ff ff // starting y coords. signed 2byte
  // repeated struct : numCoords/2 (really repeats : numCoords times, but each coord alternates between x and y, so struct is twice as big, and there may be a spare coord at the end in odd cases)
    ff, ff ff // x coord, dependant on bitmap
    ff, ff ff // y coord, dependant on bitmap
              // if bitmask bit is 1, relative position (signed 1 byte)
              // if bitmask bit is 0, absolution position (signed 2 bytes)
              // bitmask starts with (first byte after entity id, lsb -> msb) -> (following bytes, lsb -> msb)
  // if numCoords is odd (besides 3), will have extra coord that doesn't belong to x or y, see not from previous struct
  ff, ff ff // unknown coord, dependant on bitmap
```

# Take damage
- **blocktype:** ``0x65``
- **length:** ``0xD``

```
14 // Maybe damage type? here magical
3D 01 00 40 // Damage receiver
19 00 00 40 // Damage dealer
2B EB C2 43 // Amount as a float
```

# Ability Level
- **blocktype:** ``0x15``
- **length:** ``0x03``

Structure:
```
abilityId:  short
level:      byte
```

# Effect Definition
- **blocktype:** ``0x17``
- **length:** variable

Structure:
```
effectId:    short
effectName:  string (null-terminated)
```