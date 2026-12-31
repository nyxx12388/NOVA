# Extensions

NOVA supports external C# DLL extensions, allowing developers to add custom functionality to the language without modifying the NOVA runtime.

Extensions can register namespaces, functions, and constants that can be accessed directly from NOVA scripts.

## 1. Extension Directory

NOVA automatically searches for extensions inside the `extensions` directory located in the application's data directory.

The sample project uses the following structure:

```text
Nova Sample Project/
└── AppData/
    ├── NOVA.exe
    ├── NOVA.dll
    ├── scripts/
    │   └── main.nova
    └── extensions/
        └── MyExtension.dll
```

To install an extension, place its compiled `.dll` file inside the `extensions` directory.

NOVA automatically discovers and loads DLL extensions during initialization.

## 2. Creating an Extension Project

Extensions are written in C# and compiled into DLL files.

To create an extension:

1. Open Visual Studio.
2. Create a new **Class Library** project.
3. Select .NET 9 as the target framework.
4. Open the Solution Explorer.
5. Right-click **Dependencies** under your extension project.
6. Select **Add Project Reference** or **Add Reference**, depending on your Visual Studio version.
7. Select **Browse** and locate `NOVA.dll` inside the NOVA application's `AppData` directory.
8. Select `NOVA.dll` and confirm the reference.

Your extension project can now access NOVA's extension API, including `INovaExtension` and `NovaExtensionContext`.

Make sure your extension project targets a compatible .NET runtime.

## 3. Implementing INovaExtension

Every extension must implement the `INovaExtension` interface.

The interface is located in the `NOVA.Extensions` namespace.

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

The `Name` property identifies the extension, while `Register` is used to register its functionality with NOVA.

## 4. Registering an Extension

To create an extension, implement `INovaExtension` in a public class.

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

The `Register` method receives a `NovaExtensionContext`, which provides methods for registering functionality.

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

Constants allow extensions to expose values to NOVA scripts.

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

## 7. Building and Installing

Once your extension is implemented:

1. Build the Class Library project.
2. Locate the compiled `.dll` file.
3. Copy the DLL into NOVA's `extensions` directory.
4. Launch NOVA.

NOVA will automatically discover and load the extension during startup.

You do not need to manually import DLL extensions into your NOVA scripts.

## 8. Using Extensions in NOVA

Once an extension is loaded, its registered namespace can be accessed like any other namespace.

For example:

```javascript
print(MyExtension.greet("NOVA"));
print(MyExtension.VERSION);
```

Extensions can provide additional functionality while keeping the NOVA language itself separate from the implementation.

## 9. Important Notes

- Extensions must be compiled into DLL files.
- Extensions must implement `INovaExtension`.
- Extension projects must reference `NOVA.dll` to access the extension API.
- Extension classes must be publicly accessible and constructible by NOVA's extension loader.
- Extensions are loaded from the application's `extensions` directory.
- Extension functions receive their arguments through `List<object?>`.
- Extension functions return values through `object?`.
- Extension functions cannot be overloaded. Each registered function name must be unique within its namespace.
- Extensions execute C# code inside the NOVA process. Only install extensions from sources you trust.

---

**That's it!** You now know how to create, build, install, and use C# extensions in NOVA.
