# Language Basics

This guide covers the fundamental syntax and behavior of the NOVA programming language.

## 1. Statements

NOVA uses semicolons (`;`) to mark the end of statements.

```javascript
let name = "NOVA";
let version = 1;

print(name);
print(version);
```

Blocks of code are enclosed in curly braces (`{ }`).

```javascript
{
    let message = "Hello!";
    print(message);
}
```

## 2. Variables

Variables are declared using the `let` keyword.

```javascript
let name = "NOVA";
let age = 1;
let active = true;
```

Variables are mutable, meaning their values can be changed after declaration.

```javascript
let score = 10;
score = 25;

print(score);
```

Variables can also be declared without an initial value. They will initially contain `null`.

```javascript
let result;
print(result);
```

## 3. Constants

Constants are declared using `const`.

```javascript
const PI = 3.14159;
const language = "NOVA";
```

Unlike variables, constant bindings cannot be reassigned.

```javascript
const number = 10;
// number = 20; // Invalid
```

Note that a constant containing an array or object can still have its internal contents modified.

## 4. Data Types

NOVA supports the following primitive data types:

| Type   | Description        | Example   |
| ------ | ------------------ | --------- |
| int    | Whole numbers      | `42`      |
| float  | Decimal numbers    | `3.14`    |
| string | Text               | `"Hello"` |
| bool   | Boolean values     | `true`    |
| null   | Absence of a value | `null`    |

NOVA is dynamically typed, meaning variables aren't permanently assigned a particular data type.

```javascript
let value = 10;
value = "Hello";
value = true;
```

## 5. Type Conversion

NOVA provides an explicit conversion system through the `convert` namespace.

| Function                  | Description                                  |
| ------------------------- | -------------------------------------------- |
| `convert.toInt(value)`    | Converts a value to an integer.              |
| `convert.toFloat(value)`  | Converts a value to a floating-point number. |
| `convert.toString(value)` | Converts a value to a string.                |

Examples:

```javascript
let number = convert.toInt("42");
let decimal = convert.toFloat("3.14");
let text = convert.toString(100);
```

NOVA does not silently convert incompatible values during arithmetic operations.

## 6. Arithmetic Operators

NOVA supports these arithmetic operators:

| Operator | Operation      |
| -------- | -------------- |
| `+`      | Addition       |
| `-`      | Subtraction    |
| `*`      | Multiplication |
| `/`      | Division       |
| `%`      | Modulo         |

Example:

```javascript
let a = 10;
let b = 3;

print(a + b);
print(a - b);
print(a * b);
print(a / b);
print(a % b);
```

## 7. Comparison Operators

Comparison operators evaluate relationships between values and return a boolean.

| Operator | Meaning               |
| -------- | --------------------- |
| `==`     | Equal                 |
| `!=`     | Not equal             |
| `>`      | Greater than          |
| `<`      | Less than             |
| `>=`     | Greater than or equal |
| `<=`     | Less than or equal    |

Example:

```javascript
let a = 10;
let b = 20;

print(a < b);
print(a == b);
print(a != b);
```

## 8. Logical Operators

NOVA uses word-based logical operators.

| Operator | Operation   |
| -------- | ----------- |
| `and`    | Logical AND |
| `or`     | Logical OR  |
| `not`    | Logical NOT |

Example:

```javascript
let a = true;
let b = false;

print(a and b);
print(a or b);
print(not a);
```

Logical operators support short-circuit evaluation.

## 9. Bitwise Operators

NOVA supports bitwise operations on integer values.

| Operator | Operation   |            |
| -------- | ----------- | ---------- |
| `&`      | Bitwise AND |            |
| \`       | \`          | Bitwise OR |
| `^`      | Bitwise XOR |            |
| `!`      | Bitwise NOT |            |
| `<<`     | Left shift  |            |
| `>>`     | Right shift |            |

Example:

```javascript
let a = 5;
let b = 3;

print(a & b);
print(a | b);
print(a ^ b);
print(a << 1);
print(a >> 1);
```

## 10. Comments

NOVA supports single-line comments using `//`.

```javascript
// This is a comment.

let number = 10; // This entire line is treated as a comment.
```

Any line containing `//` is treated as a comment.

---

**Next:** Control Flow – Learn how to use conditions, loops, and branching in NOVA.
