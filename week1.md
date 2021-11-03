# 第一章習題

## not
```

```
![not](/.245609922_10224255999540304_3387642230721549237_n.jpg)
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
