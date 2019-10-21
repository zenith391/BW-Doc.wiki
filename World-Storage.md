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

## World Encryption
The problem is that you probably noticed that `*.bw` files aren't plain JSON. In fact they are encrypted (with a simple algorithm hopefully).

That algorithm simply takes a key, take the text, and XOR every byte of it by the key. Of course the key is repeated when at its end. This simple algorithm takes a unencrypted text and makes it encrypted, and can take an encrypted text, and unencrypt it.

The key is based on the user ID of the player who made it. It is `bw-source +cipher%USERID%`, where `%USERID%` is the user identifier as a string. For example, with user id 1234, the key would be `bw-source +cipher1234`.

The result must also have the signature `bw` at the start of it.