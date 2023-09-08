# Combined dsstats and SC2Arcade ratings

While SC2Arcade provides [nearly perfect information](https://github.com/ipax77/dsstats/wiki/SC2Arcade) about the players' strength, it lacks data on the commanders played and whether someone [left the game before it ended](https://github.com/ipax77/dsstats/wiki/LeaverHandling).

On the other hand, DSStats offers complete information about the commanders played and identifies players who left the game prematurely but lacks information about the non-uploader player's strength.

The combined ratings aim to merge the strengths of both datasets, striving to generate the most accurate commander statistics possible.

## Limitations

* SC2Aracde match infos have been available since February 1, 2021, only.
* SC2Arcade data may not be 100% accurate regarding match information. Some match results might be incorrect, and certain match infos could be missing.
* During the combining process, there is a possibility of duplicated match results.
* The combined ratings are calculated once a day, specifically around 3 AM UTC.
* A combined rating is assigned to a player only if they are known by dsstats, meaning they have appeared at least once in an uploaded replay.

As a result, individual player ratings may have slight inaccuracies, but for commander ratings, the combined dataset proves to be more than sufficient and significantly superior to dsstats on its own.