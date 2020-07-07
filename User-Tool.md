wAx has a vector to a user-defined tool, which can be called with

```wax
'[parameters]
```

_parameters_ is user-defined, based on the user tool's requirements.

The vector to the user tool is at memory locations $0005 and $0006. When wAx is initialized, this vector is pointed at the wAx installation routine (so entering ' will restart wAx).