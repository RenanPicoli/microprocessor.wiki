# microprocessor
small and simple MIPS processor, written in VHDL

* Single cycle datapath.

* ALU operands and addresses are 32 bit.

* All addresses point to a single **byte**, but memories are read in 32 bit words, so the last 2 bits of addresses are always zero. 

* It fetches instructions during rinsig edge of clock, accesses register file, perform operations and accesses a D-cache (mini_ram), during the falling edge it will update the register file or the D-cache.

* First version was based upon the slides used in EE375 - Computer Architecture w/ microcontrollers, wich I took at West Point during my exchange in 2017.

* After finishing the first version (general-purpose processor), I decided to upgrade the design foccusing on its application to control or signal processing. Therefore, **what I am building is some kind of cpu for a DSP or microcontroller**.

* I added some instructions to operate on immediates (16 bits).

* **It is important to note that instructions that read and write the same register SHOULD NOT be followed by instructions that check for ALU flags since the ALU's operand and result will change after the falling edge of the first instruction.** 

* I added a 32-bit single cycle multiplier, in order to provide **mult** and **imul** instructions (unsigned and signed multiplication, respectively). The 64-bit result is stored in two 32-bit registers: **hi** (upper half) and **lo** (lower half) and can be retrieved with instructions **mflo** (move from lo to an ordinary register) and **mfhi** (move from hi to an ordinary register).

* I added a single precision FPU with 4 operations: addition, subtraction, multiplication, division. Subnormal numbers are **not** supported yet. 

* My project is built inside Quartus Prime Lite and I am using Modelsim for simulation.

* I am using Altera DE2-115 board for the tests.

# Supported instructions

## Instruction formats:

### R-type:

| 0x0 | rs | rt | rd | shamt | funct |
|:-----:|:-----:|:-------:|:-----:|:----------:|:---------:|
| 31:26 | 25:21 | 20:16 | 15:11 | 10:6 | 5:0 |

### Jump:

| 0x2 | address |
|:-----:|:-----:|
| 31:26 | 25:0 |

### Branch:

| 0x4 | rs | rt | address |
|:-----:|:-----:|:-------:|:-----:|
| 31:26 | 25:21 | 20:16 | 15:0 |

### Halt:

disconnect processor clock until some event wakes the processor again

| 0x6 | unnused (leave it zeroed) |
|:-----:|:-----:|
| 31:26 | 25:0 |

### Cache_req:

Use this instruction to get the D-cache filled from the fifo in 1 cycle of processor clock 

| 0x7 | unnused (leave it zeroed) |
|:-----:|:-----:|
| 31:26 | 25:0 |

### Filter_write:

updates filter coefficients with values on specific bus

| 0x8 | unnused (leave it zeroed) |
|:-----:|:-----:|
| 31:26 | 25:0 |

### Load/store:

| 0x35 or 0x43 | rs | rt | address |
|:-----:|:-----:|:-------:|:-----:|
| 31:26 | 25:21 | 20:16 | 15:0 |


## Instuctions:

|opcode | ALUOp |operation| funct |ALU function|ALU control|tested?|
|:-----:|:-----:|:-------:|:-----:|:----------:|:---------:|:-----:|
|  lw <br> 100011|   00  |load word|XXXXXX |   add      |   0010    |  yes   |
|  sw <br> 101011|   00  |store word|XXXXXX|   add      |   0010    |  yes   |
|  mult <br> 000101|  11  |unsigned <br> multiplication|XXXXXX| multiplication |   1000  |  yes |
|  imul <br> 001101|  11  |signed <br> multiplication|XXXXXX| multiplication |   1011  |  yes |
|  mflo <br> 100101|  11  |move from lo to register|XXXXXX |   pass lo     |  1010  |  yes   |
|  mfhi <br> 101101|  11  |move from hi to register|XXXXXX |   pass hi     |  1001  |  yes   |
|  addi <br> 001000|   11  |add immediate|XXXXXX|  add    |   0010    |  yes  |
|  subi <br> 001001|  11 |subtract immediate|XXXXXX|subtract|   0110  |  yes  |
|  andi <br> 000011|  11 |and immediate|XXXXXX|  and    |   0000    |  yes |
|  ori <br> 000001 |  11 |or immediate|XXXXXX|  or    |   0001    |  yes |
|  xori <br> 010000|  11 |xor immediate|XXXXXX|  xor    |   0011    |  yes |
|  nori <br> 010100|  11 |nor immediate|XXXXXX|  nor    |   1100    |  yes |
|  slti <br> 010101|  11 |set-on-less-than immediate<br>(treats operands as unsigned)|XXXXXX|set-on-less-than| 0111 |  yes |
|  filter_write <br> 001000|   XX  |  updates filter <br> coefficients|XXXXXX |   *none*   |   XXXX    |  no  |
|  cache_req <br> 000111|   XX  |  sends cache request   |XXXXXX |   *none*   |   XXXX    |  no  |
|  halt <br> 000110|   XX  |  halts processor   |XXXXXX |   *none*   |   XXXX    |  no  |
|  beq <br> 000100|   01  |branch equal|XXXXXX| subtract |   0110    |  yes  |
|  jmp <br> 000010|   XX  |  jump   |XXXXXX |   *none*   |   XXXX    |  yes  |
|R-type <br> 000000|   10  |  add    |100000 |   add      |   0010    |  yes  |
|       |       |subtract |100010 |  subtract  |   0110    |  yes  |
|       |       |   and   |100100 |    and     |   0000    |  yes  |
|       |       |    or   |100101 |    or      |   0001    |  yes  |
|       |       |   xor   |100111 |    xor     |   0011    |  yes  |
|       |       |   nor   |101000 |    nor     |   1100    |  yes  |
|     |      |set-on-less-than<br>(treats operands as unsigned)|101010|set-on-less-than|0111|  yes  |
|     |      |floating point addition<br>(fadd)|000000| *none* | XXXX |  yes |
|     |      |floating point subtraction<br>(fsub)|000010| *none* | XXXX |  yes |
|     |      |floating point multiplication<br>(fmul)|000001| *none* | XXXX |  yes |
|     |      |floating point division<br>(fdiv)|000011| *none* | XXXX |  yes |


# Possible improvements

* Adding support for function calls (stack register, call, ret).
* Adition of IRQ line(s).
* Expansion of datapath and FPU to 64 bits.
* Pipelining.