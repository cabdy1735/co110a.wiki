# 第一章習題

## not
```

```
![111](https://github.com/cabdy1735/co110a/blob/master/thumbnail_1280X720.jpg)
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
