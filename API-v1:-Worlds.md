# World API
## World Metadata
Each world is in JSON as the following:

Profile Image URLs are usually found at URL `https://blocksworld-production.s3.amazonaws.com/profiles/<USERID>/approved.png` but **SHOULD NOT** be assumed as always in this format.  
World metadata is in the following JSON format:
```js
{
	"app_version": "1.47.0", // The Blocksworld version as in BWEnvConfig.BLOCKSWORLD_VERSION
	"author_id": 1234, // the user ID of the author
	"author_profile_image_url": "...", // URL of author profile image
	"author_username": "Zen1th",
	"average_star_rating": 3.1415,
	"category_ids": [], // see Category IDs
	"description": "",
	"has_win_condition": false, // can the world can trigger a win? used for leaderboards
	"likes_count": 6, // made before Likes were renamed to Bookmarks. So it is the bookmark count
	"play_count": 42,
	"publication_status": 1, // The status of publication, 5 is unpublished, 1 is published, other are deleted or in moderation
	"pay_to_play_cost": 0, // note: doesn't seem to work on Steam edition
	"source_json_str": "...", // unencrypted world source (see World Storage)
	"title": "Amazing World!",
	"id": 12345,
	"created_at": "2019-01-01T00:00:00+00:00", // UTC date in YYYY-MM-DD"T"HH:mm:ss+00:00 (so: year, month, the letter "T", hours, minutes and seconds), note that all numbers except year are always 2 digits! (filled with 0 if necessary)
	"first_published_at": "2019-01-01T00:00:00+00:00",
	"updated_at": "2029-01-01T00:00:00+00:00",
	"image_urls_for_sizes": { // Thumbnail URLs for following sizes
		"1024x768": "...",
		"512x384": "...",
		"440x440": "...",
		"220x220": "..."
	}
}
```

## List Worlds

### Request
The request is just a GET to `https://blocksworld-api.lindenlab.com/api/v1/worlds`.
It can contain search information as GET parameters, including (those are all optional):
- `kind`: Either `recent`, `most_popular` (Popular), `arcade` (Hall of Fame), `featured` (1 featured world shown at top in BW), `curated` (?), `unmoderated`. Default is `recent`, note that the "New" worlds section in BW is a merge of `recent` and `unmoderated`.
- `search`: A search input to filter worlds
- `page`: From 1 to 200. Default is 1
- `category_id`: The ID of the category you want to search worlds in
- `minimum_star_rating`: Minimum rating of response worlds, Unknown default, maybe 3, to be confirmed

### Response
It returns a `worlds` array that contains the World Information (see above) for each world selected by the query, it doesn't contain `source_json_str` for obvious bandwidth issues. The array is **always** 24 entries long.

## Download World

### Request
The request is just a GET to `https://blocksworld-api.lindenlab.com/api/v1/worlds/<ID>` where `<ID>`
is the `id` as seen in the JSON.

### Response
It return a `world` object that contain the World information (see above) for the world, unlike during a world listing, this includes the `source_json_str` which allow to download the world, unencrypted.

## Play World
Blocksworld must know whenever you play a world to increase its play counter. But instdead of listening to world downloads (which could then require valid authentication tokens), they chose to use a different endpoint.

### Request
The request is a GET to `/api/v1/worlds/{WORLDID}/plays` where `<ID>` is the `id` of the world as seen in its metadata. This will increase the play count by 1 if you didn't played to the same world before.

### Response
Status 200 on success.