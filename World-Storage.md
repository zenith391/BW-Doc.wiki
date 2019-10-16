## GAF

```js
{
	"predicate": "", // documented in Predicates
	"args": [] // The arguments to the predicate
}
```

or

```js
{
	[
		"", // predicate
		"..." // insert all arguments here
	]
}
```

## Tile

```js
{
	"type": "tile",
	"gaf": {
		GAF, see Above
	}
}
```

## Tile Row
```js
[
	// Just contains Tiles, see above
]
```

## World
```js
{
	"tile-rows": [] // see above
}
```
`tile-rows` may also be named `r`.

## Example World
```js
{
  "tile-rows": [
    [
      {
        "gaf": {
          "predicate": "Block.Create",
          "args": ["Cube"]
        }
      },
      {
        "gaf": {
          "predicate": "Block.Create",
          "args": ["Cylinder"]
        }
      },
      {
        "gaf": {
          "predicate": "Block.Create",
          "args": ["Cube"]
        }
      }
    ]
  ]
}
```