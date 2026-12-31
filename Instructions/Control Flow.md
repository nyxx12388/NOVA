# Control Flow

Control flow determines the order in which statements are executed in a NOVA program.

NOVA provides conditional statements, loops, and flow-control keywords to control program execution.

## 1. If Statements

The `if` statement executes a block of code when its condition evaluates to true.

```javascript
let age = 18;

if (age >= 18) {
    print("You are an adult.");
}
```

Conditions are enclosed in parentheses, and their code blocks use curly braces.

## 2. Else Statements

The `else` statement executes when the preceding `if` condition is false.

```javascript
let number = 10;

if (number > 0) {
    print("Positive");
}
else {
    print("Zero or negative");
}
```

## 3. Elif Statements

The `elif` keyword allows additional conditions to be checked when previous conditions fail.

```javascript
let score = 85;

if (score >= 90) {
    print("Grade: A");
}
elif (score >= 80) {
    print("Grade: B");
}
elif (score >= 70) {
    print("Grade: C");
}
else {
    print("Grade: F");
}
```

NOVA checks each condition in order. Once a condition succeeds, the remaining branches are skipped.

## 4. Nested Conditions

Conditional statements can be placed inside other conditional statements.

```javascript
let age = 20;
let hasPermission = true;

if (age >= 18) {
    if (hasPermission) {
        print("Access granted.");
    }
    else {
        print("Permission denied.");
    }
}
else {
    print("You are too young.");
}
```

## 5. While Loops

The `while` loop repeatedly executes a block of code while its condition remains true.

```javascript
let i = 0;

while (i < 5) {
    print(i);
    i = i + 1;
}
```

Output:

```text
0
1
2
3
4
```

The condition is checked before each iteration. If it is initially false, the loop body never executes.

## 6. Break

The `break` keyword immediately exits the innermost loop.

```javascript
let i = 0;

while (i < 10) {
    if (i == 5) {
        break;
    }

    print(i);
    i = i + 1;
}
```

Output:

```text
0
1
2
3
4
```

Execution continues with the first statement after the loop.

## 7. Continue

The `continue` keyword skips the remainder of the current loop iteration and proceeds to the next iteration.

```javascript
let i = 0;

while (i < 5) {
    i = i + 1;

    if (i == 3) {
        continue;
    }

    print(i);
}
```

Output:

```text
1
2
4
5
```

## 8. Infinite Loops

A `while` loop can run indefinitely if its condition never becomes false.

```javascript
while (true) {
    print("Running...");
}
```

You can use `break` to exit an otherwise infinite loop when a particular condition is met.

```javascript
let i = 0;

while (true) {
    if (i >= 5) {
        break;
    }

    print(i);
    i = i + 1;
}
```

## 9. Combining Control Flow

Control-flow statements can be combined to create more complex program behavior.

```javascript
let i = 1;

while (i <= 10) {
    if (i % 2 == 0) {
        print("Even");
    }
    else {
        print("Odd");
    }

    i = i + 1;
}
```

This example uses a loop, conditional statements, and the modulo operator together.

---

**Next:** Functions – Learn how to create reusable code, pass arguments, return values, and use function overloading.
