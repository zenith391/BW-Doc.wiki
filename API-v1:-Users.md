# Users API
## Basic Information
You can easily get the basic information about any user with `/api/v1/users/<ID>/basic_info` where `<ID>` is the id of the user you want to get info about.

## User Statuses
Acts as flag for user status.

Value |                Description
----- | ------------------------------------------
0     | None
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

Both iOS flags are enabled if the account is an iOS, effectively making no use to having two separate flags for it.