# Modules and Testing

Aleng's modular architecture and its built-in testing library are crucial for developing organized and reliable projects.

## 1. Modularity

Aleng uses the `Import` keyword to load other `.aleng` files or native libraries as modules. The result of the import is a **Map** containing all variables and functions that have been explicitly exposed by the module.

### 1.1. Implicit Export

In a module file, any variable or function defined in the global scope is available to be imported.

**Module Example (`my_module.aleng`):**

```aleng
Fn PublicFunc()
    Print("Hello from the module!")
End
PI = 3.14
```

**Usage Example (`main.aleng`):**

```aleng
# The import result is a Map
MyModule = Import "my_module"

MyModule.PublicFunc() # Calling the exported function
Print("PI is: " + MyModule.PI) # Accessing the exported variable
```

## 2. Testing Library

Aleng includes a standard testing library (`std/test`) that allows developers to write and run unit tests directly in Aleng.

### 2.1. Test Structure

The testing workflow involves importing the `std/test` module, creating a test suite, and adding test functions to that suite.

```aleng
# 1. Import the testing library
Test = Import "std/test"

# 2. Create a test suite
CoreSuite = Test.CreateSuite("My Awesome Feature")

# 3. Define the test function
Fn test_addition()
    # 4. Use assertions
    Test.Assert.Equals(2 + 2, 4, "2+2 should equal 4")
End

# 5. Add the function to the suite
CoreSuite.Add("should perform basic addition", test_addition)

# 6. Run the suite
CoreSuite.Run()
```

### 2.2. Common Assertions

The `Test.Assert` library provides methods to verify code behavior.

| Assertion | Description | Example |
| :--- | :--- | :--- |
| `Test.Assert.Equals(a, b, msg)` | Checks if `a` is equal to `b`. | `Test.Assert.Equals(factorial(5), 120, "Incorrect factorial")` |
| `Test.Assert.IsFalse(val, msg)` | Checks if `val` is `False`. | `Test.Assert.IsFalse(not True, "Should be False")` |
| `Test.Assert.Throws(fn, msg)` | Checks if the function `fn` throws an error. | `Test.Assert.Throws(Fn() 1/0 End, "Division by zero")` |
