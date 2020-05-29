https://youtu.be/mHl99dp7PH8

To save a block of memory to disk, use the following:

**>adds adde "name"**

where _adds_ and _adde_ are valid 16-bit hexadecimal addresses, and _name_ is a string of up to 8 characters in length, in double quotes.

The addresses are starting and ending addresses of a memory range. wAx will save the specified memory range to disk, device #8. If you need a different device, you may change the DEVICE constant and re-assemble wAx.

**Note**: Using the Memory Save tool will clear your breakpoint.

## Loading

wAx does not have its own Memory Load tool. This is easily done from BASIC. You can load memory to its original location with LOAD "FILE",8,1. If necessary, you can restart wAx with SYS40960 to re-chain the BASIC program in memory.