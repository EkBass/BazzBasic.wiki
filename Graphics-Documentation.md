# BazzBasic Graphics Documentation

## Screen Control

### SCREEN - Initialize Graphics Mode

Initialize SDL2 graphics window with specified resolution and title.

```basic
SCREEN mode                      ' Standard BASIC mode
SCREEN 0, width, height         ' Custom resolution
SCREEN 0, width, height, "Title" ' Custom resolution with window title
```

#### Standard BASIC Modes

| Mode | Resolution | Description |
|------|-----------|-------------|
| 0 | 640×400 | Text emulation mode |
| 1 | 320×200 | Low resolution |
| 2 | 640×350 | Medium resolution |
| 7 | 320×200 | VGA low-res |
| 9 | 640×350 | EGA enhanced |
| 12 | 640×480 | VGA standard (recommended) |
| 13 | 320×200 | MCGA mode |

#### Examples

```basic
SCREEN 12                        ' 640×480 VGA mode
SCREEN 0, 800, 600              ' 800×600 custom size
SCREEN 0, 1024, 768, "My Game"  ' 1024×768 with custom title
```

### CLS - Clear Screen

Clear entire screen to background color.

```basic
CLS                  ' Clear screen
COLOR 1, 0          ' Set blue background
CLS                 ' Clear to blue
```

### LOCATE - Position Text Cursor

Move text cursor to specified row and column (1-based).

```basic
LOCATE row, column

LOCATE 10, 20       ' Row 10, Column 20
PRINT "Centered"

LOCATE 1, 1         ' Top-left corner
PRINT "Header"
```

**Note:** In graphics mode, character positions are based on 8×8 pixel font cells.

### COLOR - Set Text Colors

Set foreground (text) and background colors.

```basic
COLOR foreground, background

COLOR 14, 1         ' Yellow text on blue background
PRINT "Warning!"

COLOR 15, 0         ' White on black (default)
```

#### Color Palette (0-15)

| Value | Color | Value | Color |
|-------|-------|-------|-------|
| 0 | Black | 8 | Dark Gray |
| 1 | Blue | 9 | Light Blue |
| 2 | Green | 10 | Light Green |
| 3 | Cyan | 11 | Light Cyan |
| 4 | Red | 12 | Light Red |
| 5 | Magenta | 13 | Light Magenta |
| 6 | Brown | 14 | Yellow |
| 7 | Light Gray | 15 | White |

### SCREENLOCK - Double Buffering Control

Control when graphics are displayed to prevent flickering.

```basic
SCREENLOCK ON       ' Lock screen (start buffering)
SCREENLOCK OFF      ' Unlock and display (present buffer)
SCREENLOCK          ' Same as SCREENLOCK ON
```

**Why use SCREENLOCK?**
Without screen locking, each graphics command immediately updates the display, causing visible flickering during animation. SCREENLOCK buffers all drawing commands and displays them at once.

#### Example - Smooth Animation

```basic
SCREEN 12
DIM angle$
LET angle$ = 0

WHILE INKEY <> 27
    SCREENLOCK ON           ' Start buffering
    
    CLS                     ' Clear
    LET angle$ = angle$ + 5
    
    ' Draw multiple shapes
    LINE (100,100)-(200,200), 15
    CIRCLE (320, 240), 50, 12
    
    SCREENLOCK OFF          ' Display all at once
    SLEEP 16                ' ~60 FPS
WEND
```

## Basic Graphics Primitives

### PSET - Draw Pixel

Draw a single pixel at coordinates (x, y).

```basic
PSET (x, y), color

PSET (100, 100), 15     ' White pixel
PSET (320, 240), 12     ' Red pixel at center
```

### LINE - Draw Lines and Boxes

Draw lines or filled/unfilled rectangles.

```basic
LINE (x1, y1)-(x2, y2), color           ' Line
LINE (x1, y1)-(x2, y2), color, B        ' Box (outline)
LINE (x1, y1)-(x2, y2), color, BF       ' Box Filled
```

#### Examples

```basic
LINE (10, 10)-(100, 50), 15             ' White line
LINE (50, 50)-(150, 150), 12, B         ' Red box outline
LINE (200, 100)-(300, 200), 9, BF       ' Blue filled box
```

### CIRCLE - Draw Circle

Draw circle or filled circle at center point.

```basic
CIRCLE (centerX, centerY), radius, color
CIRCLE (centerX, centerY), radius, color, filled

CIRCLE (320, 240), 50, 14               ' Yellow circle outline
CIRCLE (100, 100), 30, 12, 1            ' Red filled circle
```

### PAINT - Fill Area

Fill an enclosed area with color (flood fill).

```basic
PAINT (x, y), fillColor, borderColor

' Draw and fill a box
LINE (100, 100)-(200, 200), 15, B       ' White border
PAINT (150, 150), 12, 15                ' Fill red inside white border
```

### RGB - Create Color Value

Create custom RGB color (0-255 per channel).

```basic
LET color$ = RGB(red, green, blue)

LET purple$ = RGB(128, 0, 128)
PSET (100, 100), purple$

LET orange$ = RGB(255, 165, 0)
CIRCLE (320, 240), 50, orange$
```

## Shape System (Sprites)

### LOADSHAPE - Create Shape

Create a new shape and return its ID.

```basic
id$ = LOADSHAPE(type$, width, height, color)
```

**Shape types:**
- `"RECTANGLE"` - Rectangle shape
- `"CIRCLE"` - Circle shape  
- `"TRIANGLE"` - Triangle shape

#### Examples

```basic
DIM square$
LET square$ = LOADSHAPE("RECTANGLE", 50, 50, RGB(255, 0, 0))

DIM ball$
LET ball$ = LOADSHAPE("CIRCLE", 40, 40, RGB(0, 255, 0))

DIM arrow$
LET arrow$ = LOADSHAPE("TRIANGLE", 30, 40, RGB(0, 0, 255))
```

### MOVESHAPE - Position Shape

Move shape to absolute screen position.

```basic
MOVESHAPE id$, x, y

MOVESHAPE square$, 320, 240     ' Center of 640×480 screen
MOVESHAPE ball$, 100, 100       ' Top-left area
```

### ROTATESHAPE - Rotate Shape

Rotate shape to specified angle in degrees.

```basic
ROTATESHAPE id$, angle

ROTATESHAPE square$, 45         ' 45 degrees
ROTATESHAPE arrow$, 180         ' Upside down
ROTATESHAPE triangle$, 270      ' 90 degrees counter-clockwise
```

**Note:** Rotation is absolute, not cumulative. To spin continuously:

```basic
DIM angle$
LET angle$ = 0

WHILE 1
    LET angle$ = angle$ + 5
    IF angle$ >= 360 THEN
        LET angle$ = 0
    ENDIF
    ROTATESHAPE square$, angle$
    SLEEP 16
WEND
```

### SCALESHAPE - Scale Shape Size

Scale shape by multiplier (1.0 = original size).

```basic
SCALESHAPE id$, scale

SCALESHAPE ball$, 0.5           ' Half size
SCALESHAPE square$, 2.0         ' Double size
SCALESHAPE triangle$, 1.5       ' 150% size
```

**Pulsing effect:**

```basic
DIM scale$
DIM direction$
LET scale$ = 1
LET direction$ = 0.01

WHILE 1
    LET scale$ = scale$ + direction$
    
    IF scale$ >= 1.5 OR scale$ <= 0.5 THEN
        LET direction$ = direction$ * -1
    ENDIF
    
    SCALESHAPE ball$, scale$
    SLEEP 16
WEND
```

### DRAWSHAPE - Render Shape

Draw shape to screen at current position/rotation/scale.

```basic
DRAWSHAPE id$

SCREENLOCK ON
CLS
DRAWSHAPE square$
DRAWSHAPE ball$
DRAWSHAPE triangle$
SCREENLOCK OFF
```

**Important:** Use with SCREENLOCK for smooth rendering!

### SHOWSHAPE / HIDESHAPE - Toggle Visibility

Show or hide shape without removing it.

```basic
SHOWSHAPE id$
HIDESHAPE id$

HIDESHAPE enemy$                ' Temporarily hide
' ... do something ...
SHOWSHAPE enemy$                ' Show again
```

### REMOVESHAPE - Delete Shape

Permanently remove shape from memory.

```basic
REMOVESHAPE id$

REMOVESHAPE square$             ' Delete and free memory
```

**Note:** Always remove shapes when done to free memory!

## Mouse Input

### MOUSEX / MOUSEY - Mouse Position

Get current mouse coordinates.

```basic
x$ = MOUSEX                     ' X coordinate (0 to screen width)
y$ = MOUSEY                     ' Y coordinate (0 to screen height)

LET x$ = MOUSEX
LET y$ = MOUSEY
PSET (x$, y$), 15               ' Draw at mouse position
```

### MOUSEB - Mouse Buttons

Get mouse button state (bitwise flags).

```basic
buttons$ = MOUSEB

' Button flags:
' 1 = Left button
' 2 = Middle button  
' 4 = Right button
```

**Check specific buttons:**

```basic
LET buttons$ = MOUSEB

IF buttons$ AND 1 THEN
    PRINT "Left button pressed"
ENDIF

IF buttons$ AND 4 THEN
    PRINT "Right button pressed"
ENDIF

IF buttons$ > 0 THEN
    PRINT "Any button pressed"
ENDIF
```

## Complete Examples

### Example 1: Rotating Shapes

```basic
SCREEN 12, 640, 480, "Rotating Shapes Demo"
CLS

REM Create shapes
DIM square$
DIM circle$
DIM triangle$

LET square$ = LOADSHAPE("RECTANGLE", 60, 60, RGB(255, 0, 0))
LET circle$ = LOADSHAPE("CIRCLE", 60, 60, RGB(0, 255, 0))
LET triangle$ = LOADSHAPE("TRIANGLE", 60, 60, RGB(0, 0, 255))

MOVESHAPE square$, 160, 240
MOVESHAPE circle$, 320, 240
MOVESHAPE triangle$, 480, 240

DIM angle$
LET angle$ = 0

WHILE INKEY <> 27
    SCREENLOCK ON
    
    LET angle$ = angle$ + 2
    IF angle$ >= 360 THEN
        LET angle$ = 0
    ENDIF
    
    ROTATESHAPE square$, angle$
    ROTATESHAPE circle$, angle$ * 0.5
    ROTATESHAPE triangle$, angle$ * -1
    
    CLS
    DRAWSHAPE square$
    DRAWSHAPE circle$
    DRAWSHAPE triangle$
    
    COLOR 15, 0
    LOCATE 1, 1
    PRINT "Angle: "; angle$; "   "
    PRINT "Press ESC to exit"
    
    SCREENLOCK OFF
    SLEEP 16
WEND

REMOVESHAPE square$
REMOVESHAPE circle$
REMOVESHAPE triangle$
END
```

### Example 2: Mouse Paint Program

```basic
SCREEN 12, 640, 480, "Paint Program"
CLS

COLOR 15, 0
LOCATE 1, 1
PRINT "Left click to draw, Right click to erase, ESC to exit"

DIM x$
DIM y$
DIM buttons$
DIM color$

WHILE INKEY <> 27
    LET x$ = MOUSEX
    LET y$ = MOUSEY
    LET buttons$ = MOUSEB
    
    IF buttons$ AND 1 THEN
        REM Left button - draw white
        PSET (x$, y$), 15
    ENDIF
    
    IF buttons$ AND 4 THEN
        REM Right button - erase (black)
        PSET (x$, y$), 0
    ENDIF
    
    SLEEP 10
WEND

END
```

### Example 3: Bouncing Ball

```basic
SCREEN 12, 640, 480, "Bouncing Ball"
CLS

DIM ball$
LET ball$ = LOADSHAPE("CIRCLE", 30, 30, RGB(255, 255, 0))

DIM x$
DIM y$
DIM dx$
DIM dy$

LET x$ = 320
LET y$ = 240
LET dx$ = 3
LET dy$ = 2

WHILE INKEY <> 27
    SCREENLOCK ON
    
    REM Update position
    LET x$ = x$ + dx$
    LET y$ = y$ + dy$
    
    REM Bounce off walls
    IF x$ <= 15 OR x$ >= 625 THEN
        LET dx$ = dx$ * -1
    ENDIF
    
    IF y$ <= 15 OR y$ >= 465 THEN
        LET dy$ = dy$ * -1
    ENDIF
    
    REM Draw
    CLS
    MOVESHAPE ball$, x$, y$
    DRAWSHAPE ball$
    
    COLOR 15, 0
    LOCATE 1, 1
    PRINT "Press ESC to exit"
    
    SCREENLOCK OFF
    SLEEP 16
WEND

REMOVESHAPE ball$
END
```

### Example 4: Interactive Buttons

```basic
SCREEN 12, 640, 480, "Button Demo"
CLS

REM Draw button areas
LINE (100, 100)-(250, 150), RGB(100, 100, 200), BF
LINE (100, 200)-(250, 250), RGB(200, 100, 100), BF
LINE (100, 300)-(250, 350), RGB(100, 200, 100), BF

COLOR 15, 0
LOCATE 8, 15
PRINT "Blue Button"
LOCATE 15, 15
PRINT "Red Button"
LOCATE 22, 15
PRINT "Green Button"

DIM x$
DIM y$
DIM buttons$

WHILE INKEY <> 27
    LET x$ = MOUSEX
    LET y$ = MOUSEY
    LET buttons$ = MOUSEB
    
    IF buttons$ AND 1 THEN
        IF x$ >= 100 AND x$ <= 250 THEN
            IF y$ >= 100 AND y$ <= 150 THEN
                COLOR 12, 0
                LOCATE 28, 1
                PRINT "Blue button clicked!  "
            ENDIF
            IF y$ >= 200 AND y$ <= 250 THEN
                COLOR 12, 0
                LOCATE 28, 1
                PRINT "Red button clicked!   "
            ENDIF
            IF y$ >= 300 AND y$ <= 350 THEN
                COLOR 10, 0
                LOCATE 28, 1
                PRINT "Green button clicked! "
            ENDIF
        ENDIF
    ENDIF
    
    SLEEP 10
WEND

END
```

## Performance Tips

1. **Always use SCREENLOCK for animation:**
   ```basic
   WHILE 1
       SCREENLOCK ON
       ' All drawing here
       SCREENLOCK OFF
       SLEEP 16
   WEND
   ```

2. **Clear only what you need:**
   ```basic
   ' Clear only draw area, not text
   COLOR 0, 0
   LINE (0, 50)-(640, 480), 0, BF
   ```

3. **Remove unused shapes:**
   ```basic
   REMOVESHAPE oldShape$  ' Free memory
   ```

4. **Use RGB() once, store value:**
   ```basic
   DIM myColor$
   LET myColor$ = RGB(128, 64, 200)
   ' Use myColor$ multiple times
   ```

5. **Target 60 FPS with SLEEP 16:**
   ```basic
   SLEEP 16  ' ~60 FPS (1000ms / 60 ≈ 16ms)
   ```
