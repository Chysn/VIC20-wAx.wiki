**Video Manual**: https://www.youtube.com/playlist?list=PLC5d4vp670Nu-dw8KbIhtJjpz7Y0RTM89

wAx is a machine language monitor for the Commodore VIC-20. wAx runs as a BASIC extension. This means that wAx's commands, including assembly, can be executed from BASIC's direct mode, or within BASIC programs. wAx is a "somewhat symbolic assembler," offering labels and forward references.

wAx includes the following tools:

1. 6502 Disassembler
1. 6502 Assembler
1. Memory Dump
1. Memory Editor
1. Register Editor
1. Subroutine Execution
1. Breakpoint Manager
1. Assertion Tester
1. Memory Save and Load
1. Search (hex, text, and code)
1. Copy
1. Pattern Fill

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