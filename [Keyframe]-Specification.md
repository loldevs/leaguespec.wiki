# General Structure
 - [Header](#wiki-keyframe-header) (0x10 bytes)
 - n [Player Segments](#wiki-player-segment)
 - n [Turret Segments](#wiki-turret-segment)
 - Unknown data

Note: everything is in little endian.
# KeyFrame Header
```
03 XX XX XX     // Timestamp, in seconds, as float        
XX 02 00 00
00 61 00 00
00 00 00 00
```

# Player segment

 * There is one player segment for each player in game.

Refer to [Keyframe: Player Segment](./Keyframe:-Player-Segment)

# Turret Segment

 * There is one turret segment for each standing turret.

Refer to [Keyframe: Turret Segment](./Keyframe:-Turret-Segment)