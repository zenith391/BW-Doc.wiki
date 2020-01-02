## GAF

GAFs are a combination of a predicate and it's argument. This is the way you would store, for example,
`Block.Create "Cube"`

```js
{
	"predicate": "", // documented in Predicates
	"args": [] // The arguments to the predicate
}
```

or in older versions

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
Represents a script line. The first row is always for initialization (Block.Create, ScaleTo, MoveTo, etc.)
```js
[
	// Just contains Tiles, see above
]
```

## World
Each `tile-rows` represents a full block.
```js
{
  "blocks": [
    {"tile-rows": []}, ... // see above
  ],
  "connections": [ // unknown use
    []
  ],
  "connectionTypes": [ // unknown use
    []
  ],
  "frozen-in-terrain":[...] // unknown use
  "camera": {
    "rotation": {"x":0.5,"y":0.5,"z":0.5,"w":0.5}, // this is a Vector4
    "position": {"x":0.5,"y":0.5,"z":0.5}, // Vector3
    "playDistance": 15, // unknown use
    "playAngle": 90 // unknown use
  }
}
```
`tile-rows` may also be named `r`.

## Example World
```js
{
  "blocks":[
  "tile-rows": [
    [
      ...
    ]
  ]
}
```

**Information**: The first block is ALWAYS the sky. The second (and some more) is usually related to the terrain.
## World Encryption
The problem is that you probably noticed that `*.bw` files aren't plain JSON. In fact they are encrypted (with a simple algorithm hopefully).

That algorithm simply takes a key, take the text, and XOR every byte of it by the key. Of course the key is repeated when at its end. This simple algorithm is used for both encryption and unencryption.

The key is based on the user ID of the player who made it. It is `bw-source +cipher%USERID%`, where `%USERID%` is the user identifier as a string. For example, with user id 1234, the key would be `bw-source +cipher1234`.

The result must also have the signature `bw` at the start of it.