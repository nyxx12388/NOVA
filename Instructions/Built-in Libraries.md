# Built-in Libraries

NOVA includes several built-in functions and namespaces that provide commonly used functionality. These libraries are available without installing additional extensions.

## 1. Global Built-in Functions

NOVA provides several functions that can be called directly without importing a namespace.

| Function | Description |
|---|---|
| `print(value)` | Outputs a value to the console. |
| `input()` | Reads input from the user. |
| `type(value)` | Returns the type of a value. |
| `len(value)` | Returns the length of a supported value. |
| `assert(condition)` | Checks whether a condition is true. |
| `isNull(value)` | Checks whether a value is `null`. |

Example:

```javascript
let name = input();

print("Hello, " + name);
print(type(name));
print(len(name));

assert(isNull(null));
```

## 2. Type Conversion

NOVA provides the `convert` namespace for explicitly converting between supported data types.

| Function | Description |
|---|---|
| `convert.toInt(value)` | Converts a value to an integer. |
| `convert.toFloat(value)` | Converts a value to a floating-point number. |
| `convert.toString(value)` | Converts a value to a string. |

Example:

```javascript
let number = convert.toInt("42");
let decimal = convert.toFloat("3.14");
let text = convert.toString(100);

print(number);
print(decimal);
print(text);
```

NOVA uses explicit conversions rather than silently converting incompatible values during operations.

## 3. Math

The `Math` namespace provides mathematical functionality.

It can be used to organize and access mathematical operations without having to implement them yourself.

```javascript
// Mathematical functionality is accessed through Math.
```

## 4. String

The `String` namespace provides functionality related to working with text.

It is intended to make common string operations easier to perform.

## 5. Array

The `Array` namespace provides functionality related to working with arrays and their contents.

It complements NOVA's built-in array syntax and indexing.

## 6. System

The `System` namespace contains functionality for interacting with system-level features.

It includes several subnamespaces.

### Random

`System.Random` provides random number functionality.

### Time

`System.Time` provides time-related functionality.

### File

`System.File` provides file-related functionality.

### JSON

`System.JSON` provides functionality for working with JSON data.

### HTTPS

`System.HTTPS` provides functionality for making HTTPS requests.

These libraries allow NOVA programs to interact with functionality beyond basic language operations.

## 7. Using Built-in Libraries

Built-in namespaces can be accessed through their namespace names.

For example:

```javascript
let number = convert.toInt("25");

print(number);
```

You can also use namespace imports when appropriate.

```javascript
import Math;
```

See the [Namespaces and Modules](Namespaces%20and%20Modules.md) guide for more information about importing namespaces.

## 8. Built-ins and Extensions

Built-in libraries are included with NOVA, while extensions allow developers to add additional functionality through external DLL files.

This makes it possible to expand NOVA without modifying the language runtime itself.

See the Extensions guide for more information.

---

**Next:** Extensions – Learn how to add external functionality to NOVA using C# DLL extensions.
