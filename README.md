# Exercism C# Track
# Exercism C# Track

My solutions to the [Exercism C# track](https://exercism.org/tracks/csharp) as I move from Python into C# and .NET, with the goal of becoming a software engineer.

Each folder has my solution and Exercism's unit tests (xUnit). To run the tests for an exercise:

```bash
cd <exercise-folder>
dotnet test
```

## Progress

| # | Exercise | Concept | Status |
|---|----------|---------|--------|
| 1 | [Hello World](./hello-world) | Getting started | ✅ |
| 2 | [Lucian's Luscious Lasagna](./lucians-luscious-lasagna) | Basics: classes and methods | ✅ |
| 3 | [Annalyn's Infiltration](./annalyns-infiltration) | Booleans | ✅ |

## What I Learned

### 1. Hello World
- Setting up the .NET SDK and VS Code with C# Dev Kit
- Using the Exercism CLI to download, test and submit exercises
- Running unit tests with `dotnet test` and reading the results
- Fixing a missing xUnit reference (`using Xunit;`) and running tests from the right folder

### 2. Lucian's Luscious Lasagna
- Static typing: every variable has a type, set explicitly (`int`) or inferred (`var`)
- Classes as blueprints and objects as instances created with `new`
- Writing methods with access modifiers (`public`), return types and typed parameters
- Calling one method from another to avoid repeating logic
- Replacing "magic numbers" with named constants (`private const`)
- Why the whole project must compile before any test runs, and using
  `throw new NotImplementedException()` as a placeholder
- Variable scope: parameters exist only inside their own method's `{ }`

### 3. Annalyn's Infiltration
- The `bool` type and boolean operators: `!` (NOT), `&&` (AND), `||` (OR)
- Turning written rules into logical expressions
- Grouping conditions with parentheses, e.g. `(scenarioOne) || (scenarioTwo)`
- Static classes and methods, called on the class name (`QuestLogic.CanSpy(...)`)
  with no `new`
- Debugging failing tests by finding the pattern across failures
  (every failure involved the dog, which pointed to the bug)

## Coming from Python: Key Differences

| Python | C# |
|--------|----|
| Dynamic typing | Static typing, with errors caught at compile time |
| `True` / `False` | `true` / `false` |
| `and` / `or` / `not` | `&&` / `\|\|` / `!` |
| Indentation defines blocks | `{ }` define blocks and `;` ends statements |
| `obj = MyClass()` | `var obj = new MyClass();` |
| `self.method()` | `Method()` (or `this.Method()`) |
| `raise NotImplementedError` | `throw new NotImplementedException();` |
| Functions can stand alone | All methods live inside a class |