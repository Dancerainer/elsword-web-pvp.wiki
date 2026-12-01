Welcome to the elsword-web-pvp wiki!

**web pvp** brings arena combat from the 2016 North American Elsword client to the browser. The project supports local practice and online rooms for twelve professions across Elsword, Raven, Elesis and Add.

## Play

If someone is hosting a server for you, start with [[Playing and Clients|Playing-and-Clients]]. It explains how to connect from a browser, point a Windows client at the right server and enter practice or matchmaking.

For skill choices and attack strings, open the [[Skills and combos directory|Skills-and-Combos]]. It covers every profession, with inputs, practice drills and build-specific changes.

If you have the source checkout, start with [[Getting Started|Getting-Started]]. The browser bundle is built from source. A playable arena also needs a compatible set of maps, models, audio and native modules supplied separately.

## Host a match

[[Hosting and TURN|Hosting-and-TURN]] covers the public origin, reverse proxy, browser asset delivery and optional TURN credentials. [[Troubleshooting]] helps you interpret the in-match route display and distinguish a slow peer connection from a slow upload to the game server.

## Work on the protocol

[[Network Protocol|Network-Protocol]] follows one player's movement and actions from the producing client to another player. [[Verification]] shows how to run the protocol checks and read the published bandwidth, decode and reconnection measurements.

The repository also documents the combat runtime, PvP attributes and how resources change on respawn. [Project layout](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/PROJECT_LAYOUT.md) · [PvP attributes](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/PVP_ATTRIBUTES.md) · [Respawn resources](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/PVP_RESOURCES.md)
