# Prize Wheel API

Extracted from Blocksworld iOS Objective-C code (`BWPrizeWheelDataManager`)

## Get Prize Wheel

### Request
The request to get the prize wheel is a GET `https://blocksworld-api.lindenlab.com/api/v1/spinner/configuration`.

### Response
NOTE: this is not valid yet
```js
{
    "updated_at": "?" // probably a date/timestamp
    "slot_contents": {
        // ...
    }
}
```
A slot content is in Block Inventory format.