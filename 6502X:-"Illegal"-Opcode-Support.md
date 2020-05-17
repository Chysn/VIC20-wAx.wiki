By default, wAx supports only the 56 original 6502 instructions. The 6502X table extension supports "illegal" opcodes for the 6502.

# Loading 6502X

LOAD "6502X",8,1
SYS40960

# Supported Opcodes

The following opcodes are supported by the 6502X table extension. Don't ask me what they do; they're documented elsewhere.

 `b ANC #arg`
 `b ANC #arg`
 `7 SAX arg`
 `7 SAX arg,Y`
 `3 SAX (arg,X)`
 `f SAX arg`
 `b ARR #arg`
 `b ASR #arg`
 `$ab LXA #arg`
 `f SHA arg,Y`
 `3 SHA arg`
 `$cb SBX #arg`
 `$c7 DCP arg`
 `$d7 DCP arg,X`
 `$cf DCP arg`
 `$df DCP arg,X`
 `$db DCP arg,Y`
 `$c3 DCP (arg,X)`
 `$d3 DCP (arg),Y`
 `4 NOP arg`
 `4 NOP arg,X`
 `4 NOP arg,X`
 `4 NOP arg`
 `4 NOP arg,X`
 `4 NOP arg`
 `4 NOP arg,X`
 `0 NOP #arg`
 `2 NOP #arg`
 `9 NOP #arg`
 `$c2 NOP #arg`
 `$d4 NOP arg,X`
 `$e2 NOP #arg`
 `$f4 NOP arg,X`
 `$e7 ISC arg`
 `$f7 ISC arg,X`
 `$ef ISC arg`
 `$ff ISC arg,X`
 `$fb ISC arg,Y`
 `$e3 ISC (arg,X)`
 `$f3 ISC (arg),Y`
 `$bb LAE arg,Y`
 `$a7 LAX arg`
 `$b7 LAX arg,Y`
 `$af LAX arg`
 `$bf LAX arg,Y`
 `$a3 LAX (arg,X)`
 `$b3 LAX (arg),Y`
 `a NOP`
 `a NOP`
 `a NOP`
 `a NOP`
 `$da NOP`
 `$fa NOP`
 `7 RLA arg`
 `7 RLA arg,X`
 `f RLA arg`
 `f RLA arg,X`
 `b RLA arg,Y`
 `3 RLA (arg,X)`
 `3 RLA (arg),Y`
 `7 RRA arg`
 `7 RRA arg,X`
 `f RRA arg`
 `f RRA arg,X`
 `b RRA arg,Y`
 `3 RRA (arg,X)`
 `3 RRA (arg),Y`
 `$eb SBC #byte`
 `7 SLO arg`
 `7 SLO arg,X`
 `f SLO arg`
 `f SLO arg,X`
 `b SLO arg,Y`
 `3 SLO (arg,X)`
 `3 SLO (arg),Y`
 `7 SRE arg`
 `7 SRE arg,X`
 `f SRE arg`
 `f SRE arg,X`
 `b SRE arg,Y`
 `3 SRE (arg,X)`
 `3 SRE (arg),Y`
 `e SHX arg,Y`
 `c SHY arg,X`
 `c NOP arg`
 `c NOP arg,X`
 `c NOP arg,X`
 `c NOP arg,X`
 `c NOP arg,X`
 `$dc NOP arg,X`
 `$fc NOP arg,X`
 `b ANE #arg`
 `b SHS arg,Y`
 `2 HLT`