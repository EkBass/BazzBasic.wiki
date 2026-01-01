# Error Messages

This page lists all error messages in BazzBasic and how to fix them.

## Variable and Constant Errors

### Variable not declared, use LET first: name$

**Cause:** Trying to assign to a variable that hasn't been declared.

```basic
counter$ = 10    ' ERROR
```

**Fix:** Declare the variable first with LET:

```basic
LET counter$ = 0
counter$ = 10    ' OK
```

---

### Variable name requires $ or # suffix: name

**Cause:** Variable name is missing the required suffix.

```basic
LET counter = 10    ' ERROR
```

**Fix:** Add `$` for variables or `#` for constants:

```basic
LET counter$ = 10   ' OK
LET MAX# = 100      ' OK
```

---

### Constant already defined: name#

**Cause:** Trying to redefine an existing constant.

```basic
LET PI# = 3.14
LET PI# = 3.14159   ' ERROR
```

**Fix:** Constants can only be defined once. Use a different name or remove the duplicate.

---

### Constant requires LET keyword: name#

**Cause:** Trying to modify a constant without LET (which is not allowed anyway).

```basic
LET MAX# = 100
MAX# = 200          ' ERROR
```

**Fix:** Constants cannot be changed. Use a variable instead if you need to modify the value.

---

### Variable name$ not initialized

**Cause:** Reading a variable that was declared but never given a value.

```basic
LET x$
PRINT x$            ' ERROR (x$ has no value)
```

**Fix:** Initialize the variable when declaring:

```basic
LET x$ = 0
PRINT x$            ' OK
```

---

### Constant name# not initialized

**Cause:** Reading a constant that doesn't exist.

```basic
PRINT UNDEFINED#    ' ERROR
```

**Fix:** Declare the constant first or check the spelling.

---

## Array Errors

### Array not declared, use DIM first: name$

**Cause:** Using an array without declaring it.

```basic
scores$(0) = 100    ' ERROR
```

**Fix:** Declare the array with DIM:

```basic
DIM scores$
scores$(0) = 100    ' OK
```

---

### Array name requires $ or # suffix: name

**Cause:** Array name is missing the required suffix.

```basic
DIM scores          ' ERROR
```

**Fix:** Add the suffix:

```basic
DIM scores$         ' OK
```

---

### DIM: Array already declared: name$

**Cause:** Declaring the same array twice.

```basic
DIM items$
DIM items$          ' ERROR
```

**Fix:** Remove the duplicate DIM statement.

---

### Array element name$(key) not initialized

**Cause:** Reading an array element that doesn't exist.

```basic
DIM data$
PRINT data$(0)      ' ERROR (element doesn't exist)
```

**Fix:** Check with HASKEY or initialize the element first:

```basic
DIM data$
IF HASKEY(data$(0)) THEN
    PRINT data$(0)
ELSE
    PRINT "Not set"
END IF
```

---

## Control Flow Errors

### Label not found: labelname

**Cause:** GOTO or GOSUB references a label that doesn't exist.

```basic
GOTO [nonexistent]  ' ERROR
```

**Fix:** Check the label name spelling or create the label:

```basic
GOTO [myLabel]

[myLabel]
PRINT "Here"
```

---

### NEXT without FOR

**Cause:** NEXT statement without a matching FOR.

```basic
NEXT                ' ERROR
```

**Fix:** Ensure every NEXT has a matching FOR:

```basic
FOR i$ = 1 TO 10
    PRINT i$
NEXT                ' OK
```

---

### WEND without WHILE

**Cause:** WEND statement without a matching WHILE.

```basic
WEND                ' ERROR
```

**Fix:** Ensure every WEND has a matching WHILE:

```basic
WHILE condition$
    ' code
WEND                ' OK
```

---

### RETURN without GOSUB

**Cause:** RETURN statement without being inside a GOSUB.

```basic
RETURN              ' ERROR
```

**Fix:** RETURN should only be used after GOSUB:

```basic
GOSUB [sub]
END

[sub]
PRINT "In subroutine"
RETURN              ' OK
```

---

### END DEF missing for function: name

**Cause:** Function definition is not closed.

```basic
DEF FN test(x$)
    RETURN x$ * 2
' Missing END DEF   ' ERROR
```

**Fix:** Add END DEF:

```basic
DEF FN test(x$)
    RETURN x$ * 2
END DEF             ' OK
```

---

### GOTO cannot jump outside function: labelname

**Cause:** GOTO inside a function tries to jump to a label outside the function.

```basic
[outside]
PRINT "Outside"

DEF FN broken(x$)
    GOTO [outside]  ' ERROR
    RETURN x$
END DEF
```

**Fix:** GOTO inside functions can only jump to labels within the same function:

```basic
DEF FN working(x$)
    [inside]
    IF x$ < 10 THEN
        x$ = x$ + 1
        GOTO [inside]   ' OK - label is inside function
    END IF
    RETURN x$
END DEF
```

---

### GOSUB cannot jump outside function: labelname

**Cause:** Same as above, but for GOSUB.

**Fix:** Same solution - keep subroutine labels inside the function.

---

## Math Errors

### Division by zero

**Cause:** Dividing by zero.

```basic
PRINT 10 / 0        ' ERROR
```

**Fix:** Check for zero before dividing:

```basic
IF divisor$ <> 0 THEN
    PRINT 10 / divisor$
ELSE
    PRINT "Cannot divide by zero"
END IF
```

---

### Modulo by zero

**Cause:** Modulo operation with zero.

```basic
PRINT 10 % 0        ' ERROR
```

**Fix:** Same as division - check for zero first.

---

## Input Errors

### INPUT: Variable name requires $ suffix: name

**Cause:** INPUT variable is missing the suffix.

```basic
INPUT "Name: ", name    ' ERROR
```

**Fix:** Add the suffix:

```basic
INPUT "Name: ", name$   ' OK
```

---

### FOR: Variable name requires $ suffix: name

**Cause:** FOR loop variable is missing the suffix.

```basic
FOR i = 1 TO 10     ' ERROR
```

**Fix:** Add the suffix:

```basic
FOR i$ = 1 TO 10    ' OK
```

---

## Function Errors

### FN not supported in this context

**Cause:** Internal error - function call attempted without interpreter context.

**Fix:** This is rare. Ensure you're calling functions correctly:

```basic
DEF FN double(x$)
    RETURN x$ * 2
END DEF

PRINT FN double(5)  ' Correct syntax
```

---

## File Errors

### Error: File not found: filename

**Cause:** The specified .bas file doesn't exist.

```cmd
bazzbasic.exe nonexistent.bas
```

**Fix:** Check the file path and name.

---

## Understanding Error Output

When an error occurs, BazzBasic shows:

```
=== ERROR ===
Line 5: problematic code here
Error message explaining the problem
==============
```

- **Line number** - The source line where the error occurred
- **Code** - The actual line of code that caused the error
- **Message** - Description of what went wrong
