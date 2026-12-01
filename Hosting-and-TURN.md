Players connect to one public HTTPS origin for sign-in, matchmaking and server traffic. In the default `hybrid` mode, each pair also tries to establish a WebRTC path. A separate TURN service can carry that peer traffic when a direct connection fails.

## Start the game server

Complete [[Getting Started|Getting-Started]] and prepare the browser bundle and matching game resources. The following PowerShell example assumes that the HTTPS reverse proxy runs on the same machine as Node. Replace the example hostname with the one players will open.

```powershell
$env:RF_HOST = '127.0.0.1'
$env:RF_PORT = '4196'
$env:RF_PUBLIC_ORIGIN = 'https://pvp.example.org'
$env:RF_ASSET_ROOT = (Resolve-Path './artifacts').Path
$env:RF_ACCOUNT_ROOT = Join-Path $PWD 'runtime/accounts'
$env:RF_RESOURCE_DELIVERY = '1'
pnpm start
```

Set `RF_PUBLIC_ORIGIN` to the exact HTTPS origin, including a non-default port if used. Omit the trailing slash and path. Have the reverse proxy forward WebSocket upgrades and stream server-sent events promptly. Sign-in and the WebSocket upgrade both check the browser origin.

Keep the account directory private and persistent across releases. On first startup the server creates local credentials there. `RF_RESOURCE_DELIVERY=1` enables authenticated asset downloads for a fresh setup. A previously saved resource-delivery setting takes precedence on restart. Packaged clients can use their matching local assets. [Server setup](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/PUBLIC_ONLINE.md) · [Resource-delivery settings](https://github.com/Dancerainer/elsword-web-pvp/blob/main/apps/server/resource-delivery.mjs)

## Configure an optional TURN relay

Operate a TURN service that accepts shared-secret REST credentials. Configure its public listener and relay port range so both are reachable by players. Supply the same secret to the TURN service and to the game server through the private `RF_RTC_TURN_SECRET` environment variable. Players receive short-lived credentials issued for their session.

Set the following on the game server **before starting or restarting it**. Replace the hostname and port with the actual TURN listener. The example assumes that the shared secret is already present in the server environment.

```powershell
$env:RF_RTC_TURN_URLS = '["turn:turn.example.org:3478?transport=udp"]'
$env:RF_RTC_TURN_TTL_SECONDS = '600'
```

`RF_RTC_TURN_URLS` is a JSON array. The URL list and secret are required together. The credential lifetime defaults to 600 seconds and accepts integers from 60 through 86,400 seconds. To add your own STUN server, use the optional `RF_RTC_ICE_SERVERS` JSON array. Static ICE entries default to an empty list and are combined with the temporary TURN entry. [TURN configuration and refresh](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/NETWORK_PROTOCOL_UPDATE.md#turn-setup)

## Verify a deployment

1. Open the public HTTPS URL and sign in with two different accounts. Join the same mode from two independent browser sessions and enter a match. To test Internet reachability, use players on different networks.
2. Move and perform an action on each client. Read the route shown during the match. **P2P** means a direct ICE path was selected. **TURN** means a relayed ICE path was selected. **Checking RTC route** means the selected pair is still unknown. **Server relay** means the application server currently carries gameplay updates. Its ACK time measures the upload acknowledgment. P2P and TURN report peer round-trip time.
3. To exercise the application relay by itself, start the server with `RF_NETWORK_PEER_MODE=relay` and play a fresh match. Set it back to `hybrid` to resume direct and TURN route selection. To verify TURN itself, use a network pair that needs it and confirm **TURN** appears during play. [Online transport modes](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/ONLINE_NETWORK.md)

For a public login that works while rooms, streams or peer traffic stall, see [[Troubleshooting]].
