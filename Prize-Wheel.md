# Prize Wheel API

Extracted from Blocksworld iOS Objective-C code (`BWPrizeWheelDataManager`)

## Get Prize Wheel

### Request
The request to get the prize wheel is a GET `https://blocksworld-api.lindenlab.com/api/v1/spinner/configuration`.

### Response
```js
{
  "1": { ... }, // Prize Wheel
  "2": { ... }  // Lucky Prize Wheel
}
```
**Prize Wheel**

There must always be 10 items in `slot_contents`.
```js
{
    "updated_at": "2019-01-01T00:00:00+00:00" // UTC date in ISO date format
    "slot_contents": {
        { ... }, // slot content
        { ... },
        { ... },
        { ... },
        { ... },
        { ... },
        { ... },
        { ... },
        { ... },
        { ... },
    }
}
```

**Slot content**
```js
{
  "game_blocks": "", // block inventory,
  "game_gems": 1,
  "game_coins": 50,
  "game_keys": 1, // note: usage yet unknown

  "win_message": "Congratulations"
}
```
Where it must one of the fourth. That is it must contain either `game_blocks`, `game_gems`, `game_coins` or `game_keys`.
It must also contains `win_message` which is a message showed when you won the item.

## Spin Prize Wheel

### Request
POST `/api/v1/spinner/spin`

### Response
```js
{
  "winning_slot": 2,
  "attrs_for_current_user": ...
}
```
`attrs_for_current_user` contains the changed attributes of the current user due to spinning the prize wheel and
`winning_slot` is the slot number (starting from zero) that was won. It must corresponds to what was given in
`/api/v1/spinner/configuration`.

## Get Daily Prize

### Request
POST `https://blocksworld-api.lindenlab.com/api/v1/`