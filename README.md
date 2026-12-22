# BlogPostSamplePro

[简体中文](README.md) | [English](README.en.md)

博客文章配套演示代码仓库，集中存放博客文章中用到的、可直接运行的示例代码。

## 示例列表

| 目录 | 主题 | 说明 |
|:-----|:-----|:-----|
| [DynamicCreate](DynamicCreate/) | C# 动态创建接口实现 | 通过反射发现实现 `IAnimal` 接口的类型，并演示多种动态创建实例、调用方法的方式 |

## DynamicCreate

演示如何在运行时动态创建接口实现类的实例，并调用其方法。

- **目标框架**：.NET 6.0（`net6.0`）
- **依赖**：`Microsoft.Extensions.DependencyInjection` 6.0.0

### 示例类型

| 类型 | 说明 |
|:-----|:-----|
| `IAnimal` | 接口，定义 `Cry()` 方法 |
| `Dog` | 实现 `IAnimal`，**有参构造函数** `Dog(string name)`，输出 `{name}汪汪汪` |
| `Cat` | 实现 `IAnimal`，**无参构造函数**，输出 `喵喵喵` |
| `ICar` / `BMW` | 备用示例类型，相关演示代码在 `Program.cs` 中已注释 |

### 代码演示内容

`Program.cs` 依次输出以下几个部分：

1. **常规写法** —— 直接 `new Dog("旺财")`、`new Cat()` 并调用 `Cry()`。
2. **类型发现** —— 遍历当前 `AppDomain` 所有程序集，找出实现 `IAnimal` 的类型，打印类型名并判断其构造函数是否有参数。
3. **2.1 常规动态创建** —— 使用 `Activator.CreateInstance(type, args)`，有参构造函数传参数，无参构造函数传空数组。
4. **2.2 基于依赖注入的动态创建** —— 先从 `IServiceProvider` 按构造函数参数类型解析依赖，再用 `Activator.CreateInstance` 创建实例。
5. **2.3 使用 `ActivatorUtilities` 创建** —— 调用 `ActivatorUtilities.CreateInstance(serviceProvider, type, params)`，即使类型未在容器中注册也能创建实例。
6. **2.4 通过反射调用接口方法** —— 用 `ActivatorUtilities` 创建实例后，通过 `Type.GetMethod("Cry")` + `MethodInfo.Invoke` 调用方法，不依赖接口强制转换。

### 运行

```bash
dotnet run --project DynamicCreate
```

程序会打印各阶段标题与输出（如 `旺财汪汪汪`、`喵喵喵`、`阿黄汪汪汪` 等），最后等待按键退出（`Console.ReadKey()`）。

## 许可证

本仓库未包含开源许可证文件。
