https://youtu.be/5KokT55P6AQ

To save a block of memory to disk, use this two-step process. Start by setting a breakpoint at the ending address of your block, the address after the last one you want to save:

**>start end name**

where _start_ and _end_ are valid 16-bit hexadecimal addresses, and _name_ is a string of up to 8 characters in length. Spaces will be removed from this name.

The addresses are starting and ending addresses of a memory range. wAx will save the specified memory range to disk, device #8. If you need a different device, you may change the DEVICE constant and re-assemble wAx.

**Note**: that Memory Save will clear your breakpoint before saving.

## Loading

wAx does not have its own Memory Load tool. This is easily done from BASIC. You can load memory to its original location with LOAD "FILE",8,1. If necessary, you can restart wAx with SYS40960 to re-chain the BASIC program in memory.