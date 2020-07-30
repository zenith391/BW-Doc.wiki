## GAF

GAFs are a combination of a predicate and it's argument. This is the way you would store, for example,
`Block.Create "Cube"`

```js
{
	"predicate": "Block.Create", // documented in Predicates
	"args": ["Cube"]
}
```

or in older versions

```js
{
	[
		"Block.Create", // predicate
		"Cube" // insert all arguments here
	]
}
```

## Tile

Tiles are just containers for GAFs, they cannot contain anything else.
```js
{
	"type": "tile",
	"gaf": {
		// GAF, see Above
	}
}
```

## Tile Row
Represents a script line and is implemented as a [tile](https://github.com/zenith391/BW-Doc/wiki/World-Storage#tile) array. The first row is always for initialization (Block.Create, ScaleTo, MoveTo, etc.)
```js
[
	// Just contains Tiles, see above
]
```

## World
`blocks` is an array of object that represents a block, each object only contains the array `tile-rows` (named `r` on older worlds), which is an array of [tile rows](https://github.com/zenith391/BW-Doc/wiki/World-Storage#tile-row).

`connections` describe to which other blocks one block is connected. There is one array for each block, 1st array corresponds to 1st block, 2nd to 2nd block, 3rd to 3rd, etc., The array contain the IDs of the blocks it is connected to. An ID is just the index of the block in the `blocks` array.

`connectionTypes` describe the way a block is connected to other blocks. There is also one array for each block, ordered like `connections`, the types however are still unknown.

`frozen-in-terrain` is again an array with one entry per block, if the number is 0, the block isn't (atleast partially) inside the ground, otherwise it is.

```js
{
  "blocks": [
    {"tile-rows": []}, ... // see above
  ],
  "connections": [
    []
  ],
  "connectionTypes": [
    []
  ],
  "frozen-in-terrain":[...]
  "camera": {
    "rotation": {"x":0.5,"y":0.5,"z":0.5,"w":0.5}, // this is a Vector4
    "position": {"x":0.5,"y":0.5,"z":0.5}, // Vector3
    "playDistance": 15, // unknown use
    "playAngle": 90 // unknown use
  }
}
```

**Information**: The first block is ALWAYS the sky. Then a few (their number depends on the terrain template) are related to the terrain.
## World Encryption
The problem is that you probably noticed that `*.bw` files aren't plain JSON. In fact they are encrypted (with a simple algorithm hopefully).

That algorithm simply takes a key, take the text, and XOR every byte of it by the key. Of course the key is repeated when at its end. This simple algorithm is symetric: it is used for both encryption and unencryption.

The key is based on the user ID of the player who made it. It is `bw-source +cipher%USERID%`, where `%USERID%` is the user's numerical ID. For example, with user id 1234, the key would be `bw-source +cipher1234`.

The result must also have the signature `bw` at the start of it, which must be added (after encryption) when encrypting, and truncated before decrypting.