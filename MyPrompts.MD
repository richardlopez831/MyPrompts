# Explain C# to a New Student

## How to Use C# to Create Code

Think of C# as a structured way to give instructions to a computer—like writing a recipe, but for software. As a new student, the key is to understand the building blocks and how they fit together.

### 1. Where C# is used
C# is commonly used with the .NET framework. You can build:
- Desktop apps (Windows programs)
- Web apps (websites and APIs)
- Games (especially with Unity)
- Mobile apps

### 2. Basic structure of a C# program
Here's the simplest example:

```csharp
using System;

class Program
{
    static void Main()
    {
        Console.WriteLine("Hello, world!");
    }
}
```

What's happening here:
- `using System;` → lets you use built-in tools
- `class Program` → defines a container for your code
- `Main()` → the starting point of the program
- `Console.WriteLine()` → prints text to the screen

### 3. Variables (storing data)
Variables hold information:

```csharp
int age = 18;
string name = "Alex";
double height = 5.9;
```

- `int` → whole numbers
- `string` → text
- `double` → decimal numbers

### 4. Conditions (making decisions)
Your program can choose what to do:

```csharp
if (age >= 18)
{
    Console.WriteLine("You are an adult.");
}
else
{
    Console.WriteLine("You are a minor.");
}
```

### 5. Loops (repeating actions)
Run code multiple times:

```csharp
for (int i = 0; i < 5; i++)
{
    Console.WriteLine("Count: " + i);
}
```

### 6. Methods (reusable code)
You can create your own functions:

```csharp
static void Greet(string name)
{
    Console.WriteLine("Hello " + name);
}
```

Call it like:

```csharp
Greet("Alex");
```

### 7. Objects and Classes (core concept)
C# is an object-oriented language, meaning you model real-world things:

```csharp
class Person
{
    public string Name;
    public int Age;

    public void SayHello()
    {
        Console.WriteLine("Hi, I'm " + Name);
    }
}
```

Use it like:

```csharp
Person p = new Person();
p.Name = "Alex";
p.SayHello();
```

### 8. How you actually write and run C#
Most beginners use:
- **Visual Studio** (full-featured)
- **Visual Studio Code** (lighter option)

Steps:
1. Install the editor
2. Create a new project
3. Write code
4. Press Run

### 9. How to think like a C# programmer
Instead of just writing code, think in steps:
1. What problem am I solving?
2. What inputs do I need?
3. What should the output be?
4. Break it into small pieces (methods, loops, etc.)

### 10. A simple beginner project idea
Try this:

```csharp
Console.Write("Enter your name: ");
string name = Console.ReadLine();

Console.WriteLine("Hello, " + name);
```

This introduces:
- Input
- Output
- Variables

### Next things to learn
- Lists and arrays
- File handling
- Basic debugging
- Building a small app (calculator, game, etc.)