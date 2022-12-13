# How to Install the App

[<img src="images/store.png" alt="store" width="200"/>](https://www.microsoft.com/store/apps/9NNNMB503HN5)

Go to the Microsoft Store and install the [sc2dsstats app](https://www.microsoft.com/store/apps/9NNNMB503HN5) for free.

## Why not an auto-uploader

Setting up an 'auto-uploader' would require administration rights and a background service with administration rights running on the users computer all the time. 

There are several problems with this scenario:
* Even if you don’t play Direct Strike it would periodically scan you hard disk or ssd for new replays and compare it with a list.
* The user has to upload the raw replay files, including all private chat messages (for 1000 replays that would be ~200MB)
* You're building an infrastructure every black hacker dreams of. Even if the developer doesn't intend to misuse it, it might be hijacked by others or they might be forced to do so

The benefits of using an App are:
* The user has full control when and what is happening on his computer
* The replays are decoded on the client computer and only the data necessary for the statistics are transmitted to the server (if the user expressly agrees to this). So instead of 200MB of raw replay files only ~2MB have to be transferred.
* Even when the app is running, no computer resources are wasted. After the game, it takes a maximum of 3 seconds to decode the replay.
* Instant feedback and stats after each game

So for now we are concentrating on making the app as good as possible so that users love opening it. Similar approaches for e.g. Hearthstone or Teamfight-Tactics are very successful.

