# Cpu Emulator Documentation

## Table of Contents
---
- [Introduction](#Introduction)
- [Assembler](#Assembler-Table-of-Contents)

## Introduction
---

## Assembler Table of Contents
---
- [Archetecture](#Archetecture)
  - [Registers](#Registers)
- [Move](#Move)
  - [mov](#mov)
  - [f.mov](#f.mov)
  - [mov.ge](#mov.ge)
  - [mov.g](#mov.g)
  - [mov.le](#mov.le)
  - [mov.l](#mov.l)
  - [mov.e](#mov.e)
  - [mov.c](#mov.c)
  - [mov.ne](#mov.ne)
- [Jump](#Jump)
  - [cmp](#cmp)
  - [f.cmp](#f.cmp)
  - [jmp](#jmp)
  - [jal](#jal)
  - [jge](#jge)
  - [jg](#jg)
  - [jle](#jle)
  - [jl](#jl)
  - [je](#je)
  - [jne](#jne)
- [Math](#Math)
  - [add](#add)
  - [uadd](#uadd)
  - [f.add](#f.add)
  - [sub](#sub)
  - [usub](#usub)
  - [f.sub](#f.sub)
  - [mul](#mul)
  - [f.mul](#f.mul)
  - [div](#div)
  - [f.div](#f.div)
  - [and](#and)
  - [or](#or)
  - [xor](#xor)
  - [lsl](#lsl)
  - [ulsl](#ulsl)
  - [lsr](#lsr)
  - [ulsr](#ulsr)
- [Memory](#Memory)
  - [sw](#sw)
  - [sh](#sh)
  - [sb](#sb)
  - [lw](#lw)
  - [lh](#lh)
  - [lb](#lb)
  - [f.s](#f.s)
  - [f.l](#f.l)
  - [push](#push)
  - [pop](#pop)
 
### Archetecture
---
#### Registers
The assembler recognises 21 different 32 bit integer registers and 16 different 32 bit floating point registers, all of which are accessable in an assembly program given the correct tokens are used to reference them.


Tokens used to reference the integer registers are: *R0, R1, R2, R3, R4, R5, R6, R7, R8, R9, R10, R11, R12, R13, R14, R15, PC, BP, SP, FR, RA*

- R0-R15 are used as data registers
- <span style="color:red">PC is the program counter</span>
- <span style="color:red">BP is the base pointer and points to the base of the stack</span>
- <span style="color:red">SP is the stack pointer and points to the top of the stack</span>
- <span style="color:red">FR is the flags register</span>
- <span style="color:red">RA is the return address</span>

<span style="padding:50px; color:Blue">* Red coloring = Avoid editing </span>

### Move
---
#### mov
Moves a value into an integer register.

The syntax of mov is `mov target, value`
- `target` is an integer register
- `value` is an integer register or immediate decimal value
#### f.mov
Moves a value into an floating point register.

The syntax of f.mov is `f.mov target, value`
- `target` is a float register
- `value` is an integer register, float register, or immediate float value
#### mov.ge
Moves a value into an integer register if the greater or the equal flag bit is set.

The syntax of mov.ge is `mov.ge target, value`
- `target` is an integer register
- `value` is an integer register or immediate decimal value
#### mov.g
Moves a value into an integer register if the greater than flag bit is set.

The syntax of mov.g is `mov.g target, value`
- `target` is an integer register
- `value` is an integer register or immediate decimal value
#### mov.le
Moves a value into an integer register if the less or the equal flag bit is set.

The syntax of mov.le is `mov.le target, value`
- `target` is an integer register
- `value` is an integer register or immediate decimal value
#### mov.l
Moves a value into an integer register if the less than flag bit is set.

The syntax of mov.l is `mov.l target, value`
- `target` is an integer register
- `value` is an integer register or immediate decimal value
#### mov.e
Moves a value into an integer register if the equal flag bit is set.

The syntax of mov.e is `mov.e target, value`
- `target` is an integer register
- `value` is an integer register or immediate decimal value
#### mov.c
Moves a value into an integer register if the carry flag bit is set.

The syntax of mov.c is `mov.c target, value`
- `target` is an integer register
- `value` is an integer register or immediate decimal value
#### mov.ne
Moves a value into an integer register if the equal to flag bit is not set.

The syntax of mov.ne is `mov.ne target, value`
- `target` is an integer register
- `value` is an integer register or immediate decimal value
### Jump
---
#### cmp
Compares the first value to the second value and sets the appropriate flag bits.

The syntax of cmp is `cmp value1, value2`
- `value1` is an integer register
- `value2` is an integer register
#### f.cmp
Compares the first value to the second value and sets the appropriate flag bits.

The syntax of f.cmp is `f.cmp value1, value2`
- `value1` is a float register
- `value2` is a float register
#### jmp
Jumps to a location in RAM.

The syntax of jmp is `jmp value`
- `value` is a location tag or integer register
#### jal
Loads the next instruction location into the return address and jumps to a location in RAM.

The syntax of jal is `jal value`
- `value` is a location tag or integer register
#### jge
Jumps to a location in RAM if the greater or the equal to flag bit is set.

The syntax of jge is `jge value`
- `value` is a location tag or integer register
#### jg
Jumps to a location in RAM if the greater than flag bit is set.

The syntax of jg is `jg value`
- `value` is a location tag or integer register
#### jle
Jumps to a location in RAM if the less than or the equal to flag bit is set.

The syntax of jle is `jle value`
- `value` is a location tag or integer register
#### jl
Jumps to a location in RAM if the less than flag bit is set.

The syntax of jl is `jl value`
- `value` is a location tag or integer register
#### je
Jumps to a location in RAM if the equal to flag bit is set.

The syntax of je is `je value`
- `value` is a location tag or integer register
#### jne
Jumps to a location in RAM if the equal to flag bit is not set.

The syntax of jne is `jne value`
- `value` is a location tag or integer register
### Math
---
#### add
Adds two integer values together and puts the result into a register, this operation is signed.

The syntax of add is `add target, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### uadd
Adds two integer values together and puts the result into a register, this operation is unsigned.

The syntax of uadd is `uadd target, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### f.add
Adds two float values together and puts the result into a register.

The syntax of f.add is `f.add target, value1, value2`
- `target` is a float register
- `value1` is a float constant or float register
- `value2` is a floar constant or float register
#### sub
Subtracts two integers and puts the result into a register, this operation is signed.

The syntax of sub is `sub target, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### usub
Subtracts two integers and puts the result into a register, this operation is unsigned.

The syntax of usub is `usub target, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### f.sub
Subtracts two floats and puts the result into a register.

The syntax of f.sub is `f.sub target, value1, value2`
- `target` is a float register
- `value1` is a float constant or float register
- `value2` is a float constant or float register
#### mul
Multiplies two integers and puts the result into a register.

The syntax of mul is `mul taget, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### f.mul
Multiplies two floats and puts the result into a register.

The syntax of f.mul is `f.mul taget, value1, value2`
- `target` is a float register
- `value1` is a float constant or float register
- `value2` is a float constant or float register
#### div
Divides two integers and puts the result into a register.

The syntax of div is `div taget, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### f.div
Divides two floats and puts the result into a register.

The syntax of f.div is `f.div taget, value1, value2`
- `target` is a float register
- `value1` is a float constant or float register
- `value2` is a float constant or float register
#### and
Puts the and of 2 integer values into a register.

The syntax of and is `and taget, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### or
Puts the or of 2 integer values into a register.

The syntax of or is `or taget, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### xor
Puts the xor of 2 integer values into a register.

The syntax of xor is `xor taget, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### lsl
Puts the left shift of 2 integer values into a register, this operation is signed.

The syntax of lsl is `lsl taget, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### ulsl
Puts the left shift of 2 integer values into a register, this operation is unsigned.

The syntax of ulsl is `ulsl taget, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### lsr
Puts the right shift of 2 integer values into a register, this operation is signed.

The syntax of lsr is `lsr taget, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
#### ulsr
Puts the right shift of 2 integer values into a register, this operation is signed.

The syntax of lsr is `lsr taget, value1, value2`
- `target` is an integer register
- `value1` is an integer constant or integer register
- `value2` is an integer constant or integer register
### Memory
---
#### sw
Stores a word into a memory address.

The syntax of sw is `sw addr, target, offset`
- `addr` is an integer register
- `target` is an integer constant or integer register
- `offset` is an integer constant
#### sh
Stores a half word into a memory address.

The syntax of sh is `sh addr, target, offset`
- `addr` is an integer register
- `target` is an integer constant or integer register
- `offset` is an integer constant
#### sb
Stores a byte into a memory address.

The syntax of sb is `sb addr, target, offset`
- `addr` is an integer register
- `target` is an integer constant or integer register
- `offset` is an integer constant
#### lw
Loads a word from RAM into a register.

The syntax of lw is `lw addr, target, offset`
- `addr` is an integer register
- `target` is an integer constant or integer register
- `offset` is an integer constant
#### lh
Loads a half word from RAM into a register.

The syntax of lh is `lh addr, target, offset`
- `addr` is an integer register
- `target` is an integer constant or integer register
- `offset` is an integer constant
#### lb
Loads a byte from RAM into a register.

The syntax of lb is `lb addr, target, offset`
- `addr` is an integer register
- `target` is an integer constant or integer register
- `offset` is an integer constant
#### f.s
Stores a float into a memory address.

The syntax of sw is `sw addr, target, offset`
- `addr` is an integer register
- `target` is a float constant or float register
- `offset` is an integer constant
#### f.l
Loads a float from RAM into a register.

The syntax of f.l is `f.l addr, target, offset`
- `addr` is an integer register
- `target` is a float constant or float register
- `offset` is an integer constant
#### push
Pushes a value from a register to the stack.

The syntax of push is `push target`
- `target` is an integer or float register
#### pop
Pops a value from stack into a register.

The syntax of pop is `pop target`
- `target` is an integer or float register