# Input and Output

## PRINT Statement

Output text and values to the screen.

### Basic Output

```basic
PRINT "Hello, World!"
PRINT 42
PRINT 3.14159
```

### Multiple Values

Use comma `,` to separate values:

```basic
LET name$ = "Alice"
LET score$ = 100
PRINT "Player:", name$, "Score:", score$
' Output: Player:Alice Score:100
```

Use semicolon `;` for no separator:

```basic
PRINT "X="; 10; " Y="; 20
' Output: X=10 Y=20
```

### Expressions

```basic
PRINT 2 + 2
PRINT "Result: "; 10 * 5
PRINT "Name: "; UCASE$("alice")
```

### Empty Line

```basic
PRINT ""
' or just
PRINT
```

## INPUT Statement

Read user input into a variable.

### Basic Input

```basic
INPUT "Enter your name: ", name$
PRINT "Hello, "; name$
```

### Numeric Input

If the user enters a number, it's stored as a number:

```basic
INPUT "Enter your age: ", age$
PRINT "In 10 years you'll be "; age$ + 10
```

### Default Prompt

If no prompt is given, uses "? ":

```basic
INPUT answer$
' Shows: ?
```

## Keyboard Input (INKEY)

Non-blocking keyboard check. Returns 0 if no key pressed.

### Basic Usage

```basic
[loop]
    LET k$ = INKEY
    IF k$ <> 0 THEN
        PRINT "Key pressed: "; k$
    END IF
    GOTO [loop]
```

### Using Key Constants

```basic
[game_loop]
    LET key$ = INKEY
    
    IF key$ = KEY_ESC# THEN END
    IF key$ = KEY_UP# THEN y$ = y$ - 1
    IF key$ = KEY_DOWN# THEN y$ = y$ + 1
    IF key$ = KEY_LEFT# THEN x$ = x$ - 1
    IF key$ = KEY_RIGHT# THEN x$ = x$ + 1
    IF key$ = KEY_SPACE# THEN GOSUB [fire]
    
    GOTO [game_loop]
```

### Key Code Reference

**Regular keys:** ASCII value (A=65, a=97, Space=32, etc.)

**Special keys:** 256 + scan code

| Constant | Value | Key |
|----------|-------|-----|
| KEY_BACKSPACE# | 8 | Backspace |
| KEY_TAB# | 9 | Tab |
| KEY_ENTER# | 13 | Enter |
| KEY_ESC# | 27 | Escape |
| KEY_SPACE# | 32 | Space |
| KEY_UP# | 328 | Up Arrow |
| KEY_DOWN# | 336 | Down Arrow |
| KEY_LEFT# | 331 | Left Arrow |
| KEY_RIGHT# | 333 | Right Arrow |
| KEY_INSERT# | 338 | Insert |
| KEY_DELETE# | 339 | Delete |
| KEY_HOME# | 327 | Home |
| KEY_END# | 335 | End |
| KEY_PGUP# | 329 | Page Up |
| KEY_PGDN# | 337 | Page Down |
| KEY_F1# - KEY_F12# | 315-324, 389-390 | Function keys |

## Mouse Input

### Mouse Position

```basic
SCREEN 12   ' Graphics mode required

[loop]
    LET mx$ = MOUSEX
    LET my$ = MOUSEY
    LOCATE 1, 1
    PRINT "Mouse: "; mx$; ", "; my$; "   "
    GOTO [loop]
```

### Mouse Buttons

```basic
LET buttons$ = MOUSEB

IF buttons$ AND MOUSE_LEFT# THEN
    PRINT "Left button"
END IF

IF buttons$ AND MOUSE_RIGHT# THEN
    PRINT "Right button"
END IF

IF buttons$ AND MOUSE_MIDDLE# THEN
    PRINT "Middle button"
END IF
```

## Screen Control

### CLS - Clear Screen

```basic
CLS
PRINT "Fresh screen!"
```

### LOCATE - Position Cursor

Move cursor to row, column (1-based):

```basic
LOCATE 10, 20
PRINT "Centered text"

LOCATE 1, 1
PRINT "Top-left corner"
```

### COLOR - Set Colors

Set foreground and background colors:

```basic
COLOR 14, 1     ' Yellow on blue
PRINT "Warning!"

COLOR 7, 0      ' Default (light gray on black)
```

Color values (0-15):
| Value | Color |
|-------|-------|
| 0 | Black |
| 1 | Blue |
| 2 | Green |
| 3 | Cyan |
| 4 | Red |
| 5 | Magenta |
| 6 | Brown |
| 7 | Light Gray |
| 8 | Dark Gray |
| 9 | Light Blue |
| 10 | Light Green |
| 11 | Light Cyan |
| 12 | Light Red |
| 13 | Light Magenta |
| 14 | Yellow |
| 15 | White |

### SCREEN - Set Mode

```basic
SCREEN 0     ' Text mode (default)
SCREEN 12    ' Graphics mode (640x480)
SCREEN 13    ' Graphics mode (320x200)
```

### SLEEP - Pause Execution

```basic
PRINT "Wait for it..."
SLEEP 2000           ' Wait 2 seconds (2000 ms)
PRINT "Done!"

SLEEP                ' Wait for any key press
```

## Practical Example

Interactive menu:

```basic
CLS
COLOR 15, 1
LOCATE 5, 30
PRINT "=== MAIN MENU ==="
COLOR 7, 0

LOCATE 8, 30
PRINT "1. New Game"
LOCATE 9, 30
PRINT "2. Load Game"
LOCATE 10, 30
PRINT "3. Options"
LOCATE 11, 30
PRINT "4. Exit"

LOCATE 14, 30
INPUT "Choose (1-4): ", choice$

IF choice$ = 1 THEN GOTO [new_game]
IF choice$ = 2 THEN GOTO [load_game]
IF choice$ = 3 THEN GOTO [options]
IF choice$ = 4 THEN END
```
