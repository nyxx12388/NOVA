# Functions

Functions allow you to organize reusable pieces of code and perform operations using parameters and return values.

## 1. Function Declaration

Functions are declared using the `fn` keyword.

```javascript
fn greet() {
    print("Hello, World!");
}

greet();
```

A function can be called by writing its name followed by parentheses.

## 2. Parameters and Arguments

Functions can accept parameters, allowing values to be passed into them.

```javascript
fn greet(name) {
    print("Hello, " + name + "!");
}

greet("NOVA");
```

Functions can have multiple parameters.

```javascript
fn add(a, b) {
    print(a + b);
}

add(10, 20);
```

Arguments are assigned to parameters based on their position.

## 3. Return Values

Functions can return values using the `return` keyword.

```javascript
fn add(a, b) {
    return a + b;
}

let result = add(10, 20);
print(result);
```

A function can also use `return` without a value.

```javascript
fn stop() {
    return;
}
```

A bare `return` returns `null`.

## 4. Expression-bodied Functions

NOVA supports a shorter syntax for functions containing a single expression.

```javascript
fn square(x) => x * x;

print(square(5));
```

The expression after `=>` is automatically returned.

## 5. Function Scope

Functions have their own scope. Variables declared inside a function cannot be accessed outside of it.

```javascript
fn example() {
    let message = "Hello!";
    print(message);
}

example();
// message is not accessible here.
```

Functions can access variables from their surrounding scope.

```javascript
let greeting = "Hello";

fn greet(name) {
    print(greeting + ", " + name);
}

greet("NOVA");
```

## 6. Nested Functions

Functions can be declared inside other functions.

```javascript
fn outer() {
    fn inner() {
        print("Inside inner function!");
    }

    inner();
}

outer();
```

Nested functions can access variables from their enclosing function's scope.

## 7. Function Overloading

NOVA supports function overloading based on parameter count.

This means multiple functions can share the same name as long as they have different numbers of parameters.

```javascript
fn greet() {
    print("Hello!");
}

fn greet(name) {
    print("Hello, " + name + "!");
}

greet();
greet("NOVA");
```

NOVA selects the function that matches the number of arguments provided.

Functions with the same name and the same number of parameters cannot be declared as separate overloads.

## 8. Example

The following example combines parameters, return values, and function calls.

```javascript
fn calculateArea(width, height) {
    return width * height;
}

fn displayArea(width, height) {
    let area = calculateArea(width, height);
    print("Area: " + convert.toString(area));
}

displayArea(10, 5);
```

---

**Next:** Arrays and Objects – Learn how to store and organize collections of data in NOVA.
