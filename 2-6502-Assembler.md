**Direct Mode**: https://youtu.be/04QsWkK4ksU **BASIC**: https://youtu.be/IjkWEIqPZec

To assemble instructions, enter

**@addr mne [operand]**

where _addr_ is a valid 16-bit hexadecimal address, _mne_ is a 6502 mnemonic, and _operand_ is a valid operand. A description of the 6502 instructions is beyond the scope of this document.

wAx will assemble the instruction at the specified address. If the instruction was entered in direct mode, wAx will provide a prompt for the next address after the instruction. You may enter another instruction, or press RETURN.

## .byte Entry

To add specific bytes using the Assembler, enter

**@addr .nn [nn] [nn] [nn]**

with up to 4 bytes of hexadecimal numbers after a period. If you entered this in direct mode, wAx will provide a prompt for the next instruction.

## Forward Relative Branching

https://youtu.be/LDU9IEIbsYM

In cases where the target of a relative branch instruction (BEQ, BNE, BCC, etc.) in currently unknown, you may enter an asterisk (*) as the operand of a branch instruction, like

@1200 BCC *

Later in your code, you may resolve this instruction's offset to the current address with an asterisk after the address:

@122f *

If you're in direct mode, the prompt will remain at the same address, but the relative branch instruction's operand will be updated.

You may only have one forward instruction active at a time. If you put an asterisk after another instruction, that instruction will become active. If you resolve another address, the instruction's offset will be updated again. This is useful if you made a mistake setting the original address.