## Dynamic Array
```
B3 00 XX ?? ?? <X bytes follow (first element)>
```
after that, a varying amount of:
```
F3 00 XX 00 <X bytes follow (element)>
```
It does not seem to have a footer or length encoded, so it probably ends when the next byte is not `F3`.