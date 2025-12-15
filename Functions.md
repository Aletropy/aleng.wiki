# Functions

Functions in Aleng are **first-class citizens**, meaning they can be treated like any other value: stored in variables, passed as arguments, and returned from other functions.

## 1. Function Definition

Functions are defined using the `Fn` keyword, followed by the function name and its parameters in parentheses. The `Return` keyword is used to specify the return value.

```aleng
# Named function
Fn greet(name)
    Return "Hello, " + name + "!"
End

Print(greet("World")) # Output: Hello, World!
```

## 2. Variadic Functions

Aleng supports functions that can accept a variable number of arguments. This is achieved by prefixing the last parameter with the `$` (dollar sign) symbol. This special parameter collects all additional arguments passed to the function into a **List**.

```aleng
Fn sum_all($numbers)
    total = 0
    # The 'For..in' loop iterates over the 'numbers' list
    For num in numbers
        total = total + num
    End
    Return total
End

Print(sum_all(1, 2, 3, 4, 5)) # Output: 15
Print(sum_all()) # Output: 0 (Empty list)
```

## 3. Recursive Functions

Aleng allows for recursive function calls, where a function calls itself. This is fundamental for solving problems that can be divided into smaller subproblems, such as the factorial calculation.

```aleng
Fn factorial(n)
    If n <= 1
        Return 1
    End
    # Recursive call
    Return n * factorial(n - 1)
End

Print(factorial(5)) # Output: 120
```

## 4. Closures

Inner functions in Aleng capture the surrounding environment (variables from the parent scope), allowing for the creation of closures. This is a powerful feature for functional programming.

```aleng
Fn create_adder(x)
    # 'inner' is an inner function that captures the variable 'x'
    Fn inner(y)
        Return x + y
    End
    Return inner
End

# 'add_five' is a closure that "remembers" that x is 5
add_five = create_adder(5)
Print(add_five(3)) # Output: 8.0
```
