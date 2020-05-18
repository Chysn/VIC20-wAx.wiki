wAx can be configured to trap BRK instructions and display information at the time of the BRK.

# Trapping BRK Instructions

When wAx is first started, it sets the BRK interrupt so that it can trap BRK instructions and show the Register Display.

To reset the VIC-20's default BRK behavior, press STOP/RESTORE.

To re-enable BRK trapping, use the ! wedge command (see "5 Breakpoint Management"). If you enter ! on a line by itself, or if you set a breakpoint with !, BRK trapping will be enabled.

# The Register Display

**` Y: X: A: P: S: PC::`<br/>**
**`;12 34 56 78 71 1808`</br>**

The display, from left to right, shows the Y Register, the X Register, the Accumulator, the Processor Status, the Stack Pointer, and the Program Counter at the time of the BRK.

You may see the register display by entering <- (the left-pointing arrow) on a line by itself and pressing Return (see "7 Subroutine Execute").

You may cursor up to the display line to set the registers and the Processor Status (see "6 Register Setting")