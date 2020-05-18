wAx is a set of machine language tools for the Commodore VIC-20. wAx runs as a wedge in the BASIC environment. This means that wAx's commands, including assembly, can be executed from BASIC's direct mode, or within BASIC programs.

wAx includes the following tools:

1. 6502 Disassembler
1. 6502 Assembler
1. Memory Dump
1. Hex Editor
1. Breakpoint Manager
1. Register Editor
1. Subroutine Execution

Please see the Wiki page for each tool for specific instructions.

# Starting wAx

Load wAx with

**LOAD "WAX",8,1**

When it is loaded, start wAx with

**SYS 40960**

_wAx is friendly to your BASIC programs. When you start wAx, it will fix the BASIC pointers that are usually corrupted with LOAD,8,1. You may feel free to load wAx with a BASIC program in memory, but you will need to start it._
