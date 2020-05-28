To copy memory from one location to another requires two steps. First, set the breakpoint to the source of the memory:

**!src**

where _src_ is a valid 16-bit hexadecimal address. And then

**%dest nn**

Where _dest_ is a valid 16-bit hexadecimal address, and _nn_ is a valid 8-bit hexadecimal number.

wAx will copy _nn_ bytes from the _src_ address to the _dest_ address. A successful copy is indicated by a READY prompt.