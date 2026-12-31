# Classes

Classes allow you to create custom types that combine data and functionality. They can contain variables, constants, methods, and other class members.

## 1. Class Declaration

Classes are declared using the `class` keyword.

```javascript
class Player {
    let name;
    let health;
}
```

A class acts as a blueprint for creating objects called instances.

## 2. Creating Instances

Instances are created by calling the class name followed by parentheses.

```javascript
class Player {
    let name;
    let health;
}

let player = Player();
```

Each instance has its own independent instance members.

## 3. Constructors

Classes can define a constructor using a method named `init`.

The constructor is automatically called when an instance is created.

```javascript
class Player {
    let name;
    let health;

    fn init(playerName) {
        self.name = playerName;
        self.health = 100;
    }
}

let player = Player("Alex");

print(player.name);
print(player.health);
```

The `self` keyword refers to the current instance.

## 4. Instance Methods

Classes can contain functions that operate on their instances.

```javascript
class Player {
    let health = 100;

    fn takeDamage(amount) {
        self.health = self.health - amount;
    }

    fn displayHealth() {
        print(self.health);
    }
}

let player = Player();

player.takeDamage(25);
player.displayHealth();
```

Instance methods are called using dot notation.

## 5. Instance Members

Instance members belong to individual instances.

Each instance receives its own independent instance members, including nested instances declared as members.

```javascript
class Inventory {
    let items = [];
}

class Player {
    let inventory = Inventory();
}

let player1 = Player();
let player2 = Player();
```

The inventories of `player1` and `player2` are independent.

## 6. Static Members

Static members belong to the class itself rather than individual instances.

They are declared using the `static` keyword.

### Static Variables and Constants

```javascript
class Game {
    static let playerCount = 0;
    static const maxPlayers = 16;
}
```

Static members are accessed through the class name.

```javascript
Game.playerCount = 5;
print(Game.maxPlayers);
```

### Static Methods

Static methods can also be declared inside classes.

```javascript
class MathHelper {
    static fn square(number) {
        return number * number;
    }
}

print(MathHelper.square(5));
```

Static methods are called through the class name rather than an instance.

## 7. Static Classes

NOVA supports static classes, which cannot be instantiated and can only contain static members.

```javascript
static class MathHelper {
    fn square(number) {
        return number * number;
    }

    fn cube(number) {
        return number * number * number;
    }
}
```

Static class members are accessed directly through the class name.

```javascript
print(MathHelper.square(4));
print(MathHelper.cube(3));
```

Static classes cannot be used to create instances.

## 8. Inheritance

NOVA supports inheritance, allowing a class to inherit members from another class.

```javascript
class Animal {
    fn speak() {
        print("Animal sound");
    }
}

class Dog = Animal {
    fn bark() {
        print("Woof!");
    }
}

let dog = Dog();

dog.speak();
dog.bark();
```

The `Dog` class inherits the members of `Animal` while also defining its own members.

## 9. Multiple Inheritance

NOVA supports inheriting from multiple parent classes.

Parent classes are specified inside square brackets.

```javascript
class Walker {
    fn walk() {
        print("Walking");
    }
}

class Swimmer {
    fn swim() {
        print("Swimming");
    }
}

class Person = [Walker, Swimmer] {
    fn introduce() {
        print("Hello!");
    }
}

let person = Person();

person.walk();
person.swim();
person.introduce();
```

A class can inherit functionality from multiple parent classes.

## 10. Example

The following example combines constructors, instance members, methods, and inheritance.

```javascript
class Character {
    let name;
    let health = 100;

    fn init(characterName) {
        self.name = characterName;
    }

    fn takeDamage(amount) {
        self.health = self.health - amount;
    }

    fn display() {
        print(self.name);
        print(self.health);
    }
}

class Warrior = Character {
    let strength = 20;

    fn attack() {
        print(self.name + " attacks!");
    }
}

let warrior = Warrior("Alex");

warrior.takeDamage(25);
warrior.attack();
warrior.display();
```

---

**Next:** Namespaces and Modules – Learn how to organize code into namespaces and import external NOVA files.
