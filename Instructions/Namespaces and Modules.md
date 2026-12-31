# Namespaces and Modules

Namespaces and modules allow you to organize NOVA code into separate sections and files. They help prevent naming conflicts and make larger projects easier to maintain.

## 1. Declaring a Namespace

Namespaces are declared using the `namespace` keyword.

```javascript
namespace Math {
    const PI = 3.14159;

    fn square(number) {
        return number * number;
    }
}
```

Namespaces can contain:

- Constants
- Functions
- Classes
- Other namespaces

Mutable variables and arbitrary statements cannot be declared directly inside a namespace.

## 2. Accessing Namespace Members

Namespace members can be accessed using dot notation.

```javascript
namespace Math {
    const PI = 3.14159;

    fn square(number) {
        return number * number;
    }
}

print(Math.PI);
print(Math.square(5));
```

The namespace name acts as the starting point for accessing its members.

## 3. Nested Namespaces

Namespaces can contain other namespaces.

```javascript
namespace Math {
    namespace Binary {
        const ZERO = 0;
        const ONE = 1;
    }
}
```

Members of nested namespaces are accessed through their full namespace path.

```javascript
print(Math.Binary.ZERO);
print(Math.Binary.ONE);
```

NOVA also supports declaring nested namespaces using dotted names.

```javascript
namespace Math.Binary {
    const ZERO = 0;
    const ONE = 1;
}
```

## 4. Importing Namespaces

The `import` keyword allows you to import namespaces into the current scope.

```javascript
namespace Math {
    const PI = 3.14159;

    fn square(number) {
        return number * number;
    }
}

import Math;

print(PI);
print(square(5));
```

After importing a namespace, its directly declared members can be accessed without writing the namespace name.

## 5. Importing Nested Namespaces

Importing a namespace does not automatically import its child namespaces.

```javascript
namespace Math {
    namespace Binary {
        const ZERO = 0;
    }
}

import Math.Binary;

print(ZERO);
```

You can also import a nested namespace using its full path.

## 6. Importing All Members

NOVA supports importing all members recursively using `.*`.

```javascript
namespace Math {
    const PI = 3.14159;

    namespace Binary {
        const ZERO = 0;
        const ONE = 1;
    }
}

import Math.*;

print(PI);
print(ZERO);
print(ONE);
```

Unlike a regular namespace import, `.*` also imports members from nested namespaces.

## 7. Modules

Modules allow NOVA code to be separated into multiple `.nova` files.

A module can contain namespaces, functions, classes, and constants that can be imported by other files.

For example, consider this project structure:

```text
Project/
├── main.nova
└── Math/
    └── Math.nova
```

Inside `Math/Math.nova`:

```javascript
namespace Math {
    const PI = 3.14159;

    fn square(number) {
        return number * number;
    }
}
```

Inside `main.nova`:

```javascript
import Math;

print(Math.PI);
print(Math.square(5));
```

The module loader locates and loads the required module when it is imported.

## 8. Module Loading

NOVA automatically loads imported `.nova` modules.

Loaded modules are cached, meaning the same module is not repeatedly loaded and executed every time it is imported.

Module paths are resolved relative to the main source file's directory.

## 9. Example

The following example demonstrates how a project can separate its functionality into multiple modules.

Project structure:

```text
Project/
├── main.nova
├── Math/
│   └── Math.nova
└── Game/
    └── Player.nova
```

Inside `Math/Math.nova`:

```javascript
namespace Math {
    fn square(number) {
        return number * number;
    }
}
```

Inside `Game/Player.nova`:

```javascript
namespace Game {
    class Player {
        let name;

        fn init(playerName) {
            self.name = playerName;
        }
    }
}
```

Inside `main.nova`:

```javascript
import Math;
import Game;

let player = Game.Player("Alex");

print(player.name);
print(Math.square(5));
```

This keeps different parts of a project organized while allowing them to work together.

---

**Next:** Built-in Libraries – Explore the functionality included with NOVA, including Math, String, Array, System, and conversion utilities.
