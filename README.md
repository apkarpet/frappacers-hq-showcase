# Frappacers HQ

A stats, scouting and coaching site I built for **Frappacers**, my team in an amateur basketball league in Patras.
It turns the league's box scores into the kind of analysis a professional team gets.

> **This is a showcase.** The code is in a private repository. Everything in the pictures except our own team's name
> and logo is relabelled: players, other teams, ages and heights are invented.

![Dashboard: next game countdown, team ratings and team leaders](images/home.png)

## Animated playbook

Offenses, defenses and presses drawn step by step on a half court, with a game plan for each opponent worked out from both teams' stats.

![Box-and-one defense playing out on a half court](images/playbook.gif)

## Game simulator

Plays a game possession by possession from each player's stats and both rotations. It can run live with a scoreboard and play-by-play, or 1,000 times for win odds.

![A simulated game running with score, win chance and box score](images/simulator.gif)

## More of the site

| Scouting report | Minutes planner |
| --- | --- |
| ![Scouting report for the next opponent](images/scout.png) | ![Rotation editor with suggested minutes](images/plan.png) |
| **Player table with league percentiles** | **Share a game as an image** |
| ![Player table with advanced stats](images/players.png) | ![Stat card for one player's game](images/share.png) |

<p align="center"><img src="images/home-mobile.png" width="280" alt="Dashboard on a phone"></p>

## What it does

- **Advanced stats:** pace, offensive and defensive rating, four factors, usage, true shooting, box plus/minus, VORP and expected wins, with league percentiles. Values that have to be estimated are marked "est.".
- **Written analysis:** team reports, how to guard each player, keys to the game ranked by impact, and a review of every game played.
- **Planning:** pick who is available and get a rotation, then simulate the game with it.
- **On the phone:** installable to the home screen. The team's shared copy is behind a code that changes every week.

## How it's built

- **Data:** a Python collector reads the league's pages with the organizers' approval. It sends one request at a time, waits between requests, and fetches each finished game's box score once.
- **Backend:** Python standard library server, with BeautifulSoup for parsing.
- **Frontend:** vanilla JavaScript with canvas and SVG. No framework and no build step.
- **Shared copy:** a static build on Vercel, with the team code checked in middleware.

## Contact

Made by [Apostolos Karpetas](https://github.com/apkarpet). If you'd like to see the code or a live demo, get in touch through my profile.

© 2026 Apostolos Karpetas. All rights reserved.
