# Users API
## Basic Information
You can easily get the basic information about any user with `/api/v1/users/<ID>/basic_info` where `<ID>` is the id of the user you want to get info about.

## Social Users
Social User are a simplified User representation, made for bandwith saving and for not being able
to know more than what we need to know about an user. Their JSON format is like this:
```js
{
  "user_id": 0,
  "username": "zenith391",
  "user_status": 6,
  "user_blocksworld_premium": 6, // equals to user_status, unused by the game.
  "started_following_at": "2020-01-01T00:00:00+00:00", // same date format as for Worlds
  "relationship": 2 // unused, always set to 2 on reference servers
}
```

## User Statuses
Acts as flag for user status.

Value |                Description
----- | ------------------------------------------
1     | Premium
2     | On steam
4     | Early access (true if you're on steam)
8     | Moderator
16    | Linden account
32    | Tier 1 membership
64    | Tier 2 membership
128   | Tier 3 membership
256   | iOS (iPad)
512   | iOS (iPhone)
1024  | **Unofficial:** Using account (only on BW2!)

Both iOS flags are enabled if the account is an iOS, effectively making no use to having two separate flags for it.

## Get User's followers

### Request
The request is a GET to `/api/v1/user/<ID>/followers`, replace `<ID>` by the User's ID.

### Response
It can return an `attrs_for_follow_users` array that contains Social Users.