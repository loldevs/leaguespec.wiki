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
08 6F PP 00 00 40 XX XX 00 00 YY ZZ ZZ 40 ??
```

* **PP** Summoner ID
* **XX** Seems to be the item ID
* **YY** Seems to be the Slot ID
* **ZZ** Seems to be the total item count on the given Slot
* **??** Not certain about it, it seems to range from 90-96 but sometimes it is a completely different value.

