## The item
Items are the items present in the build panel. If you add a block, you must also add an item to be able to use your block ingame. In Exdilin they can be registered with `BlockItemEntry`.

`BlockItemEntry` takes one field: `argumentPatterns` it's the pattern for the GAFs arguments. For a block this is always the name of the Block.

Example with a block named "My Block":
```csharp
BlockItemEntry itemEntry = new BlockItemEntry();
itemEntry.argumentPatterns = new string[] {"My Block"};
```


## The block
The `BlockEntry` is what describes how a block should be constructed.