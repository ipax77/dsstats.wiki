
# Cheat detection

To keep the rating system as fair as possible we do scan the data for possible manipulations.

## Rage Quit / Disconnect

If the uploader exits the game without pressing the Victory/Defeat button we determine the result based on the teams income, army, and kills difference as well as the last team that held the middle and its duration.

Based on thease factors we generate a 'RageQuitScore' wich defines if we count the replay as lost for the uploader.

You can check the corrected [replays](https://dsstats.pax77.org/replays) with the "Adjusted" toggle. Adjusted replays mark the winner team as purple.

![AdjustedReplay](images/adjustedreplay.png)

## No upload

We regularly check for lost replays involving an uploader who didn't upload it themselves. We are aware that we may not catch all of them, but if they regulary delete / not upload lost replays we do. 
The penalty is still up for debate, but we already have solid evidence that some (top) players are doing it.