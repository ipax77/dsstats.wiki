# 2026 Year in Review

Open the [2026 Year in Review](https://dsstats.pax77.org/year-in-review/2026) to see the global records. To find your own recap, search by player name and region, select a name in a global lineup, or choose **2026 Recap** on your profile. **Copy link** shares the current recap with the selected rating tab.

## Which games count?

Each tab uses its own [rating pool](Mmr-calculation#rating-types). A game can appear in both **All** and **Commanders**, for example, with different ratings in each. Every tab, including **All**, uses the same eligibility rules.

- The game took place in 2026, measured in UTC. The upload date can be later.
- dsstats received a replay with three players on each team, a positive duration and a known winner. SC2Arcade results alone don't count.
- The replay has a regular rating in that tab. Preliminary ratings don't qualify.
- The rating has no [leaver](LeaverHandling) flag, and nobody left more than 90 seconds before the end.

Your personal recap uses only games you played. Any player can upload the replay.

## Replay highlights

One game can hold several records. Select **View replay** to see how it played out.

| Category | Where it appears | How dsstats picks the replay |
| --- | --- | --- |
| Longest replay | Both | The game with the longest duration, win or loss. |
| Most competitive | Both | The most changes of middle control. The first capture sets the starting team, so it counts as zero changes. |
| Greatest comeback | Both | Among wins lasting **at least 15 minutes**, the one where the winning team controlled the middle for the **smallest percentage** of the game. |
| Greatest underdog win | Both | The biggest gap between team averages that the lower-rated team overcame. Equal ratings don't qualify. |
| Strongest replay | Global | The highest average rating across all six players. |
| Strongest win | Personal | The win against the **highest-rated** opposing team, averaged across its three players. |
| Hardest loss | Personal | The loss against the **lowest-rated** opposing team, averaged across its three players. |

On your recap, **Greatest comeback** and **Greatest underdog win** require your team to win. For tied replay records, the earlier game wins. If the game times match, the replay hash that sorts first wins.

### How middle control works

Suppose the enemy takes the middle first and your team captures it for the final 90 seconds of a 15-minute win. The middle changed hands **once**. Your comeback score is **10%** (90 ÷ 900 × 100). The denominator includes the time before either team took the middle. If you win without ever holding it, your score is **0%**.

A missing or invalid middle timeline rules out only **Most competitive** and **Greatest comeback**. The 15-minute minimum applies only to **Greatest comeback**.

### Strongest win or greatest underdog win?

Replay highlights use all six players' **pre-match** ratings. Consider two wins.

| Your team average | Opponents' average | Underdog gap |
| --- | --- | --- |
| 1,200 | 1,700 | 500 |
| 2,000 | 2,100 | 100 |

Of these two games, the first is your **Greatest underdog win** because you overcame a 500-point gap. The second is your **Strongest win** because you beat opponents averaging 2,100.

If any pre-match rating is missing, the game still counts toward totals, streaks and other highlights that don't need ratings.

## Streaks

**Longest win streak** appears on both recaps. The global record belongs to the player with the most consecutive wins. **Longest loss streak** appears only on personal recaps.

Only qualifying games in the selected tab count, ordered by game time and then replay ID. Skipped games neither extend nor break a streak. For example, two wins, a loss with a leaver and another win make a three-game winning streak. Changing teams or commanders doesn't reset it.

The first player to reach a tied length keeps the record. If teammates reach it in the same game, the lowest internal player ID wins. The lineup and **View last game** show the final game of the streak.

## Allies and rivals

Your personal recap ranks players by counts, so someone you face often can be both your **Nemesis** and your **Favorite victim**.

| Category | What counts |
| --- | --- |
| Partner in crime | The most games on your team, regardless of result. |
| Nemesis | The most games you lost against that opponent. |
| Favorite victim | The most games you won against that opponent. |

Games together and games against each other count separately. Ties go to the lowest internal player ID. The portrait shows that player's most-used commander in those games. Select their name to open their profile.

## Summary numbers

- **Replays** counts each global match once. **Unique players** counts each player once across all lineups. **Total replay time** adds up match durations. **Average duration** divides that total by the number of replays.
- Your recap shows **Games played**, **Win rate** (wins ÷ games played × 100) and **Time played** (the sum of those game durations).
- **Peak rating** is your highest recorded rating **after** a qualifying game, calculated as your pre-match rating plus that game's rating change. Only your own rating and change are needed for this figure.

## When do the results update?

Global records refresh after the ratings update. Check **Updated** for the last refresh time in UTC. The first successful refresh on or after February 1, 2027 marks it **Final** and includes eligible replays imported through January 31, 2027 UTC.

Your personal recap updates when you open it. A late upload can still change your records or streaks after the global results are final.
