# Getting Started with NOVA

Welcome to NOVA!

This guide will walk you through setting up NOVA and writing your first program.

## 1. Downloading NOVA

Download the NOVA repository from GitHub and extract it to a location of your choice.

Inside the repository, you'll find the following:

- **Nova Sample Project** – A ready-to-use project containing everything needed to run NOVA.
- **Instructions** – Documentation covering NOVA's features and syntax.

## 2. Understanding the Project

The sample project contains the following structure:

```text
Nova Sample Project/
├── AppData/
│   ├── scripts/
│   │   └── main.nova
│   ├── extensions/
│   └── NOVA runtime files
└── App
```

Here's what each component does:

| Component | Purpose |
|---|---|
| AppData | Contains the NOVA runtime and application data. |
| scripts | Stores your NOVA source files. |
| main.nova | The main entry point of your application. |
| extensions | Stores external C# DLL extensions. |
| App | Shortcut used to launch NOVA. |

## 3. Running NOVA

To launch your application:

1. Open the `Nova Sample Project` folder.
2. Double-click the `App` shortcut.
3. NOVA will automatically locate and execute `main.nova`.

Your program's output will appear in the console.

## 4. Writing Your First Program

Open `AppData/scripts/main.nova` in a text editor or code editor. [Nova with VS Code](VSCode.md)

Remove its existing contents and write:

```javascript
print("Hello, World!");
```

Save the file and launch NOVA.

You should see:

```text
Hello, World!
```

Congratulations! You've just run your first NOVA program.

## 5. Creating Variables

NOVA supports variables and constants.

```javascript
let name = "NOVA";
let version = 1;

const language = "Programming Language";

print(name);
print(version);
print(language);
```

- `let` declares a mutable variable.
- `const` declares an immutable binding.

## 6. Creating Functions

Functions allow you to organize and reuse code.

```javascript
fn greet(name) {
    print("Hello, " + name + "!");
}

greet("NOVA");
greet("World");
```

Functions can also return values:

```javascript
fn add(a, b) {
    return a + b;
}

let result = add(10, 20);

print(result);
```

## 7. Learning More

Now that you've run your first program, explore the other documentation files in the `Instructions` folder.

These will cover NOVA's syntax, data types, functions, classes, namespaces, modules, and extensions.

**Happy coding!**
