# BlogPostSamplePro

[简体中文](README.md) | [English](README.en.md)

Companion code repository for blog posts. It collects runnable sample code used in the posts.

## Samples

| Directory | Topic | Description |
|:----------|:------|:------------|
| [DynamicCreate](DynamicCreate/) | Dynamically creating interface implementations in C# | Uses reflection to discover types implementing `IAnimal` and demonstrates several ways to create instances and invoke their methods |

## DynamicCreate

Demonstrates how to dynamically create instances of interface implementations at runtime and invoke their methods.

- **Target framework**: .NET 6.0 (`net6.0`)
- **Dependencies**: `Microsoft.Extensions.DependencyInjection` 6.0.0

### Sample types

| Type | Description |
|:-----|:------------|
| `IAnimal` | Interface defining `Cry()` |
| `Dog` | Implements `IAnimal`, **parameterized constructor** `Dog(string name)`, prints `{name}汪汪汪` |
| `Cat` | Implements `IAnimal`, **parameterless constructor**, prints `喵喵喵` |
| `ICar` / `BMW` | Extra sample types; the code using them is commented out in `Program.cs` |

### What `Program.cs` demonstrates

`Program.cs` prints the following sections in order:

1. **Regular code** — `new Dog("旺财")` and `new Cat()`, then calls `Cry()`.
2. **Type discovery** — scans all assemblies in the current `AppDomain` for types implementing `IAnimal`, prints their names, and checks whether their constructors take parameters.
3. **2.1 Plain dynamic creation** — `Activator.CreateInstance(type, args)`: passes arguments for parameterized constructors and an empty array for parameterless ones.
4. **2.2 DI-based dynamic creation** — resolves each constructor parameter from the `IServiceProvider`, then creates the instance with `Activator.CreateInstance`.
5. **2.3 Creation with `ActivatorUtilities`** — `ActivatorUtilities.CreateInstance(serviceProvider, type, params)`, which can create instances even when the type is not registered in the container.
6. **2.4 Invoking the interface method via reflection** — creates the instance with `ActivatorUtilities`, then calls `Type.GetMethod("Cry")` + `MethodInfo.Invoke` without forcing an interface cast.

### Run

```bash
dotnet run --project DynamicCreate
```

The program prints each section header and its output (e.g. `旺财汪汪汪`, `喵喵喵`, `阿黄汪汪汪`) and waits for a key press (`Console.ReadKey()`) before exiting.

## License

This repository does not include an open-source license file.
