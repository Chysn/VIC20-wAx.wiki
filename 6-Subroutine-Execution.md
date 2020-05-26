https://youtu.be/Ne2MwGWSfmE

To execute a subroutine, first set your memory conditions with the Memory Editor, and your register conditions with the Register Editor, then execute the subroutine with

**<-addr** 
_Here, <- means the left-pointing arrow on the VIC-20's keyboard_

where **addr** is a valid 16-bit hexadecimal address.

After execution of the subroutine, the BRK trap will be invoked, and the register display will be shown.

To view and/or edit registers before executing a subroutine, enter the left arrow on a line by itself.

**Note:** Using this command will enable wAx's break trapping. If you wish to disable it after execution, press STOP/RESTORE.