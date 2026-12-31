# Arrays and Objects

NOVA provides arrays and objects for storing and organizing data.

## 1. Arrays

Arrays are ordered collections of values. They are created using square brackets (`[]`).

```javascript
let numbers = [1, 2, 3, 4, 5];
let names = ["Alex", "Sam", "Jordan"];
let mixed = [10, "Hello", true, null];
```

Arrays can contain values of different data types.

## 2. Accessing Array Elements

Individual elements can be accessed using their index.

```javascript
let numbers = [10, 20, 30];

print(numbers[0]); // 10
print(numbers[1]); // 20
print(numbers[2]); // 30
```

Array indices start at `0`.

## 3. Modifying Arrays

Array elements can be changed by assigning a new value to an index.

```javascript
let numbers = [10, 20, 30];

numbers[1] = 50;

print(numbers[1]); // 50
```

Arrays can also be stored in constants. The constant prevents reassignment of the variable, but does not prevent modifying the array's contents.

```javascript
const numbers = [1, 2, 3];

numbers[0] = 100;
```

## 4. Nested Arrays

Arrays can contain other arrays, allowing data to be organized into multiple dimensions.

```javascript
let matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];

print(matrix[0][1]); // 2
print(matrix[2][0]); // 7
```

## 5. Objects

Objects are collections of named properties. They are created using curly braces (`{}`).

```javascript
let player = {
    name = "Alex",
    health = 100,
    speed = 5.5
};
```

Each property has a name and a value.

## 6. Accessing Object Properties

Object properties can be accessed using dot notation.

```javascript
let player = {
    name = "Alex",
    health = 100
};

print(player.name);
print(player.health);
```

## 7. Modifying Object Properties

Object properties can be modified through assignment.

```javascript
let player = {
    name = "Alex",
    health = 100
};

player.health = 75;
player.name = "Jordan";
```

Objects stored in constants can also have their properties modified.

```javascript
const player = {
    name = "Alex",
    health = 100
};

player.health = 50;
```

## 8. Nested Objects

Objects can contain other objects, allowing related data to be grouped together.

```javascript
let player = {
    name = "Alex",
    stats = {
        health = 100,
        speed = 5
    }
};

print(player.stats.health);
```

Arrays and objects can also be combined.

```javascript
let game = {
    name = "NOVA Adventure",
    players = [
        "Alex",
        "Sam",
        "Jordan"
    ]
};

print(game.players[0]);
```

## 9. Array and Object Length

NOVA provides the built-in `len()` function to retrieve the length of supported collections.

```javascript
let numbers = [10, 20, 30];
let name = "NOVA";

print(len(numbers));
print(len(name));
```

For arrays, `len()` returns the number of elements. For strings, it returns the string length.

## 10. Example

The following example combines arrays and objects to store information about multiple players.

```javascript
let players = [
    {
        name = "Alex",
        score = 100
    },
    {
        name = "Sam",
        score = 150
    },
    {
        name = "Jordan",
        score = 200
    }
];

print(players[0].name);
print(players[1].score);
```

---

**Next:** Classes – Learn how to create custom types, constructors, methods, and inheritance in NOVA.
