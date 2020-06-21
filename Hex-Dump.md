https://youtu.be/Xjdx_4wyNC8

To see a hex dump listing, enter

```wax
:[addr]
```

where _addr_ is a valid 16-bit hexadecimal address. If no address is provided, the memory dump will continue at the persistent counter address.

wAx will display memory in hexadecimal bytes, four per line, including a display of the PETSCII characters for a selected range of values. 16 lines of four bytes will be displayed. You can display more by cursoring up and pressing RETURN.

If you hold down Shift while the memory dump is listing, the memory dump will continue to run until you release Shift (or disengage Shift Lock).

The list will immediately stop if you press the Stop key.

You may cursor up to a hex dump line and change one or more of the values, and press Return. wAx will enter the memory editor after this.