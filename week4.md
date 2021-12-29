## ALU nostate
```
CHIP ALU nostate{
    IN  
        x[16], y[16],  // 16-bit inputs        
        zx, // zero the x input?
        nx, // negate the x input?
        zy, // zero the y input?
        ny, // negate the y input?
        f,  // compute out = x + y (if 1) or x & y (if 0)
        no; // negate the out output?

    OUT 
        out[16], // 16-bit output
        zr, // 1 if (out == 0), 0 otherwise
        ng; // 1 if (out < 0),  0 otherwise

    PARTS:
   // Put you code here:
    Mux16(a=x,b=false,sel=zx,out=zxout);
    Not16(in=zxout,out=notzxout);
    Mux16(a=zxout,b=notzxout,sel=nx,out=nxout);
   
    Mux16(a=y,b=false,sel=zy,out=zyout);
    Not16(in=zyout,out=notzyout);
    Mux16(a=zyout,b=notzyout,sel=ny,out=nyout);

    Add16(a=nyout,b=nxout,out=addxy);
    And16(a=nyout,b=nxout,out=andxy);
    Mux16(a=andxy,b=addxy,sel=f,out=fxy);
    
    Not16(in=fxy,out=nfxy);
    Mux16(a=fxy,b=nfxy,sel=no,out=out);
}
```
## ALU
```
CHIP ALU {
    IN  
        x[16], y[16],  // 16-bit inputs        
        zx, // zero the x input?
        nx, // negate the x input?
        zy, // zero the y input?
        ny, // negate the y input?
        f,  // compute out = x + y (if 1) or x & y (if 0)
        no; // negate the out output?

    OUT 
        out[16], // 16-bit output
        zr, // 1 if (out == 0), 0 otherwise
        ng; // 1 if (out < 0),  0 otherwise

    PARTS:
   // Put you code here:
   Mux16(a=x,b=false,sel=zx,out=zxout);
    Not16(in=zxout,out=notzxout);
    Mux16(a=zxout,b=notzxout,sel=nx,out=nxout);
   
    Mux16(a=y,b=false,sel=zy,out=zyout);
    Not16(in=zyout,out=notzyout);
    Mux16(a=zyout,b=notzyout,sel=ny,out=nyout);


    Add16(a=nyout,b=nxout,out=addxy);
    And16(a=nyout,b=nxout,out=andxy);
    Mux16(a=andxy,b=addxy,sel=f,out=fxy);
    
    Not16(in=fxy,out=nfxy);
    Mux16(a=fxy,b=nfxy,sel=no,out=out,out[0..7]=outLeft, out[8..15]=outRight, out[15]=ng);

    Or8Way(in=outLeft, out= orLeft);      
    Or8Way(in=outRight, out=orRight);    
    Or(a=orLeft, b=orRight, out=notzr); 
    Not(in=notzr, out=zr);
}

```
![.jpg](https://github.com/cabdy1735/co110a/blob/master/jpg/ALU.jpg)