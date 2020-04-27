## Prerequisites
Creating an Exdilin mod isn't complex **IF YOU KNOW C#**. If you don't know C# you must first learn it, we're quarantined, it's the perfect time to do so.

## On Mono IDE
### Create Solution
The solution should be as a .NET Library, and the project **MUST** be for `.NET Framework 4.7`. If you know well the IDE, setting those won't be hard.

## Dependencies
You might have noticed `UnityEngine` is missing, this is because you need to setup the dependencies.  
For that, first open the Blocksworld directory (using Steam, select Blocksworld, click Properties, click Local Files, click Explore), and then in your IDE open your dependencies view (called "References" on Mono IDE).

Now in .NET Assemblies (or whatever your IDE calls it) add `0Harmony.dll`, `Assembly-CSharp.dll`, `UnityEngine.dll`, `UnityEngine.UI.dll`, `TextMeshPro-5.5-1.0.56-Runtime.dll` from `Blocksworld_Data/Managed` (the directory where you installed Exdilin)

## Creating the mod
### The `Mod` class
The `Mod` class is the base class of all mods, it defines 3 abstract fields: `Name`, `Version` and `Id`.

`Name` is the name of the mod, as it would be if there was a mod list.  
`Version` is a `Exdilin.Version` object, the constructor is simple, and takes 2 arguments, and 1 optional, those are: Major, Minor and Patch. Which means the version must use semantic versioning.  
`Id` is the id of the mod, it must be unique and not contains any space, it must also be in the ASCII charset (those are conventions and aren't checked yet, but just follow them).

### Create class
Now create a class that inherits `Mod`
like so
```csharp
using Exdilin;

namespace MyMod {
  public class MyMod : Mod {
    public override string Name => "MyMod"; // unlike Id, you can change it whenever you want, it doesn't need to be persistent
    public override Exdilin.Version Version => new Exdilin.Version(0, 4, 0);
    public override string Id => "mymod"; // you only set the Id once, as it is used for persistent things, it's usually the name but lower-cased and without spaces.

    public override void Init() {
      // Your own code, we will explore other methods later.
    }
  }
}
```