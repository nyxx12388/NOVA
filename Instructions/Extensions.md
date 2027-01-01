# Extensions

NOVA supports external C# DLL extensions, allowing developers to add custom functionality to the language without modifying the NOVA runtime.

Extensions can register namespaces, functions, and constants that can be accessed directly from NOVA scripts.

NOVA also supports extension dependencies, allowing developers to use NuGet packages and other DLL libraries without requiring users to install those dependencies separately.

## 1. Extension Directory

NOVA automatically searches for extensions inside the `extensions` directory located in the application's data directory.

Each extension should have its own folder. This folder contains the main extension DLL and all its required dependencies.

Example:

```text
AppData/
├── NOVA.exe
├── NOVA.dll
├── scripts/
│   └── main.nova
└── extensions/
    ├── MyExtension/
    │   ├── MyExtension.dll
    │   ├── MyExtension.deps.json
    │   └── dependency.dll
    │
    └── AnotherExtension/
        ├── AnotherExtension.dll
        ├── AnotherExtension.deps.json
        └── another-dependency.dll
```

The folder name and main DLL name must match.

For example:

- Folder: `MyExtension`
- Main DLL: `MyExtension.dll`

NOVA uses the extension's dependency information to locate its required libraries.

## 2. Creating an Extension Project

Extensions are written in C# and compiled into DLL files.

The following instructions use Visual Studio.

### Step 1: Create a Class Library

1. Open Visual Studio.
2. Select **Create a new project**.
3. Search for **Class Library**.
4. Select the C# Class Library template.
5. Name your project `MyExtension`.
6. Select .NET 9 as the target framework.
7. Create the project.

Your project should now contain a file named `Class1.cs` and a project file named `MyExtension.csproj`.

### Step 2: Reference NOVA.dll

Your extension needs access to NOVA's extension API.

1. Open Solution Explorer.
2. Right-click **Dependencies** under your extension project.
3. Select **Add Project Reference** or **Add Reference**, depending on your Visual Studio version.
4. Select **Browse**.
5. Locate `NOVA.dll` inside the NOVA application's `AppData` directory.
6. Select `NOVA.dll` and confirm.

Your extension can now access `INovaExtension` and `NovaExtensionContext` through the `NOVA.Extensions` namespace.

### Step 3: Configure dependency copying

Open `MyExtension.csproj` and add the following property inside its existing `PropertyGroup`:

```xml
<CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
```

For example:

```xml
<PropertyGroup>
    <TargetFramework>net9.0</TargetFramework>
    <CopyLocalLockFileAssemblies>true</CopyLocalLockFileAssemblies>
</PropertyGroup>
```

This helps ensure that NuGet dependency assemblies are copied into the extension's output directory.

## 3. Implementing INovaExtension

Every extension must implement the `INovaExtension` interface.

The interface is located in the `NOVA.Extensions` namespace.

Replace the contents of `Class1.cs` with:

```csharp
using NOVA.Extensions;

public class MyExtension : INovaExtension
{
    public string Name => "MyExtension";

    public void Register(NovaExtensionContext context)
    {
        // Register extension functionality here.
    }
}
```

The `Name` property identifies the extension, while `Register` is called by NOVA when the extension is loaded.

The class must be public and have a parameterless constructor.

## 4. Registering an Extension

To make functionality available to NOVA scripts, register a namespace using `RegisterNamespace`.

```csharp
using NOVA.Extensions;

public class MyExtension : INovaExtension
{
    public string Name => "MyExtension";

    public void Register(NovaExtensionContext context)
    {
        context.RegisterNamespace("MyExtension");
    }
}
```

This creates the `MyExtension` namespace in NOVA.

## 5. Registering Functions

Extensions can register functions that NOVA scripts can call.

The `RegisterFunction` method accepts:

- The namespace name.
- The function name.
- A C# function that receives a list of arguments and returns a value.

Example:

```csharp
using NOVA.Extensions;

public class MyExtension : INovaExtension
{
    public string Name => "MyExtension";

    public void Register(NovaExtensionContext context)
    {
        context.RegisterNamespace("MyExtension");

        context.RegisterFunction(
            "MyExtension",
            "greet",
            args =>
            {
                string name = args[0]?.ToString() ?? "World";
                return $"Hello, {name}!";
            }
        );
    }
}
```

The registered function can now be called from NOVA:

```javascript
print(MyExtension.greet("NOVA"));
```

Output:

```text
Hello, NOVA!
```

## 6. Registering Constants

Extensions can also register constants using `RegisterConstant`.

```csharp
using NOVA.Extensions;

public class MyExtension : INovaExtension
{
    public string Name => "MyExtension";

    public void Register(NovaExtensionContext context)
    {
        context.RegisterNamespace("MyExtension");

        context.RegisterConstant(
            "MyExtension",
            "VERSION",
            "1.0.0"
        );
    }
}
```

NOVA scripts can access the constant using:

```javascript
print(MyExtension.VERSION);
```

## 7. Adding NuGet Dependencies

One of the advantages of NOVA's extension system is that extensions can use external NuGet libraries.

For example, suppose you want to use Raylib in your extension.

### Step 1: Install the NuGet package

Open the terminal in your extension project's directory.

Run:

```bash
dotnet add package Raylib-cs --version 8.1.0
```

You can replace `Raylib-cs` with any compatible NuGet package.

You can also install packages through Visual Studio's NuGet Package Manager.

### Step 2: Use the dependency

You can now reference the package from your C# code.

For example:

```csharp
using NOVA.Extensions;
using Raylib_cs;

public class MyExtension : INovaExtension
{
    public string Name => "MyExtension";

    public void Register(NovaExtensionContext context)
    {
        context.RegisterNamespace("MyExtension");

        context.RegisterFunction(
            "MyExtension",
            "initWindow",
            args =>
            {
                Raylib.InitWindow(
                    Convert.ToInt32(args[0]),
                    Convert.ToInt32(args[1]),
                    "NOVA Window"
                );

                return null;
            }
        );
    }
}
```

The extension can now use Raylib's functionality.

## 8. Building and Installing

When your extension is ready, publish it instead of simply building it.

### Step 1: Publish the extension

Open a terminal in your extension project's directory.

Run:

```bash
dotnet publish -c Release -o ./publish
```

This creates a `publish` directory containing the compiled extension and its dependencies.

The output may look like this:

```text
publish/
├── MyExtension.dll
├── MyExtension.deps.json
├── MyExtension.pdb
└── dependency.dll
```

The exact contents depend on which packages your extension uses.

### Step 2: Install the extension

Copy the entire contents of the `publish` directory into a folder inside NOVA's `extensions` directory.

The final structure should look like this:

```text
AppData/
└── extensions/
    └── MyExtension/
        ├── MyExtension.dll
        ├── MyExtension.deps.json
        ├── dependency.dll
        └── other dependencies...
```

Do not copy only the main DLL. The dependency files and `.deps.json` file are important for dependency resolution.

The main DLL must have the same name as its containing folder.

### Step 3: Launch NOVA

Start NOVA normally.

NOVA will discover the extension, load its main DLL, resolve its dependencies, and call its `Register` method.

You do not need to manually import DLL extensions into your NOVA scripts.

## 9. Using Extensions in NOVA

Once an extension is loaded, its registered namespace can be accessed like any other namespace.

For example:

```javascript
print(MyExtension.greet("NOVA"));
print(MyExtension.VERSION);
```

Extensions provide additional functionality while keeping the NOVA language itself separate from the implementation.

## 10. Important Notes

- Extensions must be compiled into DLL files.
- Each extension should have its own folder inside `extensions`.
- The extension folder and main DLL must have matching names.
- Extensions must implement `INovaExtension`.
- Extension projects must reference `NOVA.dll` to access the extension API.
- Extension projects must target a compatible .NET runtime.
- Use `dotnet publish` to prepare extensions for distribution.
- Include the entire publish output, including the `.deps.json` file and dependency DLLs.
- Native dependencies must also be included and available for the target platform.
- Extension functions receive their arguments through `List<object?>`.
- Extension functions return values through `object?`.
- Extension functions cannot be overloaded. Each registered function name must be unique within its namespace.
- Extensions execute C# code inside the NOVA process. Only install extensions from sources you trust.

---

**That's it!** You now know how to create, build, publish, install, and use C# extensions in NOVA, including extensions that depend on external NuGet libraries.
