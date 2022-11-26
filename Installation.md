# How to Install the App

TL;DR

To contribute with your own replays download and install the msix from the [latest release](https://github.com/ipax77/dsstats/releases/latest)

Please follow the install instructions from Microsoft: [Installing the app](https://learn.microsoft.com/en-us/dotnet/maui/windows/deployment/publish-cli#installing-the-app)

## Certificate

Microsoft is protecting your computer from malicious programs, so you can’t just download a program and double click it for installation. 

There are multiple options for a developer to distribute their software:
* Ask for administration permission.  This means – if the user is granting the permission – the developer or any person with access to the developers toolkit can do what ever they want (including installing the software)
* Install trusted developer certificate. This means – if the user is installing the certificate – the user is able to install software developed by this developer. The software does not need administration permissions and is restricted to its use case.
* Claim a trusted certificate from a trusted certificate store for ~500€/a which will be automatically installed when installing the software. This certificate can be revoked by Microsoft if the software is doing something malicious or the developer stops paying for it.

We decide for the time being for the 2nd option. If the app is successful, the 3rd option is not impossible. See the [Why not an auto-uploader](#why-not-an-auto-uploader) section why the first option is not suitable.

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

