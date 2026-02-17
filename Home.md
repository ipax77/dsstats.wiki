Welcome to the dsstats wiki!

# Features

* The code for the website and the desktop app are [open source](https://en.wikipedia.org/wiki/Open_source). So you always know where your data is stored and what is happening with it.([AGPL-v3](https://en.wikipedia.org/wiki/GNU_Affero_General_Public_License))
* The data is from the community for the community, no other parties are involved.
* The desktop app can run offline and you'll see your local stats. You must give your express consent to upload the replay data.
* The replays are decoded locally and only the essence is transmitted to the server. So instead of uploading 1GB of raw replay files, you only need to upload ~10MB

## Immediate feedback after every game
![replay](images/replay.png)

## [Builds](https://dsstats.pax77.org/builds) for every [matchup](#matchup)

See the top players average unit composition for every [matchup](#matchup)
![Builds](images/builds.png)

# Glossary

## Breakpoint

A replay contains the information of each player's last spawn (units with location and upgrades). Replay length permitting, there is the same information at the 5 minute, 10 minute and 15 minute marks.

## Default Filter
Replays with the following attributes:
* Lasts at least 5 minutes
* No [Leaver](#leaver)s
* Has 6 players - 3 vs 3
* Does have a result - at least one [uploader](#uploaders) pressed the Victory/Defeat button

## Expectation to win (Exp2Win)
'Expectation to win' is a numerical value representing the likelihood of winning a game based on the difference in ratings between two teams in an Elo rating system; it serves as a crucial factor in determining the magnitude of rating changes following a match.

## Leaver
A player who leaves the game earlier than 90 seconds before the end

## Matchup
Matchup defines the Commanders spawning at the same time. In a 3vs3 game you have 3 matchups, position 1 vs position 4, position 2 vs position 5 and position 3 vs position 6.

## MaxLeaver
The maximum amount of time the game lasts with at least one [Leaver](#leaver)

## MVP
Most Valuable Player - the player who killed the highest army value

## Patch 2.60
A patch with a lot of changes for a lot of commanders released at 2020-07-28

## Patch 2.71
Fixed patch from 2023-01-01 for Han&Horner beeing too strong - released at 2023-01-22

## Quits
The creator of the replay left the game without pressing the Victory/Defeat button at the end of the game. Possible reasons are rage quit, game crash or disconnect.

## Replay Player Colors
- blue: [Uploader](#uploaders)
- green: [MVP](#mvp)
- red: [Leaver](#leaver)

## Stats

### StatsMode

* Winrate - Shows the winrate of each commander - if you select a commander it show this commanders winrate vs the others
* Timeline - Shows the winrate development of the selected commander over the selected Time Period
* MVP - Shows how often a commander killed the most army value in the game
* Synergy - Shows the winrate of the selected commander with the others on the same team
* Count - Number of games played for each commander
* Duration - Winrate based on the games duration

## TE Map
Direct Strike's "Tournament Edition" is primarily used for tournament and in-house play. It has a special timer that ends the game after 40 minutes and lets the team with the most collected minerals win. And it allows observers.

## Uploaders
The player who created and uploaded the replay. The toggle shows either 'uploaders only' or 'all' (including the uploaders)

## Win Probability Range
'Win Probability Range' is a filtering feature that enables the selection of games within a desired range of win probabilities, based on the [expectation to win](#expectation-to-win-exp2win) values in an Elo rating system. The offset determines the proximity of the teams, with a smaller offset indicating closer matchups. For example, setting an offset of 10 would filter games where both teams have a win probability between 40% and 60%. This indicates a close matchup where the teams are considered to be nearly evenly matched in terms of strength.