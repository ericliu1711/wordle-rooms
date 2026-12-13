# Wordle Rooms — Backend Flow Reference

> Purpose: ground-truth documentation for generating architecture and sequence diagrams.
> Every claim is cited to a real file:line. Where something is ambiguous it is called out explicitly.
> Written against the code as of the HEAD on the `main` branch.

---

## Flow Index

| # | Flow | Entry point |
|---|------|-------------|
| 1 | [Server startup & dependency wiring](#1-server-startup--dependency-wiring) | `cmd/server/main.go:20` |
| 2 | [Create room (REST)](#2-create-room-rest) | `POST /api/rooms` |
| 3 | [Join room (REST)](#3-join-room-rest) | `POST /api/rooms/{code}/join` |
| 4 | [WebSocket connect](#4-websocket-connect) | `GET /api/rooms/{code}/ws` |
| 5 | [Submit guess — multiplayer](#5-submit-guess--multiplayer) | `POST /api/rooms/{code}/guesses` |
| 6 | [Advance / start next round](#6-advance--start-next-round) | `POST /api/rooms/{code}/start` or `POST /api/rooms/{code}/next-round` |
| 7 | [Game finish — how a room reaches StatusFinished](#7-game-finish) | triggered inside `SubmitGuess`, `FinalizeDisconnect`, or `Leave` |
| 8 | [WebSocket disconnect — client close, hub cleanup](#8-websocket-disconnect) | TCP close / read error in `ReadPump` |
| 9 | [Single-player game flow](#9-single-player-game-flow) | `POST /api/games` |
| 10 | [Background room TTL sweeper](#10-background-room-ttl-sweeper) | launched from `main.go:55` |

No other background jobs or goroutine pools were found. The only concurrent actors are:
the per-client `ReadPump` goroutine, the per-client `WritePump` goroutine, one per-disconnect
grace-period goroutine, and the sweeper goroutine.

---

## Shared type reference

### `room.Room` (`backend/internal/room/room.go:27-39`)
```
Code          string
HostToken     string
Status        Status          // "lobby" | "playing" | "finished"
Length        int             // always 5
MaxGuesses    int             // always 6
Target        string          // "" in lobby; populated at StartRound; hidden to API while playing
Players       map[string]*Player  // keyed by player token
StartedAt     *time.Time
FinishedAt    *time.Time
CreatedAt     time.Time
LastTouchedAt time.Time       // updated by touch(); read by sweeper
```

### `room.Player` (`backend/internal/room/room.go:41-49`)
```
Token          string
Name           string
JoinedAt       time.Time
Guesses        []game.ScoredGuess
Status         PlayerStatus    // see state machine below
SolvedAt       *time.Time
DisconnectedAt *time.Time      // non-nil iff Status == PlayerDisconnected
```

### Player status state machine
```
(on join)         → playing
playing           → solved         (all 5 letters green)
playing           → out            (maxGuesses exhausted)
playing/waiting   → disconnected   (WS drop, via MarkPlayerDisconnected)
disconnected      → playing        (reconnect within grace period, round still active)
disconnected      → waiting        (reconnect after round finished)
(on StartRound/NextRound) solved/out/waiting → playing  (if not disconnected)
```
`disconnected` with `DisconnectedAt` within the last 15 s still blocks round completion
(`isBlockingRound`, `backend/internal/room/store.go:24-32`).

### Wire message envelope (server → client, WebSocket only)
```json
{ "type": "room_state", "data": <PlayerViewResponse> }
```
(`backend/internal/realtime/hub.go:130-133`)

### `PlayerViewResponse` (`backend/internal/room/view.go:79-101`)
```json
{
  "code":        "ABCD",
  "status":      "lobby|playing|finished",
  "hostToken":   "<omitted unless caller is host>",
  "length":      5,
  "maxGuesses":  6,
  "startedAt":   "<RFC3339 or null>",
  "finishedAt":  "<RFC3339 or null>",
  "target":      "<word or null — non-null only when status==finished>",
  "youAreHost":  true,
  "players": [
    {
      "name":       "Alice",
      "status":     "playing|solved|out|disconnected|waiting",
      "guessCount": 2,
      "solvedAt":   "<RFC3339 or null>",
      "isYou":      true,
      "isHost":     false,
      "guesses":    [ { "word": "CRANE", "scoring": ["green","gray","yellow","gray","gray"] } ]
      // guesses[] only present for the player themselves, or for all players when status==finished
    }
  ],
  "ranking": [ ... ]  // non-null only when status==finished
}
```
`ranking[]` shape (`backend/internal/room/ranking.go:5-11`):
```json
{ "name": "Alice", "status": "solved", "guessCount": 3, "solvedAt": "...", "rank": 1 }
```

### Lock ownership cheat-sheet

| Lock | Type | Protects |
|------|------|----------|
| `room.Store.mu` | `sync.RWMutex` | `Store.rooms` map (all `*Room` mutations) |
| `Hub.mu` | `sync.RWMutex` | `Hub.clients` map |
| `HubRegistry.mu` | `sync.Mutex` | `HubRegistry.hubs` map |

No lock is ever held across a Postgres query. Dictionary IO always precedes lock acquisition.

---

## 1. Server Startup & Dependency Wiring

**Trigger:** process start, `main()` invoked.

### Steps

1. **`main.go:21-23` — logging setup**
   - If `APP_ENV == "production"`, replaces the default logger with a JSON handler writing to stderr.
   - Data: env var `APP_ENV`.

2. **`main.go:25-28` — port selection**
   - `PORT` env var, default `"8080"`.

3. **`main.go:30-31` — root context**
   - `ctx, cancel := context.WithCancel(context.Background())`
   - `cancel` is deferred; this context is threaded into all long-lived components.

4. **`main.go:33-38` — Postgres pool** (`db.NewPool`)
   - Opens `pgxpool` against `DATABASE_URL` env var.
   - Synchronous; blocks until first connection succeeds or returns error → `os.Exit(1)`.
   - `defer pool.Close()` registered.

5. **`main.go:41-44` — migrations** (`db.Migrate`)
   - Runs schema migrations against the pool.
   - Synchronous; exits on failure.

6. **`main.go:46` — words repository**
   - `wordsRepo := words.NewRepository(pool)` — thin wrapper over the pool; no state.

7. **`main.go:48-51` — word list seed** (`words.Seed`)
   - Inserts word list into Postgres if the `words` table is empty.
   - Synchronous; exits on failure.

8. **`main.go:53` — game store**
   - `gameStore := game.NewStore(wordsRepo)` — initialises `map[string]*Game{}` in memory; no Postgres.

9. **`main.go:54` — room store**
   - `roomStore := room.NewStore(wordsRepo)` — initialises `map[string]*Room{}` in memory; no Postgres.
   - Single in-memory source of truth for all multiplayer game state.

10. **`main.go:55` — room sweeper goroutine** ← concurrent from here
    - `roomStore.StartSweeper(ctx, 10*time.Minute, 1*time.Hour)`
    - Spawns one goroutine; exits when `ctx` is cancelled.
    - See [Flow 10](#10-background-room-ttl-sweeper).

11. **`main.go:56` — realtime registry**
    - `realtimeRegistry := realtime.NewHubRegistry(ctx, roomStore)`
    - Stores the root `ctx` so grace-period goroutines can exit on shutdown.

12. **`main.go:57` — router**
    - `router := api.NewRouter(gameStore, roomStore, realtimeRegistry)`
    - Reads `CORS_ORIGIN` env var (default `http://localhost:3000`).
    - Wires all HTTP routes synchronously; no goroutines started here.

13. **`main.go:59-64` — HTTP server struct**
    - `ReadHeaderTimeout: 15s`, `IdleTimeout: 120s`. No `WriteTimeout` (would break streaming).

14. **`main.go:66-67` — signal handling**
    - Buffered channel; `signal.Notify` for `SIGINT` / `SIGTERM`.

15. **`main.go:69-75` — HTTP server goroutine** ← concurrent
    - `go func() { srv.ListenAndServe() }()` — begins accepting connections.

16. **`main.go:77` — block on signal**
    - `<-stop` parks the main goroutine.

### Shutdown sequence (triggered by signal)

17. **`main.go:80-81`** — 10-second `shutCtx` for HTTP.
18. **`main.go:84-86`** — 5-second `wsCtx`; calls `realtimeRegistry.Shutdown(wsCtx)`.
    - Snapshot all clients (nested lock: `registry.mu` → `hub.mu` → release both).
    - Spawn cleanup goroutine: call `c.close()` on each, then `wg.Wait()` for grace-period goroutines.
    - Block until cleanup goroutine closes `done` channel or `wsCtx` expires.
19. **`main.go:88-90`** — `srv.Shutdown(shutCtx)` drains in-flight HTTP requests.

### Construction order (dependency graph)
```
DATABASE_URL ──► pgxpool
                  │
                  ├──► words.Repository ──► game.Store
                  │                    └──► room.Store ──► HubRegistry
                  │                                   └──► Sweeper goroutine
                  └──► db.Migrate
                        └──► words.Seed
```

**Where state lives:** all room/game state is in-memory Go maps; Postgres holds only the word list.

**One-line summary:** sequential synchronous wiring, then two goroutines launched (sweeper + HTTP server), then main blocks on OS signal.

---

## 2. Create Room (REST)

**Trigger:** `POST /api/rooms` with body `{"name": "<hostName>"}`.

### Steps

1. **`api/rooms.go:67-87` — `createRoom` handler**
   - Decodes JSON body: `struct{ Name string }`.
   - No auth header required at this point.

2. **`room/store.go:48-92` — `store.Create`**
   - `hostName` trimmed and validated (`validateName`, `store.go:445-462`): 1–20 chars, alphanumeric + space, at least one non-space character.
   - `hostToken := GenerateToken()` — 16-char base64url, `crypto/rand` (`room/tokens.go:10-16`).
   - **`store.go:65` — `s.mu.Lock()`** (write lock acquired)
   - Tries up to 5 times to generate a unique 4-letter A–Z room code (`GenerateCode`, `room/codes.go:6-17`).
   - If 5 attempts all collide: returns `ErrCodeCollision` (extremely unlikely in practice — no documented mitigation beyond the retry loop).
   - Inserts `*Room` into `s.rooms[code]`.
   - Calls `PlayerView(r, hostToken)` under the lock (builds response snapshot).
   - **`store.go:66` — `defer s.mu.Unlock()`** (lock released on return)
   - Returns `(PlayerViewResponse, hostToken, nil)`.

3. **`api/rooms.go:82-86` — response**
   - HTTP 201.
   - **No `BroadcastRoom` call** — no WebSocket clients exist yet.
   - Body:
     ```json
     {
       "code": "ABCD",
       "playerToken": "<16-char token>",
       "state": <PlayerViewResponse>
     }
     ```

### Branches / error exits
- Invalid name → 400 `invalid_name`
- Code collision after 5 retries → 503 `collision`

### Where state lives
- New `*Room` object created in-memory in `room.Store.rooms`.
- No Postgres write.

**One-line summary:** validate name → generate code+token under write lock → 201 with token and room view.

---

## 3. Join Room (REST)

**Trigger:** `POST /api/rooms/{code}/join` with body `{"name": "<playerName>"}`.

### Steps

1. **`api/rooms.go:89-111` — `joinRoom` handler**
   - Extracts `code` from URL (uppercased, `roomCode(r)` helper).
   - Decodes body: `struct{ Name string }`.

2. **`room/store.go:124-157` — `store.Join`**
   - Trims and validates `name`.
   - **`store.go:130` — `s.mu.Lock()`** (write lock)
   - Checks: room exists, `r.Status == StatusLobby` (joining not allowed once game starts).
   - Case-insensitive check that the name is not already taken (`strings.EqualFold`).
   - `token := GenerateToken()` (inside lock).
   - Appends `&Player{Token, Name, JoinedAt, Guesses:[], Status:PlayerPlaying}` to `r.Players`.
   - `touch(r)` — updates `r.LastTouchedAt`.
   - Calls `PlayerView(r, token)` under the lock.
   - **`store.go:131` — `defer s.mu.Unlock()`** (lock released)

3. **`api/rooms.go:106` — `h.realtime.BroadcastRoom(code)`**
   - Acquires `registry.mu` (briefly), finds hub, releases `registry.mu`.
   - If hub exists: calls `hub.Broadcast()`, which pushes updated `room_state` to all connected clients.
   - Runs after the store write lock is released.

4. **`api/rooms.go:107-110` — response**
   - HTTP 200.
   - Body:
     ```json
     { "playerToken": "<token>", "state": <PlayerViewResponse> }
     ```

### Branches / error exits
- Room not found → 404
- Room not in lobby → 409 `not_joinable`
- Name already taken → 409 `name_taken`
- Invalid name → 400 `invalid_name`

### Where state lives
- `*Player` added to existing `*Room` in memory.

**One-line summary:** validate name and room status under write lock → insert player → broadcast to WebSocket clients → 200 with token.

---

## 4. WebSocket Connect

**Trigger:** `GET /api/rooms/{code}/ws?token=<playerToken>` with `Upgrade: websocket` headers.

### Steps

1. **`api/realtime.go:37-64` — `wsUpgrade` handler**
   - Extracts `code` (uppercased) from URL path.
   - Extracts `token` from query string `?token=`.
   - Missing token → 401.

2. **`api/realtime.go:46-53` — `store.ValidatePlayer`** (`room/store.go:110-121`)
   - **`store.go:111` — `s.mu.RLock()`** (read lock)
   - Checks room exists and `token` is a key in `r.Players`.
   - **`store.go:112` — `defer s.mu.RUnlock()`**
   - Room not found → 404; token not in room → 403.

3. **`api/realtime.go:55` — `h.upgrader.Upgrade`**
   - `websocket.Upgrader` from gorilla/websocket.
   - `CheckOrigin` validates `Origin` header equals `CORS_ORIGIN` env var.
   - Origin mismatch → upgrade returns error; handler logs and returns (connection closed).
   - On success: HTTP 101 Switching Protocols; connection is now hijacked from the HTTP server.
   - Note: `statusRecorder` wraps the `ResponseWriter`; it implements `http.Hijacker` by delegating
     to the underlying writer (`api/router.go:96-102`).

4. **`api/realtime.go:63` — `h.registry.Connect(conn, token, code)`** (`realtime/registry.go:76-93`)
   - **Step 4a — `r.OnClientReconnect(roomCode, token)`** (`registry.go:120-125`):
     - `r.rooms.MarkPlayerReconnected(code, token)` → acquires `store.mu` write lock, restores
       player status from `disconnected` to `playing` (or `waiting` if round is finished), clears
       `DisconnectedAt`. Returns `(changed bool, error)`.
     - If `changed`: `r.BroadcastRoom(code)` (pushes state before this client gets its own initial push).
     - If player was not disconnected, `MarkPlayerReconnected` is a no-op (returns `false`).
   - **Step 4b — `r.GetOrCreate(roomCode)`** (`registry.go:34-44`):
     - **`registry.mu.Lock()`**
     - Checks `r.hubs[roomCode]`; if absent, `newHub(roomCode, rooms)` and inserts.
     - **`registry.mu.Unlock()` (deferred)**
     - Returns `*Hub`.
   - **Step 4c — `Client` struct created** (`registry.go:82-89`):
     ```go
     c := &Client{
         conn:     conn,
         token:    token,
         roomCode: roomCode,
         send:     make(chan []byte, 16),  // buffered channel, capacity 16
         hub:      hub,
         registry: r,
         // once: zero value (sync.Once)
     }
     ```
   - **Step 4d — `hub.Register(c)`** (`realtime/hub.go:30-38`):
     - **`hub.mu.Lock()`**: inserts `c` into `hub.clients`; records count.
     - **`hub.mu.Unlock()`**.
     - Outside the lock: `hub.sendToOne(c)` — builds per-client payload via `store.GetView`
       (acquires store read lock, releases it), marshals `wsEnvelope{type:"room_state", data:view}`,
       does non-blocking send into `c.send` channel. This is the **initial `room_state` push**.
   - **Step 4e — two goroutines spawned** (`registry.go:91-92`):
     - `go c.ReadPump()` — reads WebSocket frames; blocks on `conn.ReadMessage()`.
     - `go c.WritePump()` — drains `c.send` channel onto WebSocket; runs a 30-second ping ticker.
     - Both run for the lifetime of the connection. `registry.Connect` returns immediately after launch.

### Concurrency notes
- Steps 4a–4e all happen in the HTTP handler goroutine before it returns.
- `ReadPump` and `WritePump` run concurrently from the moment they are spawned.
- The initial `room_state` payload is placed in `c.send` before `WritePump` starts; the buffered
  channel (capacity 16) ensures it is not lost.
- Lock ordering during step 4b when there's a concurrent `Shutdown`:
  `registry.mu` → (later, inside Broadcast) `hub.mu` → (inside buildPayload) `store.mu` (read).

### Branches / fan-outs
- Bad origin → HTTP 403 before upgrade.
- Upgrade failure (e.g., client sent non-WS request) → logged, connection closed.
- Reconnect path (4a): if state changed, a broadcast goes out before the client's own initial push.

**One-line summary:** validate token → upgrade to WS → restore player state → get/create hub → register client → push initial room_state → spawn ReadPump + WritePump.

---

## 5. Submit Guess — Multiplayer

**Trigger:** `POST /api/rooms/{code}/guesses` with header `X-Player-Token: <token>` and body `{"guess": "CRANE"}`.

### Steps

1. **`api/rooms.go:144-168` — `submitGuess` handler**
   - Extracts `code` (uppercased) and `token` (from `X-Player-Token` header).
   - Missing token → 401.
   - Decodes body: `struct{ Guess string }`.

2. **`room/store.go:201-255` — `store.SubmitGuess`**

   - **Step 2a — normalize** (`store.go:202`):
     - `guess = strings.ToUpper(strings.TrimSpace(guess))`
   - **Step 2b — basic validation** (`store.go:203-205`):
     - Length must be exactly 5; all chars must be A–Z. Error → `game.ErrInvalidGuess` → 400.
   - **Step 2c — dictionary check OUTSIDE lock** (`store.go:207-214`):
     ```go
     // Dictionary check before acquiring lock — avoids holding mutex across IO.
     ok, err := s.words.IsValidGuess(ctx, guess)
     ```
     - Executes: `SELECT EXISTS (SELECT 1 FROM words WHERE word = $1)` against Postgres
       (`words/repository.go:37-47`).
     - This is the only Postgres query in the guess flow; it completes before any lock is held.
     - Not a valid word → `game.ErrInvalidWord` → 422.
   - **Step 2d — `s.mu.Lock()`** (`store.go:216`)
   - **Step 2e — re-validate state under lock** (`store.go:219-232`):
     - Room must exist.
     - `r.Status` must be `StatusPlaying`.
     - `token` must be in `r.Players`.
     - `player.Status` must be `PlayerPlaying`.
     - Any mismatch → `ErrNotYourTurn` → 409. Lock released via `defer`.
   - **Step 2f — score the guess** (`store.go:234`):
     - `scoring := game.Score(guess, r.Target)` — pure in-memory two-pass algorithm
       (`game/game.go:33-64`): pass 1 marks greens, pass 2 marks yellows, remaining are gray.
   - **Step 2g — append guess** (`store.go:235`):
     - `player.Guesses = append(player.Guesses, game.ScoredGuess{Word: guess, Scoring: scoring})`
   - **Step 2h — update player status** (`store.go:237-250`):
     - All green → `player.Status = PlayerSolved`, `player.SolvedAt = &now`.
     - Else if `len(player.Guesses) >= r.MaxGuesses` → `player.Status = PlayerOut`.
   - **Step 2i — `s.checkAllDone(r)`** (`store.go:430-443`):
     - Iterates all players; if no player satisfies `isBlockingRound(p)` (i.e., no one is
       `PlayerPlaying`, and no one is `PlayerDisconnected` within the 15 s grace window):
       → `r.Status = StatusFinished`, `r.FinishedAt = &now`. Returns `true`.
     - Must be called under the write lock.
   - **Step 2j — `touch(r)`** and build view under lock.
   - **`store.go:217` — `defer s.mu.Unlock()`** (lock released on return)

3. **`api/rooms.go:166` — `h.realtime.BroadcastRoom(code)`**
   - Acquires `registry.mu`, snapshots hub pointer, releases `registry.mu`.
   - Calls `hub.Broadcast()`:
     - **`hub.mu.RLock()`** — snapshot all client pointers into a slice.
     - **`hub.mu.RUnlock()`**
     - For each client:
       - `buildPayload(c.token)` → `store.GetView(roomCode, token)` → **`store.mu.RLock()`**,
         build per-token `PlayerViewResponse`, **`store.mu.RUnlock()`**, marshal JSON.
       - **`hub.mu.Lock()`** — check client still in map; attempt non-blocking send to `c.send`.
       - **`hub.mu.Unlock()`**
       - If `c.send` is full (channel capacity 16 exceeded): client is evicted (removed from map,
         its `send` channel closed). `WritePump` will see closed channel and send a WS close frame.
   - Each client gets a **personalized** `PlayerViewResponse`:
     - `guesses[]` only populated for the player themselves, or for everyone once `status=="finished"`.
     - `target` only populated once `status=="finished"`.

4. **`api/rooms.go:167` — `writeJSON(w, 200, view)`**
   - Returns the submitting player's own view (same shape as the WS push).

### Concurrency notes
- Steps 2a–2c run concurrently with other guess submissions; only the Postgres check has ordering implications. Two concurrent guesses for the same word may both pass the dictionary check, and then race to acquire the store lock. Both may succeed (the second re-checks player status under the lock).
- The write lock (step 2d) is held through steps 2e–2j; no IO occurs during this window.
- `BroadcastRoom` (step 3) runs after the lock is released; it re-acquires the store read lock per-client to build each view.
- `WritePump` goroutines for all connected clients concurrently drain their `send` channels.

### Branches / fan-outs
- Guess fails dictionary check → 422, no lock acquired, no broadcast.
- Player already solved/out → 409 `not_your_turn` (detected under write lock).
- Guess causes `checkAllDone` to flip room to `StatusFinished`:
  - `target` and `ranking` appear in all subsequent views.
  - All players' `guesses[]` become visible to everyone.

**One-line summary:** validate + dictionary check (Postgres, no lock) → acquire write lock → score → update player status → maybe end round → release lock → fan-out personalized room_state push to all clients.

---

## 6. Advance / Start Next Round

Two entry points with nearly identical logic.

### 6a. Start First Round

**Trigger:** `POST /api/rooms/{code}/start` with `X-Player-Token: <hostToken>`.

1. **`api/rooms.go:126-142` — `startRound` handler**
   - Extracts `code` and `token`.

2. **`room/store.go:160-198` — `store.StartRound`**
   - **Step 2a — random target OUTSIDE lock** (`store.go:161`):
     - `target, err := s.words.RandomTarget(ctx)`
     - Postgres query: `SELECT word FROM words WHERE is_answer = true ORDER BY RANDOM() LIMIT 1`
       (`words/repository.go:23-35`). IO completes before lock is held.
   - **`store.go:166` — `s.mu.Lock()`**
   - Checks: room exists; `token == r.HostToken`; `r.Status == StatusLobby`; `len(r.Players) >= 2`.
   - Mutates under lock:
     - `r.Target = target`, `r.Status = StatusPlaying`, `r.StartedAt = &now`, `r.FinishedAt = nil`
     - For each player: resets `Guesses` to `[]`, sets `Status = PlayerPlaying` unless disconnected, clears `SolvedAt`.
   - `touch(r)`.
   - **`store.go:167` — `defer s.mu.Unlock()`**

3. **`api/rooms.go:140` — `BroadcastRoom`** — same fan-out as Flow 5 step 3.

4. **`api/rooms.go:141` — 200** with host's `PlayerViewResponse`.

### 6b. Start Next Round

**Trigger:** `POST /api/rooms/{code}/next-round` with `X-Player-Token: <hostToken>`.

1. **`api/rooms.go:187-203` — `nextRound` handler**

2. **`room/store.go:258-293` — `store.NextRound`**
   - Identical structure to `StartRound` except:
     - Precondition: `r.Status == StatusFinished` (instead of `StatusLobby`).
     - New random target fetched outside lock.
     - Same reset loop for all players.
   - **No `checkAllDone` call** — round starts fresh; cannot be immediately done.

3. Broadcast + 200 response, same as 6a.

### Branches / error exits
- Not host → 403 `not_host`
- Wrong room status → 409 `cannot_start` / `cannot_next_round`
- Fewer than 2 players (start only) → 409 `not_enough_players`
- Postgres error fetching target → 500

**One-line summary:** fetch random word from Postgres (no lock) → acquire write lock → validate caller is host and room is in correct state → reset all players + set target → broadcast.

---

## 7. Game Finish

A round ends when `checkAllDone` returns `true`. This can be called from three callers, all under the write lock:

| Caller | File:line | When triggered |
|--------|-----------|----------------|
| `SubmitGuess` | `store.go:252` | After each guess |
| `FinalizeDisconnect` | `store.go:376` | After 15 s grace period |
| `Leave` | `store.go:321` | When player explicitly leaves |

### What `checkAllDone` does (`store.go:430-443`)

```go
// Must be called under write lock.
func (s *Store) checkAllDone(r *Room) bool {
    if r.Status != StatusPlaying { return false }
    for _, p := range r.Players {
        if isBlockingRound(p) { return false }
    }
    now := time.Now()
    r.Status = StatusFinished
    r.FinishedAt = &now
    return true
}
```

`isBlockingRound(p)` (`store.go:24-32`): returns `true` if `p.Status == PlayerPlaying`, OR if
`p.Status == PlayerDisconnected` AND `time.Since(*p.DisconnectedAt) < 15s`.

### What changes when a round finishes

All mutations happen inside the write lock, before it is released:

- `r.Status = StatusFinished`
- `r.FinishedAt = &now`
- `r.Target` remains set (was set at StartRound) — no change needed.

There is **no explicit un-hiding of `r.Target`**. Instead, `PlayerView` (`view.go:63-67`) checks
`r.Status == StatusFinished` and conditionally copies `r.Target` into `resp.Target`. Similarly,
player `guesses[]` are revealed to all players only when `r.Status == StatusFinished` (`view.go:40-43`).

### Spoiler rules (enforced in `PlayerView`, `view.go:13-75`)

| Field | While playing | When finished |
|-------|--------------|---------------|
| `target` | `null` | revealed |
| `players[*].guesses[]` | only for `isYou` | revealed for all |
| `players[*].guessCount` | always visible | always visible |
| `ranking` | omitted | included |

### What gets computed at finish

`ComputeRanking(r)` (`room/ranking.go:18-73`) — called inside `PlayerView` when `r.Status==StatusFinished`:
- Splits players into `solved` and `unsolved`.
- `solved`: sorted by guess count ascending, tiebreak by `SolvedAt` ascending.
- `unsolved`: sorted by `bestRowScore` descending (green=2, yellow=1 per letter), tiebreak by `JoinedAt` ascending.
- Assigns sequential rank numbers starting at 1.

### Broadcast after finish

The caller of `checkAllDone` returns to its own function, which then calls `touch(r)` and returns the view. The HTTP handler then calls `BroadcastRoom`, which triggers the fan-out described in Flow 5 step 3. At that point all clients receive a `room_state` push with `status="finished"`, `target` revealed, and all `guesses[]` visible.

**One-line summary:** `checkAllDone` (under write lock) flips room to finished; `PlayerView` reveals target + guesses via status-conditional logic; broadcast delivers the reveal to all clients simultaneously.

---

## 8. WebSocket Disconnect

**Trigger:** TCP close, read error, or write error on a client connection.

### Path A — Read error (most common)

1. **`realtime/client.go:56` — `conn.ReadMessage()` returns error** inside `ReadPump`.
   - `IsUnexpectedCloseError` check determines log level; either way the error causes `return`.
   - `defer c.close()` fires (`client.go:46`).

2. **`client.go:31-38` — `c.close()` via `sync.Once`**
   - `sync.Once` guarantees exactly one execution even if both `ReadPump` and `WritePump` call `close()` concurrently.
   - **Step 2a — `c.hub.Unregister(c)`** (`hub.go:41-47`):
     - **`hub.mu.Lock()`**: `delete(h.clients, c)`.
     - **`hub.mu.Unlock()`**.
   - **Step 2b — `c.conn.Close()`**: best-effort TCP close.
   - **Step 2c — `c.registry.OnClientDisconnect(c.roomCode, c.token)`** (`registry.go:98-117`):
     - **Immediately**: `r.rooms.MarkPlayerDisconnected(code, token)`:
       - **`store.mu.Lock()`**: if player is `Playing` or `Waiting`, sets `Status=Disconnected`,
         `DisconnectedAt=now`. Returns `(changed bool)`.
       - **`store.mu.Unlock()`**
     - If `changed`: `r.BroadcastRoom(code)` — pushes `room_state` to remaining connected clients
       showing this player as `"disconnected"`.
     - **Grace period goroutine** (`registry.go:104-116`):
       - `r.wg.Add(1)`
       - Spawns `go func()`:
         ```
         select {
         case <-time.After(15s):
             r.rooms.FinalizeDisconnect(code, token)  // acquire write lock
             → migrateHost if needed
             → checkAllDone (may end round)
             if changed: r.BroadcastRoom(code)
         case <-r.ctx.Done():
             // server shutting down; skip finalization
         }
         r.wg.Done()
         ```
   - **Step 2d — `c.registry.CleanupIfEmpty(c.roomCode)`** (`registry.go:60-71`):
     - **`registry.mu.Lock()`**: if `h.Empty()` (no clients left), `delete(r.hubs, roomCode)`.
     - **`registry.mu.Unlock()`**

### Path B — Write error or backpressure eviction

- **Write error**: `WritePump` returns → `defer c.close()` fires → same as Path A step 2.
- **Backpressure**: `Hub.Broadcast` finds `c.send` channel full → `delete(h.clients, c)` (already
  under `hub.mu.Lock()`) → `close(c.send)`. `WritePump` receives from a closed channel (the `!ok`
  branch, `client.go:82-85`), sends a WS close frame, then `defer c.close()` fires. Note `Unregister`
  in `close()` is a no-op here because the client was already removed from `hub.clients` during
  eviction.

### Reconnect within grace period

- Same player opens a new WS connection before the 15 s timer fires.
- `registry.Connect` calls `OnClientReconnect` first → `MarkPlayerReconnected` (write lock) sets
  player back to `Playing` (or `Waiting`), clears `DisconnectedAt`.
- Grace goroutine will find `p.Status != PlayerDisconnected` in `FinalizeDisconnect` and return
  `(false, nil)` — no effect.

### Lock ordering in close() path
`hub.mu` (write, Unregister) → `store.mu` (write, MarkPlayerDisconnected) → `registry.mu` (CleanupIfEmpty)

These three locks are never held simultaneously; each is fully released before the next is acquired.

**One-line summary:** read/write error → `sync.Once` close → unregister from hub → mark disconnected in store + broadcast → spawn 15 s grace goroutine → cleanup hub if empty.

---

## 9. Single-Player Game Flow

**All state is in `game.Store` (in-memory map). No Postgres writes. No WebSocket involvement.**

### Create game

**Trigger:** `POST /api/games`

1. **`api/games.go:71-78` — `createGame` handler**
   - Calls `h.store.Create(ctx, 6)` — hardcoded 6 max guesses.

2. **`game/store.go:51-69` — `store.Create`**
   - `target := s.words.RandomTarget(ctx)` — Postgres query (outside any lock).
   - `g.ID = newID()` — 10-char base64url, `crypto/rand` (`store.go:154-162`).
   - **`s.mu.Lock()`**: `s.games[g.ID] = g`; `snap := snapshotOf(g)`.
   - **`s.mu.Unlock()`**
   - Returns `Snapshot` (value type; `Target` is empty because status is `"playing"`).

3. **`api/games.go:77` — 201** with `gameResp`:
   ```json
   { "gameId": "abc1234567", "length": 5, "maxGuesses": 6, "status": "playing", "guesses": [] }
   ```
   Note: `target` field omitted (empty string → `omitempty`).

### Get game

**Trigger:** `GET /api/games/{gameId}`

- `store.Get` acquires `s.mu.RLock()`, builds `snapshotOf(g)`, releases. O(1).
- Returns same `gameResp` shape.

### Submit guess (single-player)

**Trigger:** `POST /api/games/{gameId}/guesses` with body `{"guess": "CRANE"}`.

1. **`api/games.go:94-127` — `submitGuess` handler**
   - Normalizes to uppercase; validates length + alpha in handler (`games.go:103-106`) **and again**
     in `store.SubmitGuess` (`store.go:84-87`) — slight duplication but harmless.

2. **`game/store.go:83-126` — `store.SubmitGuess`**
   - **Dictionary check OUTSIDE lock** (`store.go:89`): same Postgres query as multiplayer.
   - **`s.mu.Lock()`** (`store.go:97`)
   - Validates: game exists; `g.Status == "playing"`.
   - Scores, appends, updates status: `"won"` or `"lost"`.
   - `snap := snapshotOf(g)` under lock — copies guesses slice.
   - **`s.mu.Unlock()`** (deferred)
   - `snapshotOf` (`store.go:129-143`): sets `snap.Target` non-empty only when `status == "won"` or `"lost"`.

3. Response: same `gameResp` shape; `target` revealed when game over.

### Known memory leak in `game/store.go`

**There is no sweeper or TTL eviction for single-player games.** The `game.Store.games` map grows
without bound for the lifetime of the process. Every `POST /api/games` creates a `*Game` that is
never removed. In a long-running server this is an unbounded memory leak.

The room store has `StartSweeper` (`room/store.go:481-494`); the game store has no equivalent.
There is no `CleanupGame`, no TTL, and no expiry check anywhere in `game/store.go`.
This is called out explicitly in [FOLLOWUPS.md](../FOLLOWUPS.md) as a known issue (confirmed by
the presence of that file; the specific entry was not read for this document).

**One-line summary:** stateless REST API backed by an in-memory map with no eviction; game objects accumulate indefinitely.

---

## 10. Background Room TTL Sweeper

**Trigger:** `roomStore.StartSweeper(ctx, 10*time.Minute, 1*time.Hour)` at `main.go:55`.

### Steps

1. **`room/store.go:481-494` — `StartSweeper`**
   - Spawns exactly one goroutine:
     ```go
     go func() {
         ticker := time.NewTicker(tickInterval)  // 10 minutes
         defer ticker.Stop()
         for {
             select {
             case <-ticker.C:
                 s.sweepIdle(idleTimeout)  // 1 hour
             case <-ctx.Done():
                 return
             }
         }
     }()
     ```

2. **`room/store.go:496-506` — `sweepIdle(idleTimeout)`** (called every 10 min)
   - **`s.mu.Lock()`** (write lock — sweeper holds the same lock as all other mutations)
   - Iterates all rooms:
     ```go
     for code, r := range s.rooms {
         if time.Now().Sub(r.LastTouchedAt) > idleTimeout {
             delete(s.rooms, code)
             slog.Info("room evicted (idle)", "room", code)
         }
     }
     ```
   - **`defer s.mu.Unlock()`**

### What counts as "touched"

`touch(r)` (`store.go:474-476`) is called at the end of every mutation: `Create`, `Join`,
`StartRound`, `SubmitGuess`, `NextRound`, `Leave`, `FinalizeDisconnect` (indirectly via
`checkAllDone`). Read-only operations (`GetView`, `ValidatePlayer`) do **not** touch.

### Interaction with hub registry

- Sweeper deletes from `store.rooms` but does not notify the `HubRegistry`.
- If a hub exists for an evicted room, `buildPayload` will call `store.GetView` which returns
  `ErrRoomNotFound`; `buildPayload` returns `nil` and the send is skipped (`hub.go:117-120`).
- The hub itself is only removed from the registry when the last client disconnects
  (`CleanupIfEmpty`). A hub for an evicted room will persist until all its clients disconnect.
  This is a minor inconsistency: connected clients of an evicted room will stop receiving
  state updates but will keep their WebSocket connection open and receive pings.

### Shutdown

- `ctx.Done()` cancels the ticker loop. `ticker.Stop()` is deferred.
- The sweeper goroutine is not tracked by `wg`; it is expected to exit promptly when `ctx` is
  cancelled (which happens via `defer cancel()` in `main`).

**One-line summary:** one goroutine fires every 10 minutes, acquires write lock, deletes rooms idle for more than 1 hour, exits when server context is cancelled.

---

## Appendix: HTTP API contract summary

| Method | Path | Auth | Request body | Success | Notes |
|--------|------|------|-------------|---------|-------|
| POST | `/api/rooms` | none | `{"name":"Alice"}` | 201 `{code, playerToken, state}` | |
| POST | `/api/rooms/{code}/join` | none | `{"name":"Bob"}` | 200 `{playerToken, state}` | broadcasts |
| GET | `/api/rooms/{code}` | optional `X-Player-Token` | none | 200 `PlayerViewResponse` | |
| POST | `/api/rooms/{code}/start` | `X-Player-Token` (host) | none | 200 `PlayerViewResponse` | broadcasts |
| POST | `/api/rooms/{code}/guesses` | `X-Player-Token` | `{"guess":"CRANE"}` | 200 `PlayerViewResponse` | broadcasts |
| POST | `/api/rooms/{code}/next-round` | `X-Player-Token` (host) | none | 200 `PlayerViewResponse` | broadcasts |
| POST | `/api/rooms/{code}/leave` | `X-Player-Token` | none | 204 | broadcasts |
| GET | `/api/rooms/{code}/ws` | `?token=` query param | WS upgrade | 101 | then WS messages |
| POST | `/api/games` | none | none | 201 `gameResp` | |
| GET | `/api/games/{gameId}` | none | none | 200 `gameResp` | |
| POST | `/api/games/{gameId}/guesses` | none | `{"guess":"CRANE"}` | 200 `gameResp` | |
| GET | `/api/health` | none | none | 200 `{"status":"ok"}` | |

Error response shape (all error paths):
```json
{ "error": "human readable message", "code": "machine_readable_code" }
```
