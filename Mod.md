```csharp
public abstract class Mod
```
Namespace: `Exdilin`
***

## *Fields*
Modifier and Type | Field and Description
----------------- | ---------------------
`public static Mod` | **ExecutionMod**<br/> the mod currently being executed (not accurate, only valid in pre-init, init and register methods), mostly used internally and not recommended for use.
`public abstract string` | **Name**<br/> Name of the mod
`public abstract Exdilin.Version` | **Version**<br/> Version of the mod
`public abstract string` | **Id**<br/> ID of the mod
`public List<Dependency>` (>0.4.0) | **Dependencies**<br/> List of mod dependencies, should be set in mod constructor.
`public string` | **Directory**<br/> Set automatically by the mod loader to the parent directory of the assembly file.
`public bool` | **IsImportant**<br/> Set to `true` in constructor to mark the mod as breaking changes maker in worlds (adding blocks).

## *Methods*
Modifier and Type | Method and Description
----------------- | ----------------------
`public static Mod` | **GetById(string id)**<br/> Returns the Mod instance having the same id as supplied, if it didn't found any it returns `null`.
`public virtual void` | **PreInit()**<br/> Called just after all the mods have been loaded from the assembly.  
`public virtual void` | **Init()**<br/>Called when all registers have been called and when Blocksworld succesfully started.  
`public virtual void` | **Register(RegisterType type)**<br/> Called when the mod is asked by registries what it needs. For example with `RegisterType.SETTINGS` as argument, the mod should use the `SettingsRegistry`. This is the preferred way for registering as the corresponding `RegisterType` is usually used before the registry freezes (until a reload happens).  
`public virtual void` | **ApplyPatches(Assembly assembly)**<br/> used to apply Harmony patches
