# Leaver Handling

Direct Strike games often include players who leave before the normal end. This can change the game dramatically because the remaining players may gain stacking, control, or resource advantages.

To keep ratings fair, dsstats does not score every leaver game like a clean 3v3. It identifies the leaver pattern and adjusts rating impact.

The examples below are current public replay-detail screenshots from [dsstats.pax77.org/replays](https://dsstats.pax77.org/replays). Red player rows mark leavers in the replay view.

## Clean replay

![clean replay](images/leaverHandling/clean.png)

[Open example replay](https://dsstats.pax77.org/replays?Replay=77913159857CD20562667B5559BDA2DD9921BC07FA55D5929C193DF3C64D8614)

- Normal 3v3 replay.
- No detected leaver.
- Full rating impact is applied.
- Commanders and CommandersHeroic count for Commanders rating.
- Standard counts for Standard rating.

## One leaver

![one leaver](images/leaverHandling/standard.png)

[Open example replay](https://dsstats.pax77.org/replays?Replay=A8D50342117E770EE0D75DE4B8389750B66A6251A93356DD7DEB944230D41555)

- One player left before the end.
- The leaver receives the game as a loss.
- Other players receive reduced rating impact because the game state changed.

## Leaver on both teams

![leaver on both teams](images/leaverHandling/leaverOnBothTeams.png)

[Open example replay](https://dsstats.pax77.org/replays?Replay=F457FEDA4B300EC4CEC59D238766E92D316AA39D43B1523E1AC214A86E58BB3F)

- One player left on each team.
- Leavers receive losses.
- If the leave times are close enough, the game can be scored closer to normal.
- If one team had a longer advantage, rating impact is reduced.

## Two leavers on the same team

![two leavers on same team](images/leaverHandling/doubleSameTeamNoMultiscan.png)

[Open example replay](https://dsstats.pax77.org/replays?Replay=C36355A81BD538BF805646893E9239A3C25EB1B2D553E0C2F6F4D272E82EBC84)

- Two players left on the same team.
- Leavers receive losses.
- The remaining player has an unusual game state, including stacking advantages but limited control.
- Rating impact for non-leavers is heavily reduced.

## More than two leavers

![more than two leavers](images/leaverHandling/moreThanTwo.png)

[Open example replay](https://dsstats.pax77.org/replays?Replay=F6E8E6620DC85850E1B4AAC6E7E1E408D5396CC794ACE130683BFD8AFD242EBF)

- Three or more players left before the end.
- Leavers receive losses.
- The replay is treated as heavily distorted.
- Rating impact for non-leavers is reduced because the game no longer represents a normal team result.

## Why not ignore leaver games?

Ignoring all leaver games would lose too much data and could create incentives to leave bad games. Scoring them with reduced impact keeps useful information while limiting abuse.
