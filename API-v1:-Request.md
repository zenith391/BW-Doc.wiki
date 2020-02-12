# Request Format
Requests are sent over HTTP/1.1 using UnityEngine's `UnityWebRequest`. Their methods can either be
GET, POST, PUT or DELETE.

## GET/DELETE
Those are just simple HTTP request to the URL. They don't carry any JSON data at all, but can
have data in their query.

## POST/PUT
The JSON raw data is sent as UTF8 in the POST data.
And content type is set to `application/json`

## Headers
HTTP requests contains specific headers to carry information. These includes:
- `BW-App-Version`: The version of Blocksworld as in `BWEnvConfig.BLOCKSWORLD_VERSION`, currently `1.47.0`
- `BW-Auth-Token`: The authentication token
- `BW-Client-Type`: `Windows` on PC. Currently unknown for iOS, probably `iOS`.
