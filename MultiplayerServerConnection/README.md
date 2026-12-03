# Multiplayer server

## Run the server

```bash
npm install
npm start
```

The lobby listens on `PORT` (default `8080`). Each room gets its own listener on
a free port from `ROOM_PORT_MIN`-`ROOM_PORT_MAX` (default `8000`-`9000`), which
serves the game page and the room WebSocket (`/room`) for just those two
players. The port is released when the room closes. `MAX_ROOMS` (default `20`)
caps active rooms.

## AWS network setup

The EC2 security group and any host firewall must allow inbound TCP for the
lobby port and the whole room range (`8000-9000`):

```bash
sudo ufw allow 8080/tcp
sudo ufw allow 8000:9000/tcp
sudo ufw status
```

Only allow these from `0.0.0.0/0` if the game should be public; otherwise use
the players' source IP ranges. Check any network ACLs as well. If a reverse
proxy is in front of Node, it must forward WebSocket upgrades for `/room`.

To diagnose a room that times out:

1. Confirm the server log says `Room <code> created on port <n>`.
2. Confirm that port is listening with `sudo ss -ltnp 'sport = :<n>'`.
3. Check `curl -I http://127.0.0.1:<n>/` locally, then from outside.

An unfilled room expires after five minutes. Room state is in memory, so
restarting the Node server closes every active room.

## WebGL loading

The shared `FightingBuild/index.html` wrapper displays Unity's loading progress
in both local and online games. The bar ends when Unity initialization completes;
any subsequent in-game loading is controlled by the Unity build. Preserve this
wrapper when exporting a new build, and update its build file paths if Unity
changes their names.

The compressed data file is large, so first-time downloads may take several
minutes. Reducing assets in the Unity project can improve loading time. Online
room ports have separate browser origins, which can limit cache reuse between
rooms.

## Unity WebGL input integration

The room server currently assigns Player 1 and Player 2 and relays small input
messages. The WebGL page exposes this JavaScript API:

```javascript
CWOWDRoom.getPlayerNumber()
CWOWDRoom.sendInput({ moveX: 0.5, moveY: 0, buttons: ["attack"] })
CWOWDRoom.onInput((playerNumber, input) => {
  // Apply this remote player's input to the matching in-game character.
})
```

`sendInput` sends the local player's controls to the other client. The receiver
gets the sender's assigned player number with the input. Messages are limited
to 2 KB and 120 per second per player. The updated WebGL framework includes
Unity `OnlineBridge` hooks for checking bridge availability, reading the
assigned player number, sending local input, and polling remote input. The
browser wrapper provides the `CWOWDRoom` API those hooks call. In local mode,
the room API is intentionally absent so the Unity bridge reports offline.

The compiled build contains these integration hooks, but this repository does
not include the Unity project source. Verify in-game that the Unity controller
uses the received state for the opponent, assigns the correct player controls,
and handles disconnects, reconnects, simultaneous input, keyboard, and USB
controllers. Having the bridge and room transport present does not by itself
prove that every control mapping behaves as intended.
