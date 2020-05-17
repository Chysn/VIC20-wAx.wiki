Registers for the next SYS may be set with

**;yy xx aa pr**

where:
_yy_ is the Y Register as a valid hexadecimal byte
_xx_ is the C Register as a valid hexadecimal byte
_aa_ is the Accumulator as a valid hexadecimal byte
_pr_ is the Processor Status Register as a valid hexadecimal byte

These values will be pulled by the next SYS command.

Note that you can set the registers by cursoring up to the BRK display:

**`BRK`<br/>**
**`&nbsp;Y: X: A: P: S: PC::`<br/>**
**`;12 34 56 78 71 1808<`/br>**

The Y,X,A, and P will be set. The stack pointer and program counter will be ignored.
