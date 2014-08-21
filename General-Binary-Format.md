## Dynamic Array
```
B3 XX YY ZZ ?? <YY bytes follow (first element)>
```
 * **XX**: usually `0x00`, sometimes `0x01`
 * **ZZ**: (probably) represents the kind of data in the array

ZZ | Data
---- | ----
0x15 | Abilities in PlayerSegment
0xFE | Item section in PlayerSegement
0x17 | String data in PlayerSegment
0x85 | Unknown data after string data

after that, a varying amount of:
```
F3 XX YY 00 <YY bytes follow (element)>
```
It does not seem to have a footer or length encoded, so it probably ends when the next byte is not `F3`.