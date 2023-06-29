
# SC2Arcade Data

[SC2Arcade](https://sc2arcade.com/) does provide SC2 arcade lobby information with match results [GitHub](https://github.com/sc2-arcade-watcher). Thank you very much for providing this awesome data!

## Filter

We are using Standard, Commanders and HeroicCommander replays with 6 players (3v3) and mininmum duration of 5 minutes, only.

## Limitations

SC2Arcade uses Blizzard's public API and combines the information to get the full lobby data and game results.
Public lobbies with match result are availabe since (2021-02-01).

Since only public lobbies are available, and most TE map lobbies are private, TE ratings are not possible.

## Features to come

We plan to 'inject' the sc2arcade ratings into the dsstats ratings for non-uploader ratings. There are some decisions to be made about how this would be done in order to get the best results.