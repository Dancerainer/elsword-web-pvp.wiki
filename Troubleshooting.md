Start with the first part of the session that fails. Opening the login page, loading an arena and exchanging movement with another player exercise different parts of the system.

## I can sign in, but the arena does not load

In a browser, open the Network panel and inspect the first failed game asset request. A `503` response containing `remote-resources-disabled` means the host has turned off browser downloads. The host can enable resource delivery, or the player can use a complete packaged client that matches the server. A missing map or native module calls for checking the prepared resource tree. Rebuilding JavaScript alone only regenerates the web bundle. [[Hosting and TURN|Hosting-and-TURN]] · [[Getting Started|Getting-Started]]

## My packaged client connects to the wrong server

Check `WEB_PVP_SERVER_URL` first, then `server-config.json` beside the executable or portable launcher. The environment variable takes priority. Restart the client after correcting the setting. A loopback URL in the portable browser window is expected. The local proxy loads installed resources and forwards account and match requests to the configured server. [[Playing and Clients|Playing-and-Clients]]

## What does the route display mean?

| Display | What the client observed | How to use it |
| --- | --- | --- |
| P2P | ICE selected a direct candidate pair. | The displayed RTT measures the peer path. |
| TURN | ICE selected a pair that uses a TURN relay. | The displayed RTT includes the TURN path between peers. |
| Server relay | The match uses the game server for this peer's updates. | ACK is the median upload acknowledgment time at the sending client. The other player's delivery time needs a separate measurement. |
| Checking RTC route | A usable RTC connection exists and its selected route has yet to be identified. | Wait for the next route sample before diagnosing TURN. |

In a team match, read the row for the peer experiencing the issue. Different pairs can take different routes in the same room. [Route display implementation](https://github.com/Dancerainer/elsword-web-pvp/blob/main/apps/web/network-route-view.mjs)

## Local matches work, but remote peers always use Server relay

1. Check the host's `RF_NETWORK_PEER_MODE`. The `relay` setting sends traffic through the application server by design. Use `hybrid` when testing WebRTC.
2. With two players on separate networks, verify that both can enter the same match through the public origin. If the lobby works but its event stream or upload socket repeatedly disconnects, check reverse-proxy forwarding for streaming responses and WebSocket upgrades.
3. If direct ICE cannot connect, verify that the advertised TURN address is reachable and that the running TURN service and application use matching credentials. A successful credential response establishes issuance. A selected TURN route and movement received by the other player establish that the relay carried match data.

See [[Hosting and TURN|Hosting-and-TURN]] for configuration and [[Network Protocol|Network-Protocol]] for the fallback path.

## What should I include in a network issue?

Record the application commit or client version, client type, room size, and which direction was affected. Include each affected peer's route label and whether the displayed time was RTT or ACK. Describe what you actually saw, such as movement resuming after reconnect while one action appeared late. For comparisons, record whether the clients were on one host, on a LAN or on separate Internet connections. These details make the result comparable with the tests in [[Verification]].
