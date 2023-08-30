
# Rating Adjustment

As time progresses, some players cease uploading their replays for various reasons, such as experiencing losses and waiting for their rating to recover or simply losing interest in the rating system.

In order to ensure the integrity of our leaderboard, we implemented a cleanup process:

* Inactive Player Check: After a player has not uploaded any replays for a period of 7 days, we will initiate a check to determine if there are any SC2Arcade games during this time.

* Rating Adjustment: For each game that the player has lost since their last upload, we will apply a flat rating deduction of -25 points. This rating modification will take place after the rating calculation for other players, ensuring that their ratings remain unaffected.

* Visibility of Rating Alterations: Any rating alterations made due to this cleanup process will be clearly visible in the player's profile, allowing for transparency and accountability.

* Once the player is uploading again the adjustments are removed. Updates every night at 3 AM UTC

By implementing this cleanup procedure, we aim to maintain a clean and reasonable leaderboard that accurately reflects the current skill levels of active players while accommodating those who may temporarily step away.