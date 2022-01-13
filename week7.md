## Mult.asm
程式參考老師範例https://gitlab.com/ccc110/co/-/blob/master/04/mult/Mult.asm
後自己寫的
```
// int main() {
//    int R0 = 3;
//    int R1 = 5;
// =>    int R2 = 0;
@0
D=A
@R2
M=D 
//    while (R0 > 0) {
// => loop:
(loop)
// =>    if (R0 <= 0) goto exit1;加完就結束
@R0
D=M
@exit1
D; JLE

// =>  R2 = R2 + R1;
@R1
D=M 
@R2
M=D+M

// =>  R0 = R0 - 1;
@R0
M=M-1

//     printf("R0=%d R1=%d R2=%d\n", R0, R1, R2);
// =>  goto loop;
@loop
0;JMP

// => exit1:結束迴圈
(exit1)
@exit1
0;JMP
//    }
```

## Fill.asm
程式引用老師範例https://gitlab.com/ccc110/co/-/blob/master/04/fill2/Fill.asm
後加註解:

* 按鍵盤時黑，放開白
* 16384-24575螢幕
* 24756鍵盤
```
// FOREVER:          // (FOREVER)
//   int i = 16384;  //   @16384, D=A, @i, M=D
// 
// WHILE:           // (WHILE)
//    if (i >= 24576)  //   @24576, D=A, @i, D=M-D           註：(D=i-24576)
//      goto WEND;     //   @WEND, D;JGE
//    int color = 0;   //   @color, M=0   // 白色
//    if (M[24576]==0) //   @24576, D=M
//      goto NEXT;     //   @NEXT, D;JEQ
//    color = -1;      //   @color, M=-1  // 黑色
//  NEXT:              // (NEXT)
//    M[i] = color;    //   @color, D=M, @i, A=M, M=D // 重要，難想
//    i++;             //   @i, M=M+1
//    goto WHILE;      //   @WHILE, 0;JMP
//  WEND:              // (WEND)
//
//  goto FOREVER;      //   @FOREVER, 0;JMP

(FOREVER)
// int i = 16384;
  @16384
  D=A
  @i
  M=D

(WHILE)
// if (i >= 24576) goto WEND;
  @24576
  D=A
  @i
  D=M-D //  註：(D=i-24576)
  @WEND
  D;JGE

// int color = 0;
  @color
  M=0   // 白色

// if (M[24576]==0)
  @24576
  D=M

// goto NEXT;
  @NEXT
  D;JEQ

// color = -1;
  @color
  M=-1  // 黑色

(NEXT)

// M[i] = color;
  @color
  D=M
  @i
  A=M
  M=D

// i++;
  @i
  M=M+1

// goto WHILE;
  @WHILE
  0;JMP

(WEND)

// goto FOREVER;
  @FOREVER
  0;JMP

```
