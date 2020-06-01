https://youtu.be/OpsAa4LsbCs

Registers for the next SYS may be set with

**;yr xr [ac] [pr]**

where:

_yr_ is the Y Register as a valid hexadecimal byte

_xr_ is the C Register as a valid hexadecimal byte

_ac_ is the Accumulator as a valid hexadecimal byte

_pr_ is the Processor Status Register as a valid hexadecimal byte

Note that you can set the registers for the next SYS or Subroutine Execution (<-) by cursoring up to the BRK display:

**`BRK`<br/>**
**` Y: X: A: P: S: PC::`<br/>**
**`;12 34 56 78 71 1808`</br>**

The Y,X,A, and P save locations will be set. The stack pointer and program counter will be ignored.

When the register editor is displayed, you're seeing the actual contents of the registers at the time of the last BRK.

However, when you _edit_ these values, you're editing the "saved register" locations that BASIC reads and uses to set registers during the execution of the SYS command. The wAx left-arrow command (Subroutine Execution) uses the BASIC SYS command, so it will use these values, as well.

For this reason, if you look at the register display right after editing the registers, you may see different values than you expect. Just keep in mind that you're editing values that will be sent to the next SYS or Subroutine Execution, and not the registers themselves.