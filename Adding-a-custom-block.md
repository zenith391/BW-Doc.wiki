## The item
Items are the items present in the build panel. If you add a block, you must also add an item to be able to use your block ingame. In Exdilin they can be registered with `BlockItemEntry`.

`BlockItemEntry` takes one field: `argumentPatterns` it's the pattern for the [GAFs](https://github.com/zenith391/BWTools/wiki/World-Storage#gaf) arguments. For a block this is always the name of the Block.

Example with a block named "My Block":
```csharp
BlockItemEntry itemEntry = new BlockItemEntry();
itemEntry.argumentPatterns = new string[] {"My Block"};
```

The `BlockItemEntry` itself contains a `BlockItem` which is Blocksworld's representation. Everything happens in the constructor.

The first argument is the id, in 0.3.0 and below, set it to some high random ID, in higher versions set it to `BlockItemEntry.FreeId()`.  
The second argument is the name of the item, set it to the name of your block.  
The third argument is the label, leave it to a blank string (`""`).  
The fourth argument is the title, it is the same as the second argument.  
The fifth argument is the [predicate](https://github.com/zenith391/BWTools/wiki/Predicates), in the case of a block, it is always `"Block.Create"`  
The sixth argument are default arguments, in the case of a block, it is always the name of the block (so same as second and fourth argument)  
The seventh argument is the icon path of the item. (tip: the cube is `Yellow/Cube`)  
The eighth argument is the background color of the icon.  
And finally the ninth argument is the rarity level defined by a `RarityLevelEnum`.  

## The block
[`BlockEntry`](https://github.com/zenith391/BWTools/wiki/BlockEntry)`test` is what describes how a block should be constructed.

It contains the `id`, which should be the same as used for the item, it contains a `modelName` that must be set to some model name (Cube's is `"Cube"`) and `blockType` which is a `System.Type` of the class to instantiate when the block is added in the world.

Example:
```csharp
BlockEntry blockEntry = new BlockEntry();
blockEntry.id = "Spawner";
blockEntry.modelName = "Anim Character Avatar";
blockEntry.blockType = typeof(BlockSpawner);
```

## Registering
Now you have your item and block, you must register them using the `BlockItemsRegistry` class.  
This class have simple two methods: `AddBlock` for `BlockEntry` and `AddBlockItem` for `BlockItemEntry`.  
Now one important information is that those must be registered in the `PreInit()` method of the Mod.

Example:
```csharp
public override void PreInit() {
  // ... block item entry ...
  // ... block entry ...
  BlockItemsRegistry.AddBlock(blockEntry);
  BlockItemsRegistry.AddBlockItem(blockItemEntry);
}
```