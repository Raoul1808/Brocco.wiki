This guide will help you set up your first Brocco game.

## Before you start

If you are not familiar with FNA or XNA, I highly suggest you have a look at [FNA's First Game guide on their wiki](https://github.com/FNA-XNA/FNA/wiki/2b:-FNA-From-Scratch-Tutorial).

## Setting up your project

Create a solution with a .NET 6 console app inside.

There are 2 ways you can use Brocco in your project :
- Build Brocco, then reference Brocco.dll and its dependencies in your project
- Add Brocco to your solution, then reference it and its dependencies.

If you're using git, the method method is highly encouraged, as you can also add Brocco as a submodule.

> Note: Brocco is built against FNA and FontStashSharp on .NET 6. Make sure you reference the right projects! (these should be `FNA.Core.csproj` and `FontStashSharp.FNA.Core`)

## Creating a game loop

Brocco runs its own sealed game loop. You cannot inherit or modify it, but you can add scenes that will run your game code.

To create a new game loop, simply create a new `BroccoGame` instance in your main function.

You can pass a few parameters to the `BroccoGame` instance using a `BroccoGameSettings` object. If not passed, Brocco will create a game loop with default settings.

Once your instance is up, you can run it using the Run method.

> Note: `BroccoGame` inherits directly from XNA's `Game` class, which means it must be disposed properly after your game is done running. Make sure your game runs in a `using` statement, or that you call `Dispose` afterwards.

```csharp
using Brocco;
using Brocco.Basic;
using Microsoft.Xna.Framework;

namespace BroccoGettingStarted;

class Program
{
    public static void Main(string[] args)
    {
        using BroccoGame game = new BroccoGame(new BroccoGameSettings
        {
            ClearColor = Color.CornflowerBlue,
            CanvasSize = new Size(320, 240),
        });

        game.Run();
    }
}
```

## Running the game

Build your game, make sure you've set up FNA's native dependencies, then hit run. You should be greeted with a blank screen

Congratulations, you've successfully created your first working Brocco game!
