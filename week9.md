## Memory
![.jpg](https://github.com/cabdy1735/co110a/blob/master/jpg/memory.jpg)
```
CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux(in=load,sel=address[14],a=a,b=b);
    RAM16K(in=in,load=a,address=address[0..13],out=outram);
    Screen(in=in,load=b,address=address[0..12],out=outsc);
    Keyboard(out=outkeyboard);
    Mux4Way16(a=outram,b=outram,c=outsc,d=outkeyboard,sel=address[13..14],out=out);
}
```
## Computer
![.jpg](https://github.com/cabdy1735/co110a/blob/master/jpg/computer.jpg)