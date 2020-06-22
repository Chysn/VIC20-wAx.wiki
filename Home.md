**Video Manual**: https://www.youtube.com/playlist?list=PLC5d4vp670Nu-dw8KbIhtJjpz7Y0RTM89

wAx is a machine language monitor for the Commodore VIC-20. wAx runs as a BASIC extension. This means that wAx's commands, including assembly, can be executed from BASIC's direct mode, or within BASIC programs. wAx is a "somewhat symbolic assembler," offering labels and forward references.

## Tools

wAx includes the following tools:

*. [6502 Disassembler](https://github.com/Chysn/wAx/wiki/6502-Disassembler)
*. [6502 Assembler](https://github.com/Chysn/wAx/wiki/6502-Assembler)
> * [Labels](https://github.com/Chysn/wAx/wiki/Labels)
> * [Symbol Table Manager](https://github.com/Chysn/wAx/wiki/Symbol-Table-Manager)
> * [Multi-Pass Assembly](https://github.com/Chysn/wAx/wiki/Multi-Pass-Assembly)
> * [Undocumented Instruction Support](https://github.com/Chysn/wAx/wiki/Undocumented-Instruction-Support)
*. [Hex Dump](https://github.com/Chysn/wAx/wiki/Hex-Dump)
*. [Memory Editor](https://github.com/Chysn/wAx/wiki/Memory-Editor)
*. [Register Editor](https://github.com/Chysn/wAx/wiki/Register-Editor)
*. [Subroutine Execution](https://github.com/Chysn/wAx/wiki/Subroutine-Execution)
*. [Breakpoint Manager](https://github.com/Chysn/wAx/wiki/Breakpoint-Manager)
*. [Assertion Tester](https://github.com/Chysn/wAx/wiki/Assertion-Tester)
*. [Memory Save and Load](https://github.com/Chysn/wAx/wiki/Memory-Save-and-Load)
*. [Search (hex, text, and code)](https://github.com/Chysn/wAx/wiki/Search)
*. [Copy](https://github.com/Chysn/wAx/wiki/Copy-and-Fill)
*. [Pattern Fill](https://github.com/Chysn/wAx/wiki/Copy-and-Fill#fill)
*. [Numeric Conversion](https://github.com/Chysn/wAx/wiki/Numeric-Conversion)
*. [Change BASIC Stage](https://github.com/Chysn/wAx/wiki/Change-BASIC-Stage)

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