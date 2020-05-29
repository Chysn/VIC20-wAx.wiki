https://youtu.be/mHl99dp7PH8

To save a block of memory to disk, use the following:

**>adds adde "name"**

where _adds_ and _adde_ are valid 16-bit hexadecimal addresses, and _name_ is a string of up to 8 characters in length, in double quotes.

The addresses are starting and ending addresses of a memory range. wAx will save the specified memory range to disk, device #8. If you need a different device, you may change the DEVICE constant and re-assemble wAx.