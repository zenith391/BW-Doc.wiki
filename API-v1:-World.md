# World API

## World Information
Each world is in JSON as the following:

Profile Image URLs are usually found at URL `https://blocksworld-production.s3.amazonaws.com/profiles/<USERID>/approved.png` but **SHOULD NOT** be assumed as always in this format
A world metadata is in the following JSON format:
```js
{
	"app_version": "1.47.0", // The Blocksworld version as in BWEnvConfig.BLOCKSWORLD_VERSION
	"author_id": 1234, // the user ID of the author
	"author_profile_image_url": "", // URL of author profile image
	"author_username": "Zen1th",
	"average_star_rating": 5,
	"category_ids": [],
	"description": "",
	"has_win_condition": false,
	"likes_count": 0,
	"play_count": 0,
	"publication_status": 1, // The status of publication, 5 is unpublished, 1 is published, other are deleted or in moderation
	"pay_to_play_cost": 0, // The Pay to play cost
	"source_json_str": "...", // unencrypted world (see World Storage)
	"title": "Amazing World!",
	"id": 12345,
	"created_at": "2019-01-01T00:00:00", // UTC date
	"first_published_at": "2019-01-01T00:00:00",
	"updated_at": "2019-01-01T00:00:00",
	"image_urls_for_sizes": { // Thumbnail URLs for following sizes
		"1024x768": "...",
		"512x384": "..."
		// this can contains other size including: 440x440 and 220x220
	}
}
```

## World List

### Request
The request is just a GET to `https://blocksworld-api.lindenlab.com/api/v1/worlds`.
It can contain search information as GET parameters, including (those are all optional):
- `kind`: Either recent, most_popular (Popular), arcade (Hall of Fame), featured (1 featured world shown at top in BW), curated (?) or unmoderated. Default is recent
- `search`
- `page`: From 1 to 200. Default is 1
- `category_id`
- `minimum_star_rating`. Unknown default, maybe 3, to be confirmed

### Response
It returns a `worlds` array that contains the World Information (see above) for each world selected by the query,
it doesn't contain `source_json_str` for obvious bandwidth issues.

## Download World

### Request
The request is just a GET to `https://blocksworld-api.lindenlab.com/api/v1/worlds/{WORLDID}` where `{WORLDID}`
is the `id` as seen in the JSON.

### Response
It return a `world` object that contain the World information (see above) for the world, unlike during a world listing, this includes the `source_json_str` which allow to download the world, unencrypted.