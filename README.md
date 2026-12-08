# PSY bot

PSY bot is the Discord bot of PSY, a private gaming community of friends. This page describes how it uses Rainbow Six Siege data from [stats.cc](https://stats.cc), and it is the bot's privacy notice for that data.

The bot's code is not public. This repository holds only this page.

## What members see

### Ranked board

One bot message in one channel of our Discord server, updated every 30 minutes. It lists only members who chose to link their own Ubisoft name to the bot.

```
R6 ranked board · Vital Signal

 #  Player      Rank         RP     K/D   W-L   Streak  Last ranked
 1  Example_A   Emerald II  3,612   1.21  14-9  W3      Won 5-3, Lair
 2  Example_B   Gold II     2,688   0.95   7-3  W2      Won 5-2, Clubhouse
 3  Example_C   Silver I    2,204   0.72   4-6  L1      Lost 2-5, Oregon

Not placed yet: Example_D
Powered by stats.cc
```

Rank, RP, K/D and W-L are for the current ranked season. The streak is worked out by the bot from one update to the next. The names above are made up.

### Player lookup

Any member can look up one Rainbow Six Siege player by platform and username. The card is shown only to the member who asked, and it is not stored.

```
Example_B (PC)
Rainbow Six Siege - Ranked
Level 212

Ranked - Vital Signal       Rank
Wins 7, Losses 3            Gold II
Win % 70.0                  2,688 RP
Kills 31, K/D 0.95          Season best: Gold I

Last ranked match: Won 5-2 on Clubhouse, 6 kills, 4 deaths
Powered by stats.cc
```

Lookups are limited to 10 per member and 20 for the whole server each day.

## Data

- **Source.** All Rainbow Six Siege data comes from the stats.cc API. The bot does not scrape any website.
- **What we keep.** For members on the board: their platform, Ubisoft name, stats.cc profile id, and the game figures the bot shows (today: ranked and unranked, current season). We store only what the bot shows; the rest of what the API returns is not kept.
- **Where.** In the bot's encrypted member storage. It is not shared with anyone.
- **Lookups.** Not stored.
- **Hidden profiles.** If a player hides their stats.cc profile, the bot stops showing it, and removes its copy within 24 hours.
- **Removal.** A member can unlink at any time, or use the bot's delete command, and their data is removed. All data of members who leave our Discord server, including their linked Ubisoft name and the stats.cc figures shown on the board, is deleted automatically within 24 hours.
- **Not done.** We do not track players outside our members, build histories of looked-up players, or sell or pass on any data.

## Credit

Data from [stats.cc](https://stats.cc). Stats.cc is not affiliated with or endorsed by Ubisoft. Rainbow Six Siege is a trademark of Ubisoft Entertainment.

## Contact

Open an issue on this repository.
