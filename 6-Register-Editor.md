Registers for the next SYS may be set with

**;yr [xr] [ac] [pr]**

where:
_yr_ is the Y Register as a valid hexadecimal byte
_xr_ is the C Register as a valid hexadecimal byte
_ac_ is the Accumulator as a valid hexadecimal byte
_pr_ is the Processor Status Register as a valid hexadecimal byte

When you edit these values, you're not editing the registers directly, but setting the "saved register" locations that BASIC reads and uses to set registers during the execution of the SYS command. The wAx left-arrow command (Subroutine Execution) uses the BASIC SYS command, so it will use these values, as well.

Note that you can set the registers by cursoring up to the BRK display:

**`BRK`<br/>**
**` Y: X: A: P: S: PC::`<br/>**
**`;12 34 56 78 71 1808`</br>**

The Y,X,A, and P will be set. The stack pointer and program counter will be ignored.
