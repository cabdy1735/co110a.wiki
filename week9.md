圖片出自https://www.nand2tetris.org/project05 pdf內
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
```
CHIP CPU {

    IN  inM[16],         // M value input  (M = contents of RAM[A])
        instruction[16], // Instruction for execution
        reset;           // Signals whether to re-start the current
                         // program (reset==1) or continue executing
                         // the current program (reset==0).

    OUT outM[16],        // M value output
        writeM,          // Write to M? 
        addressM[15],    // Address in data memory (of M)
        pc[15];          // address of next instruction

    PARTS:
    // Put your code here:
    ROM32K(address=pc,out=instruction);
    CPU(inM=inM,instruction=instruction,reset=reset,outM=outM,writeM=writeM,addressM=addressM,pc=pc);
    Memory(in=outM, load=writeM, address=addressM,out=inM);
}
```