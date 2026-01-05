## Loading the code

BazzBasic takes a single filename as a parameter and extracts the code contained there into tokens before executing the program.

## INCLUDE

- Code inherited from another file via _INCLUDE _is read at the exact point in the file where the _INCLUDE _is.
- Basically you could say, that the line where _INCLUDE _was called is replaced by the data from other file.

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

## User-defined functions

Before code can call a user-created function, it must be loaded from the source code.

### Wrong
Code below causes error: _Error: Line 1: 'ADD' is not a valid variable name (must end with $ or #) or keyword_
```basic
PRINT FN ADD$(1, 2)

DEF FN ADD($a$, b$)
	RETURN a$ + b$
END DEF
```

### Right
Code below is valid
```basic
DEF FN ADD$(a$, b$)
	RETURN a$ + b$
END DEF

PRINT FN ADD$(1, 2)
```

## Tip

If you have several of your own functions, write them in their own file and include them in the code using _INCLUDE _right at the beginning of your program.