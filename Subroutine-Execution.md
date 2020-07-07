https://youtu.be/OpsAa4LsbCs

To execute a subroutine, first set your memory conditions with the Memory Editor, and your register conditions with the Register Editor, then execute the subroutine with

```wax
<-addr
```

_Here, <- means the left-pointing arrow on the VIC-20's keyboard_

where _addr_ is a valid 16-bit hexadecimal address.

Upon return from the subroutine (RTS), the BRK trap will be invoked, and the register display will be shown.

To view and/or edit registers before executing a subroutine, enter the left arrow on a line by itself.

To continue code execution two bytes after the last BRK, enter <- on a line by itself;

```wax
<-
```

**Note:** Using <- will enable wAx's break trapping. If you wish to disable it after execution, press STOP/RESTORE.

## Differences Between <- and SYS

**<-** is designed to behave like you added a breakpoint to the RTS of a subroutine, without having to explicitly set the breakpoint. SYS behaves like SYS.

SYS allows a graceful exit, while **<-** stops with a BRK and provides information on return from the Register display.

**<-** forces a BASIC program to stop, while SYS allows a BASIC program to keep going.

SYS saves the post-execution register and processor status values to locations 780-783, where they can be tested after return, while **<-** displays the register, but leaves those saved register locations intact so that a test may immediately be run again.

**<-** enables wAx's BRK trapping, while SYS has no impact on the state of the BRK trapping system.

If you're generating unit tests with wAx in BASIC, you'll want to use SYS. If you want to immediately see the register and memory results of a subroutine, you may want to use **<-**.

SYS takes a decimal literal or variable address, while **<-** takes a hexadecimal address literal.