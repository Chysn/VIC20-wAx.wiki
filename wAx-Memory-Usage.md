wAx uses the following memory locations:

## Persistent Counter: $0003-$0004

$0003 and $0004 will be overwritten by most wAx operations, to store the potential address of the next instruction or list operation. You can usually overwrite this within programs, as the persistent address is usually set explicitly just before implicit use.

## Zeropage Workspace: $00a3-$00b2

wAx uses this space during the course of all operations, but restores it after the operation has completed. So you can use this space in your own programs (usually) without affecting wAx, and (usually) without wAx affecting your programs.

## Temporary Workspace: $0230-$0255

wAx uses this space when a wAx command is issued. Otherwise, this space is used by BASIC as the input buffer. Since wAx commands are always one line or less, wAx can divide this buffer space up for temporary use for its own input buffer, output buffer, and safekeeping of the zeropage workspace ($00a3-$00b2).

## Breakpoint Storage: $0256-$0258

wAx stores its breakpoint information here. You can overwrite this if you enter a line of 84 or more characters. So avoid super-long BASIC lines while using the breakpoint features.

## Symbol Table: $02a2-$02ff

wAx stores its symbol table (comprised of label names, label addresses, and unresolved forward reference data) here. If you do not use wAx's "somewhat symbolic" features (labels in your code, symbol table initialization with *-), then wAx will leave this range untouched.