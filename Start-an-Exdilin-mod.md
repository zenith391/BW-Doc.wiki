## Prerequisites
Creating an Exdilin mod isn't complex **IF YOU KNOW C#**. If you don't know C# you must first learn it, we're quarantined, it's the perfect time to do so.

## On Mono IDE
### Create Solution
The solution should be as a .NET Library, and the project **MUST** be for `.NET Framework 4.7`. If you know well the IDE, setting those won't be hard.

## Creating the mod
### The `Mod` class
The `Mod` class is the base class of all mods, it defines 3 abstract fields: `Name`, `Version` and `Id`.

`Name` is the name of the mod, as it would be if there was a mod list.  
`Version` is a `Exdilin.Version` object, the constructor is simple, and takes 2 arguments, and 1 optional, those are: Major, Minor and Patch. Which means the version must use semantic versioning.  
`Id` is the id of the mod, it must be unique and not contains any space, it must also be in the ASCII charset (those are conventions and aren't checked yet, but just follow them).