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
08 6F PP XX XX 00 00 YY ZZ ZZ 40
```

* **PP** Entity ID, it might be 1 or 4 bytes, it varies if it is inside an action block or not.
* **XX** Item ID
* **YY** Slot ID (starts at 0)
* **ZZ** Total item count on the given Slot
* **??** Not certain about it, it seems to range from 90-96 but sometimes it is a completely different value.

# Champion Ability Spending Segment

```
03 15 PP XX XX XX ...
```

* **PP** Entity ID, it might be 1 or 4 bytes, it varies if it is inside an action block or not.
* **XX** Ability ID

_PS: it may contains more bytes, to be more precise, 12 bytes, but this is the most important part._