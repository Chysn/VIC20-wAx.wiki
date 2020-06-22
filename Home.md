**Video Manual**: https://www.youtube.com/playlist?list=PLC5d4vp670Nu-dw8KbIhtJjpz7Y0RTM89

wAx is a machine language monitor for the Commodore VIC-20. wAx runs as a BASIC extension. This means that wAx's commands, including assembly, can be executed from BASIC's direct mode, or seamlessly within BASIC programs.

wAx has most of the usual monitor tools, but has some unique features as well. wAx is a "somewhat symbolic assembler," offering labels and forward references, multi-pass assembly capability, and code relocation. It provides optional built-in support of an extended instruction set in the form of 6502 "illegal" opcodes. It provides for code unit testing with an assertion tester and staging environment selection for multiple BASIC programs in memory.

## Tools

wAx includes the following tools:

1. [6502 Disassembler](https://github.com/Chysn/wAx/wiki/6502-Disassembler)
1. [6502 Assembler](https://github.com/Chysn/wAx/wiki/6502-Assembler)
    * [Labels](https://github.com/Chysn/wAx/wiki/Labels)
    * [Symbol Table Manager](https://github.com/Chysn/wAx/wiki/Symbol-Table-Manager)
    * [Multi-Pass Assembly](https://github.com/Chysn/wAx/wiki/Multi-Pass-Assembly)
    * [Undocumented Instruction Support](https://github.com/Chysn/wAx/wiki/Undocumented-Instruction-Support)
1. [Hex Dump](https://github.com/Chysn/wAx/wiki/Hex-Dump)
1. [Memory Editor](https://github.com/Chysn/wAx/wiki/Memory-Editor)
1. [Register Editor](https://github.com/Chysn/wAx/wiki/Register-Editor)
    * [Register Display](https://github.com/Chysn/wAx/wiki/Register-Display)
1. [Subroutine Execution](https://github.com/Chysn/wAx/wiki/Subroutine-Execution)
1. [Breakpoint Manager](https://github.com/Chysn/wAx/wiki/Breakpoint-Manager)
1. [Assertion Tester](https://github.com/Chysn/wAx/wiki/Assertion-Tester)
1. [Memory Save and Load](https://github.com/Chysn/wAx/wiki/Memory-Save-and-Load)
1. [Search](https://github.com/Chysn/wAx/wiki/Search)
    * [Hex Search](https://github.com/Chysn/wAx/wiki/Search#hex-search)
    * [Text Search](https://github.com/Chysn/wAx/wiki/Search#text-search)
    * [Code Search](https://github.com/Chysn/wAx/wiki/Search#code-search)
1. [Copy](https://github.com/Chysn/wAx/wiki/Copy-and-Fill)
1. [Pattern Fill](https://github.com/Chysn/wAx/wiki/Copy-and-Fill#fill)
1. [Numeric Conversion](https://github.com/Chysn/wAx/wiki/Numeric-Conversion)
1. [Change BASIC Stage](https://github.com/Chysn/wAx/wiki/Change-BASIC-Stage)

## Other Topics

* [wAx Error Messages](https://github.com/Chysn/wAx/wiki/wAx-Error-Messages)
* [wAx Memory Usage](https://github.com/Chysn/wAx/wiki/wAx-Memory-Usage)
* [Quick Reference](https://github.com/Chysn/wAx/wiki/Quick-Reference)

Please see the Wiki page for each tool for specific instructions.

# Starting wAx

## From Cartridge

With your VIC-20 turned off, plug the wAx cartridge in, then power up your VIC. Start wAx with

**SYS 6*4096**

## From Disk or SD Card

Load wAx with

**LOAD "WAX4K",8,1**

When it is loaded, start wAx with

**SYS 6*4096**

_wAx is friendly to your BASIC programs. When you start wAx, it will fix the BASIC pointers that are usually corrupted with LOAD,8,1. You may feel free to load wAx with a BASIC program in memory, but you will need to start it._

# wAx's Mission

wAx is designed to be a debugging aid, when used in conjunction with a cross-assembler, rather than a development environment. It facilitates unit testing via BASIC scripts (for creating ad hoc patches, setting registers and memory, launching subroutine tests).