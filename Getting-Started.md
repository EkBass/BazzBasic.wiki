# Getting Started

## Running a Program

Save your BASIC code to a `.bas` file and run:

```cmd
bazzbasic.exe myprogram.bas
```

## Your First Program

Create a file called `hello.bas`:

```basic
PRINT "Hello, World!"
```

Run it:

```cmd
bazzbasic.exe hello.bas
```

## Creating a Standalone Executable

Use BazzPack to bundle your program with the interpreter:

```cmd
bazzpack.exe myprogram.bas
```

This creates `myprogram.exe` that runs independently without needing `bazzbasic.exe`.

You can also specify a custom output name:

```cmd
bazzpack.exe myprogram.bas mygame.exe
```

## Program Structure

A BazzBasic program consists of:

1. **Statements** - executed line by line
2. **Labels** - jump targets for GOTO/GOSUB
3. **Functions** - reusable code blocks

```basic
REM This is a comment
' This is also a comment

LET name$ = "BazzBasic"
PRINT "Welcome to "; name$

[main_loop]
    INPUT "Continue? (y/n): ", answer$
    IF answer$ = "y" THEN GOTO [main_loop]

PRINT "Goodbye!"
END
```

## Key Concepts

### Variable Naming

- **Variables** must end with `$`: `name$`, `count$`, `total$`
- **Constants** must end with `#`: `PI#`, `MAX_SIZE#`
- Names are case-insensitive: `Name$` = `NAME$` = `name$`

### Declaration Rules

- Variables must be declared with `LET` before use
- Constants must be declared with `LET` and cannot be changed
- Arrays must be declared with `DIM` before use

```basic
LET counter$ = 0       ' Declare variable
counter$ = counter$ + 1 ' Modify existing variable

LET MAX# = 100         ' Declare constant (immutable)

DIM scores$            ' Declare array
scores$(0) = 95        ' Use array
```

## Next Steps

- [[Variables and Constants]] - Learn about data types
- [[Arrays]] - Work with collections
- [[Control Flow]] - IF, FOR, WHILE statements
- [[Built-in Functions]] - Math and string functions
