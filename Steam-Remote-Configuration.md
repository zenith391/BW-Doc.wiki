Remote configuration is a configuration on their API that Linden uses to change some values without updating the game.
The values are about redemption, low effort [GAF](https://github.com/zenith391/BWTools/wiki/World-Storage#gaf) count, and world/model publication cooldown.

Here's the current one provided by the official API as of 12/23/19:
```json
{
  "publication_cooldowns": "True",
  "cooldown_minutes_per_coin_model": 30,
  "cooldown_minutes_per_coin_world": 30,
  "cooldown_minutes_per_model": 1440,
  "cooldown_minutes_per_world": 1440,
  "cooldown_minutes_per_model_tier1": 480,
  "cooldown_minutes_per_world_tier1": 480,
  "cooldown_minutes_per_model_tier2": 240,
  "cooldown_minutes_per_world_tier2": 240,
  "cooldown_minutes_per_model_tier3": 0,
  "cooldown_minutes_per_world_tier3": 0,
  "redemption_exchange_coins": "5,000",
  "redemption_exchange_usd": "10",
  "world_low_effort_gaf_count": 20
}
```