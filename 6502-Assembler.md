**Direct Mode**: https://youtu.be/04QsWkK4ksU **BASIC**: https://youtu.be/xDrt2aTW60Q

To assemble instructions, enter

**@addr mne [operand]**

where _addr_ is a valid 16-bit hexadecimal address, _mne_ is a 6502 mnemonic, and _operand_ is a valid operand. A description of the 6502 instructions is beyond the scope of this document.

wAx will assemble the instruction at the specified address. If the instruction was entered in direct mode, wAx will provide a prompt for the next address after the instruction. You may enter another instruction, or press RETURN.

## Persistent Counter

wAx keeps track of the address after the last assembled instruction. This address can be inserted into your code with the asterisk (*). This is especially useful when using BASIC programs for assembly. So instead of writing this:

```wax
10 @1800 LDA #"J"
20 @1802 JSR $FFD2
30 @1805 BRK
```
you can write this:

```wax
10 @1800 LDA #"J"
20 @*    JSR $FFD2
30 @*    BRK
```

This allows you to easily relocate the code by changing its address on the first line.

You may set the address of the persistent counter by using the * tool:

```wax
 5 *1800
10 @*    LDA #"J"
20 @*    JSR $FFD2
30 @*    BRK
```
