wAx offers two kinds of memory editors: A hex editor that can update up to four values per line, or a text editor that can update up to sixteen characters per line.

## Hex Editor

https://youtu.be/V_3vnSeXgcM

To edit memory locations as hexadecimal values, use

**:addr nn [nn] [nn] [nn]**

Where _addr_ is a valid 16-bit hexadecimal address, and each _nn_ is a valid 8-bit hexadecimal number. You may enter up to four values on each line.

wAx will update the memory at the specified address. If the values were updated in direct mode, wAx will provide a prompt for the next address after the value list. You may enter additional values, or press RETURN. At each prompt, you may choose Hex Editor or Text Editor.

## Text Editor

https://youtu.be/-_hOUeXsGiE

To edit memory locations as a string, use

**:addr "string"**

Where _addr_ is a valid 16-bit hexadecimal address, and _string_ is a PETSCII string, between double quotes.

In direct mode, the string may be up to 16 characters in length. Within a BASIC program, the string may occupy an entire line, limited only by the logical line length.

wAx will update the memory at the specified address. If the string was updated in direct mode, wAx will provide a prompt for the next address after the end of the string. You may enter additional values, or press RETURN. At each prompt, you may choose Hex Editor or Text Editor.