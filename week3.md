## HalfAdder
```
CHIP HalfAdder {
    IN a, b;    // 1-bit inputs
    OUT sum,    // Right bit of a + b 
        carry;  // Left bit of a + b

    PARTS:
    // Put you code here:
    Xor(a=a,b=b,out=sum);
    And(a=a,b=b,out=carry);
}

```
![.jpg](https://github.com/cabdy1735/co110a/blob/master/jpg/halfadder.jpg)
## FullAdder
```
```
## Adder16
```
```
## Inc16
```
```
