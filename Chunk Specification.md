# Known Block Types
Data Type | Definition
---|---
0x07 | [Entity Ownership](#entity-ownership)
0x15 | [Ability Level](#ability-level)
0x17 | [Effect Definition](#effect-definition)
0x22 | [Experience Gain](#experience-gain)
0x40 | [Attention Ping](#attention-ping)
0x42 | [Emotion](#emotion)
0x5E | [Start Death Timer](#start-death-timer)
0x61 | [Movement Group](#movement-group)
0x65 | [Make Damage](#make-damage)
0x6F | [Item Purchase](#item-purchase)
0x85 | [Spell Cooldown](#spell-cooldown)
0x98 | [Summoner Disconnect](#summoner-disconnect)
0x9F | [Item Update](#item-update)
0xAE | [Set Health](#set-health)
0xC4 | [Entity Attribute Group](#entity-attribute-group)
0xE0 | [Set Team](#set-team)
0xFE | [Extended Type Packet](#extended-type-packet)

# Entity Ownership
### Description
It is used to set the owner of the given entity, for example a ward.
### Data Type
```
0x07
```
### Owner
The entity. (Ex: Ward)
### Packet Structure
```
Owner Entity ID - 4 bytes
```

# Ability Level
### Description
Defines the ability level of an entity.
### Data Type
```
0x15
```
### Owner
The entity.
### Packet Structure
```
Ability ID - byte
Skill Level - byte
Unknown - byte 
```

# Effect Definition
### Description
Defines a new effect
### Data Type
```
0x17
```
### Owner
The entity who uses the effect
### Packet Structure
```
Entity Effect ID - Short
Effect Name - Null Terminated String
```

# Experience Gain
### Description
Defines the amount of experience a given entity gains.
### Data Type
```
0x22
```
### Owner
The entity.
### Packet Structure
```
Killer Entity ID - 4 bytes (Might be different than the packet owner)
Killed Entity ID - 4 bytes
Experience Gained - Float
```

# Attention Ping
### Description
Defines an attention ping.
### Data Type
```
0x40
```
### Owner
Nothing.
### Packet Structure
```
X Position - Float
Y Position - Float
Target Entity ID - 4 bytes (Might be 00)
"Pinger" Entity ID - 4 bytes
Ping Type - byte
```

# Emotion
### Description
Defines an emotion, such as dance, joke, etc.
### Data Type
```
0x42
```
### Owner
Entity ID
### Packet Structure
```
Emotion Type - byte
```

# Start Death Timer
### Description
Start the death timer count down.
### Data Type
```
0x5E
```
### Owner
Killed Entity ID
### Packet Structure
```
Killer Entity ID - 4 bytes
Unknown - 8 bytes
Death Timer - Float - seconds
Unknown - 2 bytes
```

# Movement Group
### Description
Defines a movement action, might be more than one moving entity.
Shows unit location when they start a new movement, and the location they are headed
### Data Type
```
0x61
```
### Owner
Nothing.
### Packet Structure
```
Timestamp in ms from start of game - 4 bytes
Number of Movement Info (MoveNum) - Short
    [MoveNum]
    Coordinates Number (CoordNum) - byte
    Entity ID - 4 bytes
    (CASE: CoordNum is odd)
        Unknown - 1 byte
        CoordNum = CoordNum - 1
    (CASE: CoordNum is greater than 2)
            [floor((CoordNum - 3) / 8) + 1]
            Coordinates BitMask - byte
    Starting X Position - Short
    Starting Y Position - Short
        [CoordNum/2]
        (CASE: Coordinate BitMask bit is 1)
            X Coord - byte
        (CASE: Coordinate BitMask bit is 0)
            X Coord - Short
        (CASE: Coordinate + 1 BitMask bit is 1)
            Y Coord - byte
        (CASE: Coordinate + 1 BitMask bit is 0)
            Y Coord - Short
```

# Make Damage
### Description
Makes damage to another entity.
### Data Type
```
0x65
```
### Owner
Damage Receiver Entity ID
### Packet Structure
```
Damage Receiver Entity ID - 4 byte
Damage Dealer Entity ID - 4 byte
Amount of Damage - Float
```

# Item Purchase
### Description
Item purchase segment.
### Data Type
```
0x6F
```
### Owner
Entity ID
### Packet Structure
```
Item ID - Int
Slot ID - byte
Item Count on Slot - Short
Unknown - byte
```


# Spell Cooldown
### Description
Define the spell cooldown of an entity
### Data Type
```
0x85
```
### Owner
Entity ID
### Packet Structure
```
Ability ID - byte
Unknown - 4 bytes
Cooldown - Float
```

# Summoner Disconnect
### Description
Tells when a summoner disconnect in a game.
### Data Type
```
0x98
```
### Owner
Nothing
### Packet Structure
```
Disconnecting Entity ID - 4 bytes
Unknown - 1 byte
```

# Item Update
### Description

### Data Type
```
0x9F
```
### Owner
Entity ID
### Packet Structure
```
Slot ID - byte
Item Count on Slot- Short
```

# Set Health
### Description
Set an Entity Health
### Data Type
```
0xAE
```
### Owner
Entity ID
### Packet Structure
```
Unknown - 2 bytes
Max Health - Float
Current Health - Float
```

# Entity Attribute Group
### Description
Can update multiple attributes of multiple entities.
### Data Type
```
0xC4
```
### Owner
Nothing
### Packet Structure
```
Timestamp - 4 bytes
Entity Update Count - byte
    [Entity Update Count]
    Bit Mask Group - byte
    Entity ID - 4 bytes
        [Each Group] 
        Bit Mask Attributes - 4 bytes
        Group Size - byte
            [Each Attribute]
            Data - variable
```

# Set Team
### Description
Sets a team to the given entity.
### Data Type
```
0xE0
```
### Owner
Entity ID
### Packet Structure
```
Team ID - byte
```

# Extended Type Packet
### Description
Contains a packet with a type higher than 0xFF.
### Data Type
```
0xFE
```
### Owner
Owner of the packet
### Packet Structure
```
Packet ID - Short
Packet Data - (size - 2) bytes
```