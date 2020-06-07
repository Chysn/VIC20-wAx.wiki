## Memory Save

https://youtu.be/kdqou8TXDs0

To save a block of memory to disk, use:

**>start end name**

where _start_ and _end_ are valid 16-bit hexadecimal addresses, and _name_ is a string of up to 8 characters in length, without spaces (spaces will be ignored).

The addresses are starting and ending addresses of a memory range. wAx will save the specified memory range to disk, device #8. If you need a different device, you may change the DEVICE constant and re-assemble wAx.

**Note**: Memory Save will clear your breakpoint before saving.

## Memory Load

To load from memory, use:

**<name**

Where _name_ is a string of up to 8 characters in length, without spaces (spaces will be ignored).

The specified program will be loaded into memory using the program's two-byte header.

**Note**: Memory Load will clear your breakpoint before saving.