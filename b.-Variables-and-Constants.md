## Variables

Variables store values that can change during program execution. All variable names must end with **`$`**.

### Declaration

**Variables must be declared with `LET` before they can be used**:

```basic
BazzBasic variables are not typed, but work the same way as in JavaScript, for example.

However, variables and constants must be initialized before they are used.

A variable needs the suffix '$'.

A constant needs the suffix '#'

```basic
LET a$, b$, a# = 3.14 ' a$ & b$ just initialized, a# got value 3.14
a$ = "Foo" ' a$ has now value "Foo"
b$ = 123 ' b$ has now value 123
a$ = 321 ' a$ has now value 321

print a$ ' Output: 321
print b$ ' Output: 123
print a# ' Output: 3.14
```

### Multiple Declarations

Declare multiple variables on one line:

```basic
LET a$, b$, c$           ' All initialized to 0
LET x$ = 10, y$ = 20     ' With values
LET name$, count$ = 5    ' name$ = 0, count$ = 5
```


### FOR and INPUT

When a variable is introduced with a `FOR...NEXT` or `INPUT` command, it does not need to be initialized with `LET`:

```basic
REM Ok to use without prior LET
INPUT "What is your name? ", name$

FOR i$ = 1 TO 10
    PRINT i$
NEXT
```

### Assignment

After declaration, you can change the value without `LET`:

```basic
LET counter$ = 0
counter$ = counter$ + 1
counter$ = counter$ + 1
PRINT counter$           ' Output: 2
```

### Data Types

Variables automatically hold either numbers or strings:

```basic
LET num$ = 42            ' Number
LET text$ = "Hello"      ' String
LET mixed$ = "123"       ' String (quoted)
```

## Constants

Constants store values that cannot be changed. All constant names must end with `#`.

### Declaration

```basic
LET PI# = 3.14159
LET MAX_PLAYERS# = 4
LET GAME_TITLE# = "Space Invaders"
```

### Immutability

Constants cannot be modified after declaration:

```basic
LET MAX# = 100
MAX# = 200               ' ERROR: Constant requires LET keyword
LET MAX# = 200           ' ERROR: Constant already defined
```

### Built-in Constants

BazzBasic provides keyboard and mouse constants:

**Keyboard:**
```basic
KEY_UP#, KEY_DOWN#, KEY_LEFT#, KEY_RIGHT#
KEY_ENTER#, KEY_ESC#, KEY_SPACE#
KEY_TAB#, KEY_BACKSPACE#
KEY_F1# through KEY_F12#
KEY_HOME#, KEY_END#, KEY_PGUP#, KEY_PGDN#
KEY_INSERT#, KEY_DELETE#
```

**Mouse:**
```basic
MOUSE_LEFT#    ' Value: 1
MOUSE_RIGHT#   ' Value: 2
MOUSE_MIDDLE#  ' Value: 4
```

**Example:**
```basic
[loop]
    LET key$ = INKEY
    IF key$ = KEY_ESC# THEN END
    IF key$ = KEY_UP# THEN PRINT "Up pressed!"
    GOTO [loop]
```

## Naming Rules

1. Must end with `$` (variable) or `#` (constant)
2. Can contain letters, numbers, and underscores
3. Cannot start with a number
4. Case-insensitive

**Valid names:**
```basic
LET score$
LET player1_name$
LET MAX_VALUE#
LET x$
```

**Invalid names:**
```basic
LET score       ' Missing suffix
LET 1player$    ' Starts with number
```

## Scope

Variables initialized within the main code belong to the same scope.

```basic
IF 1 = 1 THEN
    LET x$ = 10
END IF
PRINT x$                 ' Output: 10 (x$ is still accessible)
```

Variables initialized and modified in user-defined functions do not belong to the same scope.
```basic
LET a$ = 1
LET b$ = 100      ' Global variable
LET C# = "Foo"            ' Global vonstant

DEF FN test$(a$)           ' Parameter a$ is initialized as local
    LET b$ = 2             ' Local b$ (separate from global b$)
    PRINT b$               ' Output: 2
    PRINT C#               ' Output: Foo
    a$ = a$ * b$           ' Uses local a$ (100) and local b$ (2)
    RETURN a$              ' Returns 200
END DEF

PRINT FN test$(b$)         ' Output: 200
PRINT a$                   ' Output: 1
PRINT b$                   ' Output: 100
```