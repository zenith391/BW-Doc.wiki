```csharp
public abstract class Mod
```

It has 1 static method: `GetById(string)` it returns the Mod instance from the supplied id, if not found returns null.

## *Fields*
Modifier and Type | Field and Description
----------------- | ---------------------
`public static Mod` | **ExecutionMod**<br/>the mod currently being executed (not accurate, only for inits), mostly used internally and not recommended for use.
`public abstract string` | **Name**<br/>Name of the mod
`public abstract Exdilin.Version` | **Version**<br/>Version of the mod
`public abstract string` | **Id**<br/>ID of the mod
`public List<Dependency>` (>0.4.0) | **Dependencies**<br/>List of mod dependencies, should be set in mod constructor.

## *Methods*
`PreInit()`: Pre-initialization which is called just after all the mods have been loaded from Assembly.  
`Init()`: Called when all registers have been called and when Blocksworld succesfully started.  
`Register(RegisterType)`: Called when the mod is asked to registers what it needs. For example with `RegisterType.SETTINGS` as argument, the mod should use the `SettingsRegistry`. This is the preferred way for registering as the corresponding register usually happens before the registry being froze (until a reload happens).  
`ApplyPatches(Assembly)`: used to apply Harmony patches
