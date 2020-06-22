### Disassemble from Address

```wax
.addr ; Official 6502 instructions
,addr ; Plus Undocumented instructions
```
### Assemble at Address

```wax
@addr mne [operand]
@addr "string"
@addr:nn [nn] [nn] [nn]
@addr%bbbbbbbb
```

### Memory Dump

```wax
:addr ; Hex
%addr ; Binary
```

### Breakpoint Management

```wax
!addr        ; Set breakpoint, enable BRK trapping
!            ; Clear breakpoint, enable BRK trapping
Stop/Restore ; Disable BRK trapping
```

### Register Management

```wax
<-    ; Left-arrow, display registers
;yr [xr] [ac] [pr]
```

### Execute Subroutine

```wax
<-addr ; Left-arrow
````
**Note** <- means the left-pointing arrow on the VIC-20's keyboard, the one in the upper left-hand corner. 

### Memory Save/Load

```wax
>start end ["filename"] ; Save
<["filename"]           ; Load
```

### Copy and Pattern Fill

```wax
&start end target ; Copy
@start "pattern"  ; Pattern Fill
&start end *      ; ,,
```

### Search

```wax
/addr:nn [nn] [nn] [nn] [nn] [nn] [nn] [nn]
/addr "string" ; Up to 16 characters
/addr mne [operand]
```

### Symbol Management

```wax
*addr ; Set persistent counter
*     ; Show symbol table
*-    ; Clear symbol table
```

### Basic Stage

```wax
^start-page [end-page] [NEW]  ; Set stage address
^                             ; Show stage address
```

**Note** ^ means the up-pointing arrow on the VIC-20's keyboard.