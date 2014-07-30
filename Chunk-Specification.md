# Header

```
| 00          04 |
|----------------|
| AA BB BB BB BB |
```

* **AA** Seems to be *03* or *04* all the time
* **BB BB BB BB** Timestamp in seconds as 32bit float in little endian byte order (IEEE-754)

The time will be all zero for champion select / loading chunks. 

# Item Purchase Segment

```
08 6F PP PP PP PP XX XX 00 00 YY ZZ ZZ 40
or
08 6F 00 XX XX 00 00 YY ZZ ZZ 40
```

* **PP** Summoner ID
* **XX** Item ID
* **YY** Slot ID (starts at 0)
* **ZZ** Total item count on the given Slot
* **??** Not certain about it, it seems to range from 90-96 but sometimes it is a completely different value.

The second segment happens whenever the action is inside an action block related to a single player.