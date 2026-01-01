# Examples

## Hello World

```basic
PRINT "Hello, World!"
```

## Guessing Game

```basic
REM Number guessing game
LET secret# = INT(RND(100)) + 1
LET guesses$ = 0

PRINT "I'm thinking of a number between 1 and 100"

[guess]
    INPUT "Your guess: ", guess$
    guesses$ = guesses$ + 1
    
    IF guess$ = secret# THEN
        PRINT "Correct! You got it in "; guesses$; " tries!"
        END
    ELSEIF guess$ < secret# THEN
        PRINT "Too low!"
    ELSE
        PRINT "Too high!"
    END IF
    
    GOTO [guess]
```

## Factorial (Recursive)

```basic
DEF FN factorial(n$)
    IF n$ <= 1 THEN
        RETURN 1
    END IF
    RETURN n$ * FN factorial(n$ - 1)
END DEF

FOR i$ = 1 TO 10
    PRINT i$; "! = "; FN factorial(i$)
NEXT
```

## FizzBuzz

```basic
FOR i$ = 1 TO 100
    IF i$ % 15 = 0 THEN
        PRINT "FizzBuzz"
    ELSEIF i$ % 3 = 0 THEN
        PRINT "Fizz"
    ELSEIF i$ % 5 = 0 THEN
        PRINT "Buzz"
    ELSE
        PRINT i$
    END IF
NEXT
```

## Fibonacci Sequence

```basic
DEF FN fib(n$)
    IF n$ <= 1 THEN
        RETURN n$
    END IF
    RETURN FN fib(n$ - 1) + FN fib(n$ - 2)
END DEF

PRINT "Fibonacci sequence:"
FOR i$ = 0 TO 15
    PRINT FN fib(i$); " ";
NEXT
```

## Prime Number Checker

```basic
DEF FN isPrime(n$)
    IF n$ < 2 THEN
        RETURN 0
    END IF
    IF n$ = 2 THEN
        RETURN 1
    END IF
    IF n$ % 2 = 0 THEN
        RETURN 0
    END IF
    
    LET i$ = 3
    WHILE i$ * i$ <= n$
        IF n$ % i$ = 0 THEN
            RETURN 0
        END IF
        i$ = i$ + 2
    WEND
    RETURN 1
END DEF

PRINT "Prime numbers up to 50:"
FOR n$ = 2 TO 50
    IF FN isPrime(n$) THEN
        PRINT n$; " ";
    END IF
NEXT
```

## Simple Calculator

```basic
PRINT "Simple Calculator"
PRINT "================="

[start]
    INPUT "First number: ", a$
    INPUT "Operator (+, -, *, /): ", op$
    INPUT "Second number: ", b$
    
    IF op$ = "+" THEN
        PRINT "Result: "; a$ + b$
    ELSEIF op$ = "-" THEN
        PRINT "Result: "; a$ - b$
    ELSEIF op$ = "*" THEN
        PRINT "Result: "; a$ * b$
    ELSEIF op$ = "/" THEN
        IF b$ = 0 THEN
            PRINT "Error: Division by zero"
        ELSE
            PRINT "Result: "; a$ / b$
        END IF
    ELSE
        PRINT "Unknown operator"
    END IF
    
    INPUT "Continue? (y/n): ", again$
    IF again$ = "y" THEN GOTO [start]
    
PRINT "Goodbye!"
```

## Temperature Converter

```basic
DEF FN celsiusToFahrenheit(c$)
    RETURN c$ * 9 / 5 + 32
END DEF

DEF FN fahrenheitToCelsius(f$)
    RETURN (f$ - 32) * 5 / 9
END DEF

PRINT "Temperature Converter"
PRINT "1. Celsius to Fahrenheit"
PRINT "2. Fahrenheit to Celsius"

INPUT "Choose (1 or 2): ", choice$

IF choice$ = 1 THEN
    INPUT "Enter Celsius: ", temp$
    PRINT temp$; " C = "; FN celsiusToFahrenheit(temp$); " F"
ELSEIF choice$ = 2 THEN
    INPUT "Enter Fahrenheit: ", temp$
    PRINT temp$; " F = "; FN fahrenheitToCelsius(temp$); " C"
ELSE
    PRINT "Invalid choice"
END IF
```

## Array Demo

```basic
REM Demonstrate different array types

' Numeric array
DIM numbers$
FOR i$ = 0 TO 4
    numbers$(i$) = (i$ + 1) * 10
NEXT

PRINT "Numeric array:"
FOR i$ = 0 TO 4
    PRINT "numbers$("; i$; ") = "; numbers$(i$)
NEXT

' Associative array
DIM person$
person$("name") = "Alice"
person$("age") = 30
person$("city") = "Helsinki"

PRINT ""
PRINT "Associative array:"
PRINT "Name: "; person$("name")
PRINT "Age: "; person$("age")
PRINT "City: "; person$("city")

' 2D array
DIM grid$
FOR row$ = 0 TO 2
    FOR col$ = 0 TO 2
        grid$(row$, col$) = row$ * 3 + col$
    NEXT
NEXT

PRINT ""
PRINT "2D array (3x3):"
FOR row$ = 0 TO 2
    FOR col$ = 0 TO 2
        PRINT grid$(row$, col$); " ";
    NEXT
    PRINT ""
NEXT
```

## Simple Menu System

```basic
[menu]
    CLS
    PRINT "=== MAIN MENU ==="
    PRINT ""
    PRINT "1. Say Hello"
    PRINT "2. Roll Dice"
    PRINT "3. Show Date"
    PRINT "4. Exit"
    PRINT ""
    INPUT "Choose: ", choice$
    
    IF choice$ = 1 THEN GOSUB [hello]
    IF choice$ = 2 THEN GOSUB [dice]
    IF choice$ = 3 THEN GOSUB [date]
    IF choice$ = 4 THEN END
    
    GOTO [menu]

[hello]
    PRINT ""
    INPUT "What's your name? ", name$
    PRINT "Hello, "; name$; "!"
    PRINT ""
    INPUT "Press Enter to continue...", dummy$
    RETURN

[dice]
    PRINT ""
    LET roll$ = RND(6) + 1
    PRINT "You rolled: "; roll$
    PRINT ""
    INPUT "Press Enter to continue...", dummy$
    RETURN

[date]
    PRINT ""
    PRINT "Today is a great day for coding!"
    PRINT ""
    INPUT "Press Enter to continue...", dummy$
    RETURN
```

## Keyboard Input Demo

```basic
PRINT "Press arrow keys to move, ESC to exit"
PRINT ""

LET x$ = 10
LET y$ = 5

[loop]
    LOCATE y$, x$
    PRINT "@"
    
    LET k$ = INKEY
    
    IF k$ = KEY_ESC# THEN END
    
    LOCATE y$, x$
    PRINT " "
    
    IF k$ = KEY_UP# THEN
        IF y$ > 1 THEN y$ = y$ - 1
    END IF
    IF k$ = KEY_DOWN# THEN
        IF y$ < 20 THEN y$ = y$ + 1
    END IF
    IF k$ = KEY_LEFT# THEN
        IF x$ > 1 THEN x$ = x$ - 1
    END IF
    IF k$ = KEY_RIGHT# THEN
        IF x$ < 70 THEN x$ = x$ + 1
    END IF
    
    GOTO [loop]
```
