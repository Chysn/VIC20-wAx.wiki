https://youtu.be/Ne2MwGWSfmE

To execute a subroutine, first set your memory conditions with the Memory Editor, and your register conditions with the Register Editor, then execute the subroutine with

**<-addr** 
_Here, <- means the left-pointing arrow on the VIC-20's keyboard_

where **addr** is a valid 16-bit hexadecimal address.

After execution of the subroutine, the BRK trap will be invoked, and the register display will be shown.

To view and/or edit registers before executing a subroutine, enter the left arrow on a line by itself.

**Note:** Using this command will enable wAx's break trapping. If you wish to disable it after execution, press STOP/RESTORE.

## Differences Between Subroutine Execution and SYS

Subroutine Execution is designed to behave like you added a breakpoint to the RTS of a subroutine, without having to explicitly set the breakpoint. SYS behaves like SYS.

SYS allows a graceful exit, while Subroutine Execution stops with a BRK and provides information on return from the Register display.

Subroutine Execution forces a BASIC program to stop, while SYS allows a BASIC program to keep going.

SYS saves the post-execution register and processor status values to locations 780-783, where they can be tested after return, while Subroutine Execution displays the register, but leaves those saved register locations intact so that a test may immediately be run again.

Subroutine Execution enables wAx's BRK trapping, while SYS has no impact on the state of the BRK trapping system.

If you're generating unit tests with wAx in BASIC, you'll want to use SYS. If you want to immediately see the register and memory results of a subroutine, you may want to use Subroutine Execution.