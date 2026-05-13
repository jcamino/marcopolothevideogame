# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Panda3D-based multiplayer "Marco Polo" 3D game. One player is **Marco** (player ID 0) and tries to tag the other up to 4 players (the Polos). The game is a college-era project written for **Python 2** against an older Panda3D — there is no build system, no test suite, no linter config, and no requirements file.

## Running

The game runs as two processes on the same host or LAN. Both must be launched from the repo root so relative `models/*.egg` paths resolve:

```bash
python StartServer.py   # in one terminal — opens a Panda window with a START button
python StartClient.py   # in each client terminal (one per player)
```

Workflow: each client uses the in-game **Server Settings** menu to enter the server IP (TCP port `9999`, hardcoded in `server.py:19` / `game.py:299`); the server operator clicks **START** once at least one Polo has connected. Marco is always the *first* client to connect (assigned ID 0), so connection order matters.

There are no automated tests — verification means actually launching `StartServer.py` plus 2+ `StartClient.py` instances and playing.

### Python 2 only

Source uses `print` statements (no parens), old-style classes, and `pandac.PandaModules`. Do **not** auto-convert to Python 3 unless the user asks — that's a project-wide change, not a tidy-up. When editing, keep the surrounding Python 2 syntax.

## Architecture

### Two entry points, two `Application` classes

`StartClient.py` → `client.py:Application` is **not** the real game client — it's a leftover smiley-physics test harness. The real client is `game.py:Game` (a `ShowBase` subclass). Today `StartClient.py` imports `client.Application`, so launching the game actually runs the test harness; the real game gets instantiated only from `game.py`'s `if __name__ == '__main__'` block. Treat this as a known wart — if you're asked to "run the client," confirm whether the user wants `python game.py` or the harness.

`StartServer.py` → `server.py:Application` is the authoritative server. It loads dummy `proton` models to track player positions in its own scene graph, runs the win/lose timers, and broadcasts state.

### Netcode (`game.py` + `server.py`)

Both sides share a near-identical `NetCommon` / `Client` / `Server` / `Protocol` pattern built on Panda3D's `ConnectionManager` + `PyDatagram`. The reader task polls every 0.25s (`taskMgr.doMethodLater(0.25, ...)`), so the effective tick rate is ~4 Hz — latency-sensitive changes won't show up unless you also change this interval.

**Message IDs** (first `Uint8` of every datagram). These are duplicated across `game.py:ClientProtocol.process` and `server.py:Protocol.process`; keep them in sync when changing the protocol:

| ID  | Direction | Payload | Meaning |
|-----|-----------|---------|---------|
| 13  | both ways | `int8 id, 6×float32 pos/hpr, float32 vel` | Player transform sync (server broadcasts on `syncSmiley`; client echoes back inside `process()`) |
| 23  | C→S→bcast | none | Marco shouts ("Marco!") — server rebroadcasts so all clients play the sound |
| 38  | C→S→bcast | none | A Polo was tagged — Marco wins |
| 39  | S→C       | `int8 winner` | 60s timer expired — Marco loses; payload is the winning Polo's ID |
| 42  | S→C       | `int8 id` | Assigned player ID (sent once on connect) |
| 101 | S→bcast   | `5×float32` | Per-Polo "closest to Marco" scores; used to scale winner labels |

Slots are tracked via the module-level `direction` dict in `server.py:10` (value `-1` = free). The server keeps the connection but assigns ID `-1` if all 5 slots are taken, which the client doesn't gracefully handle.

### State machine (`engineStateManager.py`)

`EngineFSM` (a Panda3D `FSM`) drives the client UI. States: `Menu` → `ServerSettings` → `Game` → `MarcoWins` / `MarcoLoses` → `Menu`. Each state's `enter*` adds tasks and key bindings; the matching `exit*` removes them — when adding a new control or task, register it in both halves or the state transition will leak it.

`ServerSettings.exitServerSettings` is where the IP entered in the text field is actually dialed (`engine.connect_ip`); a failed connect re-`demand`s the same state.

### Scene & assets

`models/` holds Panda3D `.egg` actors (run + default animations per character), `.wav` voice clips for Marco/Polo shouts, and the playground geometry plus a separate `collision solids.egg` invisible mesh used for collision. Character assignment is hardcoded by player ID in `game.py:load_assets` (ID 0 = Le-a as Marco; IDs 1-4 = Lin/Gus/Tony/Le-a). The post-process blur/depth-of-field (`blur.cg`, `depth.cg`) is only enabled for Marco via `setupPostFx`.

Collision uses Panda3D's `CollisionTraverser` + `CollisionHandlerPusher` with `setInPattern("%in")`, so collision event names equal the *into* node's name (e.g. `"terrain"`, `"0"`..`"4"`).

## Files you can usually ignore

- `polo.py`, `gamedan.py` — earlier single-player prototypes; not wired into the client/server flow.
- `gameclient.py` — broken stub (invalid indentation at lines 12-21); do **not** import it.
- `entity.py` — one-class stub inheriting from `Object` (undefined in Python 2); also unused.
- `old/`, `Server - Copy.py` — historical backups.

If a change is requested in "the game," it almost always means `game.py` + `server.py` + `engineStateManager.py`. Confirm before touching the prototypes.
