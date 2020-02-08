```csharp
public class BlockEntry
```
Namespace: `Exdilin`
***

## *Fields*
Modifier and Type | Field and Description
----------------- | ---------------------
`public string` | **id**<br/> the name of the block, should usually be the same as the one set for your BlockItem
`public string` | **modelName**<br/> the path of the block model
`public BlockMetaData` | **metaData**<br/> The custom description about the block
`public Type` | **blockType**<br/>The type of the block (e.g.: `typeof(BlockCustomThing)`)
`public bool` (>=0.4.0) | **hasDefaultTiles**<br/> Whether the block have extra tiles (must be registered via `Block.defaultExtraTiles[name of blocks] = {the tiles}`
