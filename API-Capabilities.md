The API capabilities is a system for mods that need to use an online API. Instead of creating their own server, they can use the server Exdilin is connected to via "API Server URL" settings. Except checking for every URL to be existing would be slow and not optimal. That is why server can support themselves mod online features with a capability list available to mods. Except the capability list is on path `/api/v2/capabilities`, which doesn't exists on server not supporting API v2, and checking for URL isn't optimal neither. So what is done is that on the normal user login, the user JSON object gets a new field on server supporting API v2, it's `api_v2_supported`, always equals to `true` on an API v2 server. With that Exdilin can detect those kinds of server and the modded online capabilities it haves.

Capability list example:
```json
{
  "capabilities": {
    "bwmulti": {
      "version": "0.1.0"
    },
    "world_comments": {
      "version": "1.0.0"
    }
  }
}
```
Here for example, we know `bwmulti` version `0.1.0` is supported, same for `world_comments` with version `1.0.0`