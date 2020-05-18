To set a breakpoint, use

**![addr]**

where _addr_ is a valid 16-bit hexadecimal address. This will set a breakpoint for the specified address. When you enter a breakpoint, wAx will show you the instruction at the specified breakpoint. If the instruction is printed in reverse text, then the breakpoint was successfully set. If the instruction is shown in regular text, then the breakpoint could not be set (either the specified address is already a BRK instruction, or you attempted to set a breakpoint in ROM, which can't be done).

If the breakpoint is encountered during disassembly, it will be shown in reverse text.

When the program encounters a BRK during execution, it will handle the break by showing the register and program counter display. When any BRK is encountered, the breakpoint will be cleared (meaning, your breakpoint will be restored to its original value).

To disable the break handling system, press STOP/RESTORE. This will turn off breakpoint handling, but will not clear your breakpoint. If BRK is encountered with the breakpoint handling system off, the BRK will be handled by whatever BRK routine is set in the BRK vector ($0316/$0317), usually the hardware default $FED2.

Entering **!** on a line by itself clears the breakpoint (and restores the original breakpoint byte), but resets the BRK vector to wAx's breakpoint handler.

**Note**: Successfully updating memory with the Assembler or Hex Editor will clear the breakpoint.