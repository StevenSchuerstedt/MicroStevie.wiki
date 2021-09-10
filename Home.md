Welcome to the MicroStevie wiki!

Designing and implementing a CPU using the Basys-3 FPGA. 

OISC (= One instruction set computer)
There is only one instruction needed for universal computation (=> Turing complete)

A von Neumann execution Model (data and instructions are in memory, sequential program execution)

For Example: SUBLEQ => subtract and branch if equal or less

SUBLEQ(A, B, C)


Ram[b] = Ram[b] - Ram[a]

if(Ram[b] <= 0)

   goto c

==> lets introduce some terminology

ToDo:
- fetch cylce working ...?
- simple execution cycle working, to subtract two values in ram...?
- multiple subtract cycles working
- now add the last missing piece, branching mechanism

Branching:
- if result in ram is <= 0, transfer control to third parameter
- check display of negative numbers in ram? can alu do that? => looks fine
- add a flags register, enable flags register if alu negative signal is on
- make IR wider to hold 3 parameters e.g. 24 bits
- also change bus size etc
- add flags register as input for control logic
- add a final branching control step if flags register is on
- read third parameter in program counter count value to transfer program control

### subtract cycle
Data width = 16, Address width = 8

Program in Ram: 
[0] == address of 2 values in ram to subtract 
=> 8 bit + 8 bit address
00000010 00000011
ram[2], ram[3]


![](https://github.com/StevenSchuerstedt/MicroStevie/blob/main/images/architecture_topLevel.png)

### Programming FPGA using Verilog
MicroStevie CPU is a module in Verilog
What are inputs/outputs of a CPU?
=> Based on 8-Bit Computer and the 6502 Processor. 
There are data lines and address lines and a clock line. 

### Architecture
- The MicroStevie CPU
- some RAM
- a clock

## RAM 
standard RAM with write enable and output enable control signals and some address and data lines. Implemented in a Verilog Module. 
=> Write and test all modules seperatly

=> fixed stupid ram bug, reading values from ram and initalizing ram works 
initialize ram with software
byte addresable etc?
address space: total number of addressable entrys, e.g. 2^address size
addressability: how many bits in each location

## ALU
word size? what is the size of one operand the alu can operate on? 
For our OISC we only need the alu to do subtraction. thats pretty easy. Also there needs to be a way to indicate if the value is <= 0, so we need a flags mechanism for that.
## Program Counter
Simple counter

## Control Logic
every module has control- and data signals. The control logic is the heart of the cpu. It controls the flow of the modules, so they all can work together. 
control signals are stored in memory, microprogrammed
Fetch cycle, execution cycle

## Registers
Two general purpose registers, tied directly to the alu A and B. A memory address register and a instruction register. 
A special IR register, to ouput the first or second half of the register content, to get the address of the two operands.

### MicroStevie Architecture
- ProgrammCounter, with jump cabability
- ALU, capable of Subtraction
- some branching mechanism, maybe flags?
- some registers

### Input/Output
only output for the beginning. Input is implicit by programming ram directly when initializing the fpga. 
Output would be possible with specific command, or by using a specific address in memory. 
Memory mapped Output. Have a specific address in ram always be displayed at the 7-segment. This way the subleq instruction alone is sufficient for output.