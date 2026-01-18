## Loading the code

BazzBasic takes a single filename as a parameter and extracts the code contained there into tokens before executing the program.

## INCLUDE

- Code inherited from another file via INCLUDE is read at the exact point in the file where the INCLUDE is.
- Basically you could say, that the line where INCLUDE was called is replaced by the data from other file.

### test.bas

```basic
INCLUDE "test2.bas"
PRINT a$
```

### test2.bas
```basic
LET a$ = "Foo"
```

### Result
BazzBasic reads these directly as a continuation of each other

```basic
LET a$ = "Foo"
PRINT a$
```