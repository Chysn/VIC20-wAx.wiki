# Starting wAx

LOAD "WAX",8,1

SYS 40960

# Commands

* _.addr_ Disassemble from address
* _@addr mne [operand]_ Assemble at address
* _,addr_ Memory dump from address
* _@addr .nn [nn] [nn] [nn]_ Update memory at address
* _@addr "string"_ Update string at address
* _!addr_ Set breakpoint at address
* _!_ Clear breakpoint, enable BRK trapping
* _;yr [xr] [ac] [pr]_ Set registers
* _<-addr_ Enable BRK trapping, execute subroutine at address, BRK after subroutine
* _<-_ Show register display
* _=addr nn [nn] [nn] [nn]_ Test memory at address, error if mismatch
* _>start end name_ Save memory in range to disk
* _<name_ Load file on disk to memory
* _STOP/RESTORE_ Disable BRK trapping

**Note:** <- means the left-pointing arrow on the VIC-20's keyboard, the one in the upper left-hand corner.