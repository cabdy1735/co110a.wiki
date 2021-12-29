## Bit
```
CHIP Bit {
    IN in, load;
    OUT out;

    PARTS:
    // Put your code here:
    Mux(a=gayout,b=in,sel=load,out=a);
    DFF(in=a,out=out,out=gayout);
}

```
![.jpg](https://github.com/cabdy1735/co110a/blob/master/jpg/bit.jpg)
## Register
```
```
## RAM8
```
```