https://youtu.be/iEhsFkVlP38

## Set a Breakpoint

To set the breakpoint, use

**![addr]**

where _addr_ is a valid 16-bit hexadecimal address. This will set the breakpoint at the specified address. wAx will update the display to show you the instruction at the specified breakpoint. If the breakpoint set was successful, the instruction will be in reverse text. If the instruction is in regular text, it means you attempted to set a breakpoint in ROM, which cannot be done.

If your breakpoint is shown during disassembly, it will be in reverse text to remind you where the breakpoint is.

When the program encounters a BRK during execution, if the BRK trapping system is enabled, wAx will handle the break by showing the register and program counter display.

## Clearing the Breakpoint

To clear the breakpoint, use

**!**

where _addr_ is a valid 16-bit hexadecimal address. Entering **!** on a line by itself clears the breakpoint (and restores the original breakpoint byte), but enables BRK trapping.

## Disable Breakpoint Trapping

To disable the BRK trapping system, press STOP/RESTORE. This will turn off breakpoint trapping, but will not clear your breakpoint. If BRK is encountered with the breakpoint trapping system off, the BRK will be handled by whatever BRK routine is set in the BRK vector ($0316/$0317), usually the hardware default $FED2. In this case, your breakpoint will remain in place.

## Additional Information

**Note**: Successfully updating memory with the Assembler or Hex Editor will clear the breakpoint.

**Note**: If you save a section of memory, make sure to clear the breakpoint first, or your saved code will include a BRK instruction at the breakpoint. You can clear the breakpoint quickly by entering **!** on a line by itself.