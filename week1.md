# 第一章習題

## not
```

```
## and
```
/**
 * And gate: 
 * out = 1 if (a == 1 and b == 1)
 *       0 otherwise
 */

CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=a,b=b,out=ab);
    Not(in=ab,out=out);
}

```
![](D:\downloads%-zue37Q17b-9szpXeZ3vT3cSzk-k0.png)