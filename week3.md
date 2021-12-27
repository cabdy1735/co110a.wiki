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
CHIP FullAdder {
    IN a, b, c;  // 1-bit inputs
    OUT sum,     // Right bit of a + b + c
        carry;   // Left bit of a + b + c

    PARTS:
    // Put you code here:
    Xor(a=a, b=b, out=axb);
    Xor(a=axb, b=c, out=sum);
    And(a=a, b=b, out=ab);
    And(a=a, b=c, out=ac);
    And(a=b, b=c, out=bc);
    Or(a=ab, b=ac, out=t);
    Or(a=t, b=bc, out=carry);
}
```
![.jpg](https://github.com/cabdy1735/co110a/blob/master/jpg/fulladder.jpg)
## Adder16
```
```
## Inc16
```
```
