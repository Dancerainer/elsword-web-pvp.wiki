Ask the server operator for the server address, a player account and, if needed, the matching Windows client package. Each account supports one active sign-in. Two people testing a duel need separate accounts.

## Connect to your server

| Client | How to start |
| --- | --- |
| Browser | Open the operator's server address in a WebGL-capable browser and sign in. The server must allow authenticated resource downloads for browser play. |
| Windows x64 desktop | Extract the complete package to a new directory. Configure the server beside `web pvp.exe`, launch the executable and wait for its startup file and update checks. |
| Windows portable | Extract the complete package to a new directory. Configure the server beside `Start-Client.bat`, then double-click it and leave its console open. If the browser does not appear, open the address printed in the console. |

For either Windows package, save a file named `server-config.json` beside the launcher. Replace the example value with your operator's HTTP or HTTPS origin, including the port if provided.

```json
{"serverUrl":"https://pvp.example.org"}
```

You can alternatively set `WEB_PVP_SERVER_URL` before launch. It takes precedence over the file. The portable launcher's local browser address defaults to `http://127.0.0.1:4376/`. Your configured server handles login, matchmaking and update checks.

## Play a first round

1. Sign in, choose a class and open **Skill setup** to equip its skills. Each class has its own saved setup.
2. Select **Free practice** to try movement, attacks and skills. Use **Key bindings** in the lobby to review or change the controls.
3. To play online, select **1v1 Duel**, **2v2 Deathmatch** or **3v3 Deathmatch**, then choose **Find match**. The lobby shows your queue status and whether you are waiting for a free room in that mode.

| Default keys | Action |
| --- | --- |
| Left and right arrows | Move |
| Up and down arrows | Jump and drop |
| Z and X | Attack commands |
| Left Ctrl | Awakening |
| Q, W, E, R, A, S, D, C | Skill slots 1 through 8, in order |
| V | Special action |

## Updates and startup

Allow a packaged client to finish verification, download and restart. Downloads can pause while the server reserves bandwidth for matches. If the launcher requests a full package, close the client and extract the operator's matching package to a new directory. Keep the full folder together when moving it. For desktop window shortcuts and diagnostic logs, or portable launcher instructions, see the [desktop player guide](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/DESKTOP_CLIENT_PLAYER.txt) and [portable player guide](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/LOCAL_CLIENT_PLAYER.txt).
