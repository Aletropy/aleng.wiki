# Data Types and Structures

Aleng is a dynamically typed language with a robust set of primitive data types and complex data structures.

## 1. Primitive Types

| Type | Description | Example |
| :--- | :--- | :--- |
| **Number** | Represents all numerical values. Internally, they are treated as floating-point numbers (double). | `pi = 3.14159` <br> `age = 25` |
| **String** | Sequences of characters, used for text. | `message = "Hello, Aleng!"` |
| **Boolean** | Logical values, `True` or `False`. | `is_valid = True` |
| **Function** | First-class functions, treated as values. | `my_function = Fn() Print("Hi") End` |

## 2. Complex Data Structures

### 2.1. Lists

**Lists** are dynamic, ordered, and mutable arrays that can contain values of different types. Element access is done by zero-based indexing.

```aleng
# Creation
items = [1, "apple", True, 3.14]

# Access
Print(items[1]) # Output: apple

# Modification
items[0] = 100

# Built-in functions
Append(items, "new") # Adds an element to the end
Print(items.length) # Property to get the size
```

### 2.2. Maps (Maps/Objects)

**Maps** are collections of key-value pairs, similar to dictionaries or objects. Keys are generally strings.

#### Access and Modification

Property access and modification can be done using **dot notation** or **string indexing**.

```aleng
user = {
    "name": "Sam",
    "status": "active",
    "age": 30
}

# Access by dot notation
Print(user.name) # Output: Sam

# Access by string indexing
Print(user["age"]) # Output: 30

# Modification
user.status = "inactive"
user["new_field"] = "value"
```

#### Nested Structures

Aleng supports nested data structures, allowing for the creation of complex objects.

```aleng
data = {
    "user": {
        "name": "Aleng",
        "permissions": ["read", "write"]
    }
}

# Nested access
Print(data.user.name) # Output: Aleng
Print(data.user.permissions[1]) # Output: write

# Nested assignment
data.user.name = "Aleng v2"
```

#### Maps as Objects with Methods

It is possible to store functions within **Maps** and call them using dot notation, simulating the behavior of methods in Object-Oriented Programming (OOP).

```aleng
Fn get_greeting(person_obj)
    Return "Hello, " + person_obj.name
End

person = {
    "name": "Alex",
    "greet": get_greeting # The function is stored as a value
}

# Call simulating a method
message = person.greet(person)
Print(message) # Output: Hello, Alex
```
