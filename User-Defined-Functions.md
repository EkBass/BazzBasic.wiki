# User-Defined Functions

Create your own reusable functions with `DEF FN`.

## Basic Syntax

```basic
DEF FN functionName(param1$, param2$, ...)
    ' Function body
    RETURN value
END DEF
```

## Simple Function

```basic
DEF FN double(x$)
    RETURN x$ * 2
END DEF

PRINT FN double(21)    ' Output: 42
PRINT FN double(5)     ' Output: 10
```

## Multiple Parameters

```basic
DEF FN add(a$, b$)
    RETURN a$ + b$
END DEF

DEF FN multiply(a$, b$)
    RETURN a$ * b$
END DEF

PRINT FN add(3, 4)         ' Output: 7
PRINT FN multiply(3, 4)    ' Output: 12
```

## String Functions

```basic
DEF FN greet(name$)
    RETURN "Hello, " + name$ + "!"
END DEF

PRINT FN greet("Alice")    ' Output: Hello, Alice!
```

## Functions with Logic

```basic
DEF FN max(a$, b$)
    IF a$ > b$ THEN
        RETURN a$
    ELSE
        RETURN b$
    END IF
END DEF

DEF FN min(a$, b$)
    IF a$ < b$ THEN
        RETURN a$
    ELSE
        RETURN b$
    END IF
END DEF

PRINT FN max(10, 25)    ' Output: 25
PRINT FN min(10, 25)    ' Output: 10
```

## Recursive Functions

Functions can call themselves:

```basic
DEF FN factorial(n$)
    IF n$ <= 1 THEN
        RETURN 1
    END IF
    RETURN n$ * FN factorial(n$ - 1)
END DEF

PRINT FN factorial(5)    ' Output: 120
PRINT FN factorial(10)   ' Output: 3628800
```

### Fibonacci

```basic
DEF FN fib(n$)
    IF n$ <= 1 THEN
        RETURN n$
    END IF
    RETURN FN fib(n$ - 1) + FN fib(n$ - 2)
END DEF

FOR i$ = 0 TO 10
    PRINT FN fib(i$); " ";
NEXT
' Output: 0 1 1 2 3 5 8 13 21 34 55
```

## Local Scope

Parameters are local to the function. They don't affect global variables:

```basic
LET x$ = 100

DEF FN test(x$)
    x$ = x$ * 2
    RETURN x$
END DEF

PRINT FN test(5)    ' Output: 10
PRINT x$            ' Output: 100 (unchanged)
```

```basic
' Variables declared inside function, neet LET too
' Params, as a$ here are initialized automatically
LET x$ = 100

DEF FN test(a$)
	LET b$ = 2
    a$ = a$ * b$
    RETURN a$
END DEF

PRINT FN test(5)    ' Output: 10
PRINT x$            ' Output: 100 (unchanged)
```

## Labels Inside Functions

Functions can have local labels for GOTO/GOSUB:

```basic
DEF FN countdown(n$)
    [loop]
    IF n$ <= 0 THEN
        RETURN "Done!"
    END IF
    PRINT n$
    n$ = n$ - 1
    GOTO [loop]
END DEF

PRINT FN countdown(5)
```

Output:
```
5
4
3
2
1
Done!
```

## Function Isolation

GOTO and GOSUB inside a function **cannot** jump outside the function:

```basic
[outside_label]
PRINT "Outside"

DEF FN broken(x$)
    GOTO [outside_label]    ' ERROR!
    RETURN x$
END DEF
```

This produces: `GOTO cannot jump outside function: outside_label`

This restriction ensures functions are self-contained and predictable.

## Practical Examples

### Clamp Value

```basic
DEF FN clamp(value$, minVal$, maxVal$)
    IF value$ < minVal$ THEN
        RETURN minVal$
    END IF
    IF value$ > maxVal$ THEN
        RETURN maxVal$
    END IF
    RETURN value$
END DEF

PRINT FN clamp(150, 0, 100)   ' Output: 100
PRINT FN clamp(-50, 0, 100)   ' Output: 0
PRINT FN clamp(50, 0, 100)    ' Output: 50
```

### Distance Formula

```basic
DEF FN distance(x1$, y1$, x2$, y2$)
    LET dx$ = x2$ - x1$
    LET dy$ = y2$ - y1$
    RETURN SQR(dx$ * dx$ + dy$ * dy$)
END DEF

PRINT FN distance(0, 0, 3, 4)   ' Output: 5
```

### String Repeat

```basic
DEF FN repeat(s$, times$)
    LET result$ = ""
    FOR i$ = 1 TO times$
        result$ = result$ + s$
    NEXT
    RETURN result$
END DEF

PRINT FN repeat("*", 10)    ' Output: **********
PRINT FN repeat("ab", 3)    ' Output: ababab
```

### Is Even/Odd

```basic
DEF FN isEven(n$)
    RETURN n$ % 2 = 0
END DEF

DEF FN isOdd(n$)
    RETURN n$ % 2 = 1
END DEF

FOR i$ = 1 TO 5
    IF FN isEven(i$) THEN
        PRINT i$; " is even"
    ELSE
        PRINT i$; " is odd"
    END IF
NEXT
```
