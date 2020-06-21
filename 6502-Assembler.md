**Direct Mode**: https://youtu.be/04QsWkK4ksU **BASIC**: https://youtu.be/xDrt2aTW60Q

To assemble instructions, enter

**@addr mne [operand]**

where _addr_ is a valid 16-bit hexadecimal address, _mne_ is a 6502 mnemonic, and _operand_ is a valid operand. A description of the 6502 instructions is beyond the scope of this document.

wAx will assemble the instruction at the specified address. If the instruction was entered in direct mode, wAx will provide a prompt for the next address after the instruction. You may enter another instruction, or press RETURN.

## Comments

wAx stops parsing text after a semicolon, so everything after a semicolon is a comment. One exception is that the label sigil (the minus sign) is applied prior to parsing, so this should not be used in comments.

```wax
@1800 AND #$01 ; MASK BIT 0
```

## Immediate Mode Operands

wAx supports several types of operands for immediate mode instructions (e.g., LDA #)

```wax
@1800 LDA #$0C        ; HEX
@1802 LDY #"J"        ; CHARACTER
@1804 LDX #%10011011  ; BINARY BYTE
@1806 CMP #7          ; BASE-10 BYTE
```
## Accumulator Mode Operand

wAx supports both explicit and implicit syntax for accumulator mode instructions (ROR, ROL, LSR, ASL):

```wax
@1800 ROR A  ; TAKE YOUR
@1802 ROR    ; PICK!
```

## Entering Data

In addition to 6502 code, you may also enter program data with the @ tool. The following formats are supported:

### Text

You may enter quoted text of up to 16 characters:

```wax
@1800 "YOUR TEXT HERE"
```

### Hex Bytes

You may enter up to four bytes (in direct mode) or up to eight bytes (in a BASIC program) using a colon:

```wax
@1800 :1A 2B 3C 4D
```

### Binary Bytes

You may enter one binary character (eight bits) using a percent sign:

```wax
@1800 %00110001
```

## The Persistent Counter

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
## Labels

wAx is a "somewhat symbolic assembler." Addresses can be represented as single-character labels* prefixed with the minus sign.

_* A label name may be a digit (0-9) or letter (A-Z). There are also special labels (@ and >) which will be addressed further down_

```wax
10 @1800 LDA #"J"
20 @*    LDY #22
30 @* -P JSR $FFD2
40 @*    DEY
50 @*    BNE -P
60 @*    RTS
```

Labels can be used after (as above) or before they are assigned to an address, like this:

```wax
100 @*    LDA $912D
110 @*    AND #%01000000
120 @*    BEQ -2
130 @*    JMP $EAFB
140 @* -2 LDY $FA
150 @;    ETC...
```

### High and Low Bytes

For instructions that require one-byte operands (for example, immediate and zeropage instructions), you may specify the high and low byte of a label by placing L or H immediately after the label:

```wax
10 @900F -C ; SCREEN AND BORDER COLOR
100 *A000
105 @*     SEI
110 @*     LDA #-IL  ; LOW BYTE OF IRQ HANDLER ADDRESS
115 @*     STA $0314
120 @*     LDA #-IH  ; HIGH BYTE OF IRQ HANDER ADDRESS
125 @*     STA $0315
130 @*     CLI
140 @*     RTS
145 @* -I
150 @*     INC -C
155 @*     JMP $EABF
```

_A label may be placed alone on a line, or with instruction (or data) immediately after it on the same line._

### Special Labels (@ and >)

You may use @ as a special looping label. @ can be re-defined and re-used throughout your program as needed:

```wax
