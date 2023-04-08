
# SC2Arcade Data

[SC2Arcade](https://sc2arcade.com/) does provide SC2 arcade lobby information with match results [GitHub](https://github.com/sc2-arcade-watcher). Thank you very much for providing this awesome data!

## Filter

We are using Standard, Commanders and HeroicCommander replays with 6 players (3v3), only. Current regions used are NA and EU (KR will come soon).

## Limitations

SC2Arcade uses Blizzard's public API and combines the information to get the full lobby data and game results.
Lobbies with match result are availabe since (2021-02-01).
Due to some glitches on both sides, ~20% of lobbies are currently missing. SC2Arcade is working to improve this.

## Features to come

We plan to 'inject' the sc2arcade ratings into the dsstats ratings for non-uploader ratings. There are some decisions to be made about how this would be done in order to get the best results.