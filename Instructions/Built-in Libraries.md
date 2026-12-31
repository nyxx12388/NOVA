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
Members are
```javascript
Math.PI
Math.E
Math.abs(value)
Math.floor(value)
Math.ceil(value)
Math.round(value)
Math.sqrt(value)
Math.pow(base, exponent)
Math.min(a,b)
Math.max(a,b)
```

## 4. String

`String` provides functionality related to working with text.

It is intended to make common string operations easier to perform.

| Function | Description |
|---|---|
| `String.upper()` | Returns string in all uppercase letters. |
| `String.lower()` | Returns string in all lowercase letters. |
| `String.trim()` | Removes leading and trailing whitespace from the string. |
| `String.split(value)` | Splits the string into an array of strings split by char/string value |
| `String.contains(value)` | Checks if a string contains value |

## 5. Array

`Array` provides functionality related to working with arrays and their contents.

It complements NOVA's built-in array syntax and indexing.

| Function | Description |
|---|---|
| `Array.push(value)` | Adds value to the end of the array |
| `Array.pop()` | Removes from the end of the array |
| `Array.contains(value)` | Check if the array contains value |
| `Array.indexOf(value)` | Finds the index of value in the array |
| `Array.clear()` | Empties the array |

## 6. System

The `System` namespace contains functionality for interacting with system-level features.

It includes several subnamespaces.

### Random

`System.Random` provides random number functionality.
Members are
```javascript
System.Random.nextInt(?min, ?max)
System.Random.nextFloat(?min, ?max)
System.Random.seed(value)
```

### Time

`System.Time` provides time-related functionality.
Members are
```javascript
System.Time.now
System.Time.utcNow
```

### File

`System.File` provides file-related functionality.
Members are
```javascript
System.File.read(path)
System.File.write(path, content)
System.File.exists(path)
System.File.delete(path)
```

### JSON

`System.JSON` provides functionality for working with JSON data.
Members are
```javascript
System.JSON.parse(content)
System.stringifiy(json)
```

### HTTPS

`System.HTTPS` provides functionality for making HTTPS requests.

These libraries allow NOVA programs to interact with functionality beyond basic language operations.
Members are
```javascript
System.HTTPS.get(url,?header)
System.HTTPS.delete(url,?header)
System.HTTPS.post(url,?header)
System.HTTPS.put(url,?header)
System.HTTPS.patch(url,?header)
```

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
