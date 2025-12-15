# Basic Syntax and Control Flow

The Aleng language was designed with a **simple and expressive syntax**, aiming for readability and ease of learning. This section details variable declaration and essential control flow structures.

## 1. Variables and Assignment

Variables in Aleng are **dynamically typed** and are declared and initialized using the assignment operator (`=`). It is not necessary to explicitly declare the variable type.

```aleng
# Value assignment
age = 25
name = "Aleng"
is_active = True

# Reassignment is allowed
age = age + 1
```

## 2. Conditional Structures (`If/Else`)

Aleng uses the `If/Else` structure for conditional code execution. The structure is delimited by the keywords `If`, `Else` (optional), and `End`.

```aleng
Fn check_age(age)
    If age >= 18
        Print("You are an adult.")
    Else If age >= 13
        Print("You are a teenager.")
    Else
        Print("You are a child.")
    End
End
```

## 3. Repetition Structures (Loops)

Aleng supports two main types of loops: `For` and `While`.

### 3.1. Numeric `For` Loop

The numeric `For` loop iterates over an inclusive range of numbers. The step (`step`) is optional and defaults to `1`.

**Syntax:** `For <variable> = <start> .. <end> [step <step_value>]`

| Example | Description |
| :--- | :--- |
| `For i = 1 .. 5` | Iterates from 1 to 5 (inclusive), with a step of 1. |
| `For i = 10 .. 0 step -2` | Iterates from 10 to 0, decrementing by 2 each step. |

```aleng
sum = 0
For i = 1 .. 5
    sum = sum + i
End
Print("Sum from 1 to 5: " + sum) # Output: 15
```

### 3.2. `For..in` Loop for Collections

To iterate over elements of collections like **Lists** or **Maps**, the `For..in` syntax is used.

**Syntax:** `For <element> in <collection>`

```aleng
fruits = ["apple", "banana", "cherry"]
For fruit in fruits
    Print("I like " + fruit)
End
```

### 3.3. `While` Loop

The `While` loop repeatedly executes a block of code as long as a specified condition is true.

```aleng
counter = 0
While counter < 3
    Print("Iteration: " + counter)
    counter = counter + 1
End
```
