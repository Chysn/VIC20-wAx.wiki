To search for a specific instruction, use

**/addr mne [operand]**

where addr is a valid 16-bit hexadecimal address, mne is a 6502 mnemonic, and operand is a valid operand.

wAx will search for the instruction, starting at the specified address. Each match will be displayed on the screen.

## Search Range

The range of the search is about 4K. You may stop the search early by pressing the STOP key. You may extend the search by engaging Shift Lock. Disengage Shift Lock to return to the normal search range.

## More Info

Note that your breakpoint will not appear in search results.

Note that this is a disassembly-based _code search from a specified location_, not a byte-by-byte search. This means that if your code is

1800 LDA #$18
1802 JSR $18a9

and your command is

/1800 LDA #$18

Code Search will find the instruction at $1800, but not the one at $1802, even though $1802 contains the byte pattern $a9,$a8.