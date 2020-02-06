`Exdilin.Mod` is an abstract class.

It has 1 static method: `GetById(string)` it returns the Mod instance from the supplied id, if not found returns null.

Fields:

`public static Mod ExecutionMod`: the mod currently being executed (not accurate, only for inits), mostly used internally and not recommended for use.  
`public abstract string Name`: Name of the mod  
`public abstract Exdilin.Version Version`: Version of the mod  
`public abstract string Id`: ID of the mod  
`public List<Dependency> Dependencies` (>0.4.0): List of mod dependencies, should be set in mod constructor.  

Methods:

`PreInit()`: Pre-initialization which is called just after all the mods have been loaded from Assembly.  
`Init()`: Called when all registers have been called and when Blocksworld succesfully started.  
`Register(RegisterType)`: Called when the mod is asked to registers what it needs. For example with `RegisterType.SETTINGS` as argument, the mod should use the `SettingsRegistry`. This is the preferred way for registering as the corresponding register usually happens before the registry being froze (until a reload happens).  
`ApplyPatches(Assembly)`: used to apply Harmony patches
