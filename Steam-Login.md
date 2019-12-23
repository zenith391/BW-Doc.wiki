Blocksworld doesn't have its own account system. So it logs directly with Steam API on PC and Game Center on iOS, that's also part of the reason of why it wasn't on Android, as it would need a third sync system. (on top of the already existing iOS <-> Steam sync).

## Converting Ticket
Before sending anything to the API, blockworld get a auth session ticket from the Steamworks API with a maximum length of 1024. From the ticket directly returned by Steam, it converts each byte returned by it to an hexadecimal string. Then from the result it removes any "-". Now the ticket is ready.

## Logging in
After that it does a call to `/api/v1/steam_current_user`, it have two GET parameters, the first one, `steam_id` is the ID of the steam account. The second one, `steam_auth_ticket` is the auth ticket in its converted form (see above).

## Creating an account
Even if Blocksworld doesn't have a proper account system, it still needs to keep in who is who. And so if the logging in step fails, this mean the account hasn't been created there. To create an account the call is on `/api/v1/steam_users`. There is parameters `steam_id` for the ID of the steam account. `steam_auth_ticket` for the converted auth ticket. `steam_persona` for the "personal name" from Steam,and `steam_nickname` for the nickname of the Steam account.