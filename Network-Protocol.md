An online match has a server even when both players see **P2P**. The server authenticates sessions, assigns players, freezes the selected rules and professions, and owns scores and results. In owner-driven play, each client advances its own fighter and publishes movement, actions and hit reports. This lets the transport send frequent position updates without making a lost movement packet hold up an attack. [Online combat model](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/ONLINE_NETWORK.md)

## How a report reaches another player

| Path | What travels on it | Delivery behavior |
| --- | --- | --- |
| WebRTC `input` data channel | Movement checkpoints and replaceable pose samples | Unordered with zero retransmissions. A compact movement checkpoint contains everything needed to decode that sample. |
| WebRTC `control` data channel | Capability negotiation, ordered actions and receipts | Reliable and ordered. Action identity and the current actor life let the receiver recognize a retry after a path change. |
| Server upload | Inputs, owner reports, hits and actions | An authenticated WebSocket sends batches and receives acknowledgments. HTTP upload is available while the socket recovers. |
| Server downstream | Room events, lifecycle changes and relayed updates | The browser can receive a server-sent event stream (SSE) or use the polling transport. The server can deliver actions while a peer connection is being rebuilt. |

The HUD shows a route for each peer. **P2P** means ICE selected a direct path. **TURN** means ICE selected a relay for WebRTC. Both show peer round-trip time when available. **Server relay** reports the median server upload acknowledgment time when available. **Checking RTC route** means the data path is usable but the selected candidate pair has yet to be identified. [Route display](https://github.com/Dancerainer/elsword-web-pvp/blob/main/apps/web/network-route-view.mjs)

## What the compact formats carry

**Movement.** A pair advertises `motionTupleVersion: 1` in its reliable hello exchange. With support on both ends, the sender writes the movement fields in a fixed order. The outer envelope supplies the match and source frame. The sample supplies its life epoch, position, velocities, facing, ground and line state, landing position, and any held movement keys or supported reaction state. A later checkpoint can be decoded after a loss. A mixed-version pair keeps using named fields, independently of other pairs in the same room. [Movement encoder and decoder](https://github.com/Dancerainer/elsword-web-pvp/blob/main/packages/online/owned-motion.mjs)

**Owner acknowledgment.** The browser requests `textAck=1` and `compactOwnerAck=1` on the upload WebSocket. After the server confirms support in its welcome, a successful, complete receipt can take this form.

```json
["a1", "arena-7", 27, 2, 144, [], [18]]
```

Here the server accepted upload 27 in match `arena-7` and acknowledged frame 144 in life 2. It consumed hit 18 and no action IDs. If neither list contains IDs, the tuple ends at 144. Rejections, ignored inputs and receipts with extra fields use the full acknowledgment object. The browser expands a compact receipt and applies the same match, sequence and life checks. [Receipt format](https://github.com/Dancerainer/elsword-web-pvp/blob/main/packages/online/compact-owner-ack.mjs)

## What happens after a disconnect

In the default `hybrid` mode, two clients can fall back to server delivery while their peer connection is unavailable. On a lost upload WebSocket, the first retry waits 250 ms and successive waits double up to 30 seconds. The retry delay resets after a positive, application-validated acknowledgment at least ten seconds into the current connection. A reconnect negotiates its own capabilities. [Transport implementation](https://github.com/Dancerainer/elsword-web-pvp/blob/main/apps/web/online-socket.mjs)

For service configuration and measurements, see [[Hosting and TURN|Hosting-and-TURN]] and [[Verification]].
