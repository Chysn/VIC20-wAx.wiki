# Starting wAx

LOAD "WAX",8,1

SYS 40960

# Commands

* _$addr_ Disassemble from address
* _@addr mne [operand]_ Assemble at address
* _&addr_ Memory dump from address
* _:addr nn [nn] [nn] [nn]_ Edit memory at address
* _!addr_ Set breakpoint at address
* _!_ Clear breakpoint, enable BRK trap
* _;yr [xr] [ac] [pr]_ Set registers
* _<-addr_ Execute subroutine at address, enable BRK trap, BRK after subroutine
* _<-_ Show register display
* _STOP/RESTORE_ Disable BRK handler

**Note:** <- means the left-pointing arrow on the VIC-20's keyboard, the one in the upper left-hand corner.