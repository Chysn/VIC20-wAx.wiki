By default, wAx supports only the 56 original 6502 instructions. The 6502X table extension supports "illegal" opcodes for the 6502.

# Loading 6502X

LOAD "6502X",8,1
SYS40960

# Supported Opcodes

The following opcodes are supported by the 6502X table extension. Don't ask me what they do; they're documented elsewhere. See, for example, https://csdb.dk/release/?id=185341

* $0b ANC #arg
* $2b ANC #arg
* $87 SAX arg
* $97 SAX arg,Y
* $83 SAX (arg,X)
* $8f SAX arg
* $6b ARR #arg
* $4b ASR #arg
* $ab LXA #arg
* $9f SHA arg,Y
* $93 SHA arg
* $cb SBX #arg
* $c7 DCP arg
* $d7 DCP arg,X
* $cf DCP arg
* $df DCP arg,X
* $db DCP arg,Y
* $c3 DCP (arg,X)
* $d3 DCP (arg),Y
* $04 NOP arg
* $14 NOP arg,X
* $34 NOP arg,X
* $44 NOP arg
* $54 NOP arg,X
* $64 NOP arg
* $74 NOP arg,X
* $80 NOP #arg
* $82 NOP #arg
* $89 NOP #arg
* $c2 NOP #arg
* $d4 NOP arg,X
* $e2 NOP #arg
* $f4 NOP arg,X
* $e7 ISC arg
* $f7 ISC arg,X
* $ef ISC arg
* $ff ISC arg,X
* $fb ISC arg,Y
* $e3 ISC (arg,X)
* $f3 ISC (arg),Y
* $bb LAE arg,Y
* $a7 LAX arg
* $b7 LAX arg,Y
* $af LAX arg
* $bf LAX arg,Y
* $a3 LAX (arg,X)
* $b3 LAX (arg),Y
* $1a NOP
* $3a NOP
* $5a NOP
* $7a NOP
* $da NOP
* $fa NOP
* $27 RLA arg
* $37 RLA arg,X
* $2f RLA arg
* $3f RLA arg,X
* $3b RLA arg,Y
* $23 RLA (arg,X)
* $33 RLA (arg),Y
* $67 RRA arg
* $77 RRA arg,X
* $6f RRA arg
* $7f RRA arg,X
* $7b RRA arg,Y
* $63 RRA (arg,X)
* $73 RRA (arg),Y
* $eb SBC #byte
* $07 SLO arg
* $17 SLO arg,X
* $0f SLO arg
* $1f SLO arg,X
* $1b SLO arg,Y
* $03 SLO (arg,X)
* $13 SLO (arg),Y
* $47 SRE arg
* $57 SRE arg,X
* $4f SRE arg
* $5f SRE arg,X
* $5b SRE arg,Y
* $43 SRE (arg,X)
* $53 SRE (arg),Y
* $9e SHX arg,Y
* $9c SHY arg,X
* $0c NOP arg
* $1c NOP arg,X
* $3c NOP arg,X
* $5c NOP arg,X
* $7c NOP arg,X
* $dc NOP arg,X
* $fc NOP arg,X
* $8b ANE #arg
* $9b SHS arg,Y
* $02 HLT