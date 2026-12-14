# PatchIt! Technical White Paper

**Technical report on the design and inner workings of PatchIt!**
Repository: `Wardaya-Club-of-Digital-Enthusiats/PatchIt`
Report scope: implementation present at repository commit `345fc99`

## Executive summary

PatchIt! is a browser-based, real-time JavaScript debugging competition. Players enter a shared lobby, mark themselves ready, receive the same five-minute match, and independently repair a sequence of JavaScript functions. A successful solution earns one point and advances only that player's challenge index. Firebase Realtime Database distributes room and player state, while an isolated Web Worker executes submitted code and verifies it against JSON-defined test cases.

The repository provides two challenge sources:

- **Local challenge mode**, enabled by default, which cycles through eight hand-authored challenge templates.
- **AI challenge mode**, activated by setting `VITE_USE_LOCAL_CHALLENGES=false`, which requests structured challenges from Groq's OpenAI-compatible API and validates them before publication.

The application is implemented with SolidJS and Vite, with an optional Tauri 2 wrapper for desktop packaging. The shipped source is a functional development prototype: the main gameplay, synchronization, challenge generation, and execution mechanisms are implemented, while post-match AI analysis and production build/deployment hardening remain incomplete.

## 1. System purpose

The product addresses a learning problem created by repeated AI-assisted code repair: when code fails, a user may resend the broken program to a model instead of understanding and correcting the defect. PatchIt! converts debugging into a short competition intended to encourage direct inspection, hypothesis testing, and rapid validation.

The gameplay loop is:

1. Create or join a lobby with a five-character room code.
2. Configure a display name and lobby capacity.
3. Mark all players ready.
4. Generate and distribute a challenge pool.
5. Run JavaScript solutions in a worker against test cases.
6. Score a challenge only after every test passes.
7. Advance to the next challenge and add one point.
8. When the match timer expires, show a ranked leaderboard and rematch controls.

## 2. High-level architecture

```text
+----------------------+       +--------------------------------+
| SolidJS screen shell |       | Firebase Realtime Database     |
| Welcome / Lobby      |------>| rooms/{code}/                  |
| Play / Game over     |  sync |   host, players, timer, pool   |
+----------+-----------+       +----------------+---------------+
           |                                    ^
           | challenge execution                | room updates,
           v                                    | transactions,
+----------------------+                        | subscriptions
| Web Worker sandbox   |                        |
| execute + test       |                        |
| console capture      |                        |
+----------+-----------+                        |
           |                                    |
           +---------------+--------------------+
                           |
             +-------------v--------------+
             | Challenge generation       |
             | - local JSON templates     |
             | - Groq OpenAI-compatible API
             | - structured schema        |
             | - worker validation        |
             +----------------------------+
                           |
             +-------------v--------------+
             | Optional Tauri 2 shell     |
             | - native window            |
             | - Rust entry and build     |
             +----------------------------+
```

### 2.1 Frontend framework

The frontend uses SolidJS with TSX. `src/index.tsx` owns a single screen signal and switches among:

- Welcome
- Lobby
- Play
- Game over

A persistent MatrixRain canvas is rendered behind the screens. It is hidden while the play screen is active.

Global gameplay state is held partly in SolidJS signals and partly on `window`:

- Screen state is in `src/index.tsx`.
- Room, player, database, and AI-client references are in `src/main.ts` and `src/global.d.ts`.
- The active challenge, source editor contents, timer, and match state are in `src/play/index.tsx`.

## 3. Data model

The application defines two primary data structures.

### 3.1 Player

Each entry under `rooms/{room_code}/players/{random_player_id}` contains:

| Field | Purpose |
|---|---|
| `name` | Display name |
| `ready` | Lobby or rematch readiness |
| `code` | Last local source written by the player |
| `challenge_index` | Index of the player's current challenge |
| `score` | Number of successfully completed challenges |
| `last_completed_at` | Completion timestamp |

Player IDs are random 10-character alphanumeric strings generated locally. They are session identifiers, not authenticated user identities.

### 3.2 Room

The room root contains:

| Field | Purpose |
|---|---|
| `host` | Player ID responsible for game start and rematch |
| `max_player_count` | Lobby capacity |
| `current_player_count` | Number of connected players |
| `players` | Player records |
| `playing_now` | Whether a match is active |
| `start_time` | Match start timestamp |
| `finish_time` | Match end timestamp |
| `challenge_pool` | Shared ordered challenge array |
| `generation_status` | AI pool-generation lock: `idle` or `generating` |

### 3.3 Challenge

A challenge contains a title, behavior description, function name, broken source, reference solution, normalized difficulty from 1 to 100, and three to six test cases. Test input and expected output are strings containing valid JSON, allowing the runner to deserialize and evaluate arbitrary JSON-compatible values.

## 4. Lobby and room lifecycle

### 4.1 Room creation

Creating a lobby generates a 5-character uppercase room code. The host writes the initial room document, including an empty player map and a shared challenge pool placeholder, then adds itself to the lobby.

### 4.2 Room joining

Joining is a read followed by a state update:

1. Read `rooms/{code}` once.
2. Reject the join if the room is missing or full.
3. Store the database reference and room snapshot locally.
4. Increment `current_player_count`.
5. Add the player's initial player record.
6. Subscribe to the complete room with `onValue`.

### 4.3 Presence and host transition

There is no server-side presence system or authenticated session. A page leave operation decrements the player count and removes the player's record. If the host leaves:

- The room is deleted when the host is the last player.
- Another remaining player becomes host if players remain.

This is a best-effort client-side cleanup. It does not persist across crashed tabs or abrupt browser shutdown unless cleanup executes.

### 4.4 Ready and start protocol

Players toggle their `ready` field. The host monitors room updates and starts the match when every player is ready. `start_game` also prevents duplicate starts through a local `is_starting_game` guard and rejects a room already marked `playing_now`.

## 5. Match lifecycle

The match lasts five minutes (`MATCH_DURATION_MS = 300,000` milliseconds).

The host:

1. Generates or retrieves an initial pool of six challenges.
2. Resets all player readiness, code, challenge index, score, and completion timestamp fields.
3. Records start time and finish time.
4. Publishes `challenge_pool`.
5. Sets `playing_now=true`.

Database subscriptions transition each client to the play screen. A timer started on each play screen calculates remaining time from the shared `finish_time`, not from a client-maintained countdown, and switches to game over at or after zero.

Every second, the local play loop writes the player's editor contents to Firebase. This gives the room a recoverable in-progress source record, though it is not a synchronized cursor or collaborative editor.

## 6. Challenge delivery

### 6.1 Local mode

Local mode is the default. It rotates through `src/play/challenges.json`, an array of eight challenge templates. `build_local_challenge_batch`:

- Reuses a template using modulo indexing.
- Clones test-case input arrays.
- Appends a pool position to the template ID.

This guarantees deterministic availability and does not require an API key.

### 6.2 AI mode

AI mode is enabled with `VITE_USE_LOCAL_CHALLENGES=false`. The browser constructs an OpenAI-compatible client for Groq's API and requests `openai/gpt-oss-120b`.

The request asks the model for:

- A one-function JavaScript problem
- Broken code and a correct solution
- A target difficulty
- Three to six JSON test cases
- Pure JavaScript without browser APIs or dependencies

The response is constrained by a JSON schema, but the application still performs additional runtime validation.

## 7. Challenge validation and generation safety

Every AI challenge passes three layers of validation:

1. **Shape validation** checks required text, valid identifiers, test-case structure, JSON encoding, distinct broken and solution source, and difficulty bounds.
2. **Reference-solution execution** runs the proposed solution in a worker and requires every test to pass.
3. **Broken-code execution** runs the proposed broken source and requires at least one test to fail or execution to throw.

If one attempt fails, generation retries up to three times. An initial batch generates six challenges sequentially. This is intentionally conservative, but it can create noticeable lobby latency because AI requests and worker validation happen in the browser before `playing_now` becomes true.

The target difficulty is a global SolidJS signal with a default of 5. The repository exports the signal and setter, but no welcome or lobby control currently exposes the setter to a player. AI mode therefore requests low-difficulty challenges unless application code changes the signal internally.

## 8. Code execution subsystem

Submitted JavaScript does not execute on the main thread or in Firebase. It is serialized into a Blob and created as a Web Worker.

The worker:

1. Parses test arguments with `JSON.parse`.
2. Parses expected results with `JSON.parse`.
3. Builds a `new Function` wrapper around the submitted source.
4. Locates the exact challenge function name.
5. Executes each test in sequence.
6. Supports asynchronous solutions through `await solution(...inputArgs)`.
7. Performs structural deep equality between actual and expected values.
8. Posts test results or execution errors back to the UI.

Console APIs are replaced with worker message proxies for `log`, `info`, `warn`, `error`, and `clear`.

The UI terminates a worker after 2.5 seconds of no completion, preventing ordinary infinite loops and unresolved asynchronous behavior from blocking the browser indefinitely. The execution environment is isolated from the SolidJS UI but is still JavaScript code running in the user's browser.

The Blob runner reduces main-thread impact, but the worker boundary is not a security sandbox for hostile code. A browser worker can consume resources or attempt APIs permitted to it; a trusted, closed challenge set or a hardened server-side runner is required for adversarial execution.

## 9. Scoring and challenge advancement

The run button remains disabled while a challenge is advancing or the match is complete.

After all tests pass:

1. The client verifies the local match has not expired.
2. It checks that the passing challenge is still the player's current challenge.
3. It ensures shared pool capacity.
4. It starts a Firebase transaction on the player's record.
5. The transaction verifies the challenge index is unchanged.
6. The transaction increments `score`, advances `challenge_index`, records `last_completed_at`, and replaces `code` with the next broken challenge.

The challenge-index check and transaction provide idempotency against repeated submissions. Two successful submissions for the same challenge cannot ordinarily score twice because only the first transaction sees the original challenge index.

### 9.1 Pool refill

The pool starts with six challenges. When an advancing player approaches the end of a pool:

- AI mode uses a Firebase `generation_status` transaction as a generation lock.
- One player appends four AI-generated challenges.
- A second pool transaction appends only if the latest pool is still near exhaustion.
- Local mode appends four local challenges in a pool transaction.

This design reduces duplicate work across clients. It is cooperative rather than authoritative: failures, stale snapshots, and disconnected generators can leave the next challenge temporarily unavailable.

## 10. Multiplayer synchronization

Firebase `onValue` is the application's primary synchronization mechanism. Every room mutation produces a complete room snapshot, and `update_room` applies snapshot state to SolidJS signals.

State transitions include:

- Lobby snapshot plus `playing_now=false`: remain in lobby.
- Lobby snapshot plus `playing_now=true`: enter play and synchronize the challenge.
- Play snapshot: update challenge and timer state.
- Game-over snapshot plus `playing_now=true`: return to play for a rematch.
- Game-over snapshot plus all players ready: host starts a rematch.
- Room deletion: clear the local room and return to welcome.

Each client maintains independent UI and timer state, so clock accuracy depends on shared room timestamps and the host-remitted room update. Firebase networking is not a lockstep simulation.

## 11. Presentation and interaction

The visual design uses a black-and-purple terminal aesthetic. `MatrixRain` uses a canvas and a 20-pixel character grid. Its animation interval is 50 milliseconds, unless the browser reports reduced-motion preference.

The play screen uses a two-column workspace:

- **Left:** timer, score, challenge number, title, behavior, and first test.
- **Right:** line-numbered source editor, run control, test-results panel, and console output.

The editor implements:

- Tab insertion and selected-line indentation
- Syntax highlighting through tokenization
- Scroll synchronization between text and gutter
- Split-pane resizing
- Inline error line indication
- Tab selection for test cases and console output

The game-over view sorts all connected players by descending score, breaks ties by name, and offers a rematch readiness meter. AI mistake analysis is present as a UI tab but is explicitly marked as coming soon.

## 12. Desktop packaging

The Tauri Rust entry creates a Tauri application and optionally installs the Tauri log plugin in debug builds. The desktop shell has no application-specific Rust commands or IPC API. It is primarily a native wrapper around the same web frontend.

The Tauri configuration sets an 800-by-600 window and targets all bundle types. The frontend development URL is `http://localhost:2314`, using Vite's strict port configuration.

## 13. Security and privacy analysis

### 13.1 API credentials

The README instructs developers to provide `VITE_API_AI_KEY`. Vite injects `VITE_*` values into browser JavaScript. The OpenAI-compatible client is configured with `dangerouslyAllowBrowser: true`. This is appropriate for a prototype but means every user can inspect the key shipped to the browser. AI API credentials intended for the browser should be rate-limited and scoped, or replaced by a server-side proxy.

### 13.2 Firebase configuration

Firebase's API key and project identifiers are present in `src/main.ts`. Firebase web configuration values identify a project but are not secret; authorization still depends on Firebase rules and service configuration.

The repository contains `database.rules.json` with:

```json
{ ".read": false, ".write": false }
```

This configuration fails closed and will not permit the room operations implemented by the browser unless deployed rules are changed separately or the hosted project uses a different rule set. It is safer than permissive rules, but it does not match the application's required writes.

### 13.3 Identity and authorization

The random player ID is client generated and has no authentication or ownership proof. A malicious client can mutate documented room paths if database rules are made permissive, and host identity is not cryptographically enforced. A production implementation should use Firebase Authentication, server-mediated room creation, validated database rules, and host/participant authorization.

### 13.4 Challenge execution

Worker isolation improves responsiveness and prevents a simple synchronous loop from blocking the UI. It does not provide process-level resource isolation or protect against all denial-of-service techniques. Server-side execution in a constrained runtime would be preferable for public competition.

## 14. Reliability and resilience

The implementation has several robustness mechanisms:

- Match and challenge transactions prevent repeated challenge scoring.
- Worker and generation timeouts bound execution.
- AI generation rejects malformed or invalid challenges.
- Pool refill is locked and conditionally appended.
- Host removal is handled and game state is cleared on room deletion.
- Lobby full/error states provide user-facing feedback.

The primary unresolved reliability risks are:

- **No reconnect recovery for room cleanup:** abrupt disconnect may leave stale player counts.
- **No authenticated identity:** room ownership can be spoofed by a valid Firebase client.
- **Database rules mismatch:** the checked-in rules deny every read and write.
- **No AI fallback:** AI batch failure occurs before `playing_now` is set.
- **No challenge-pool eviction:** pools grow as players complete challenges.
- **Stale snapshots:** several operations read `window.room_snapshot` rather than the latest database transaction.
- **No test suite:** `npm test` is an explicit placeholder.
- **No build script:** `package.json` has `dev` and `tauri`, but no `build` script.
- **Tauri path mismatch:** Tauri's `frontendDist` is `../src`, while Vite builds to the default `dist` directory and `beforeBuildCommand` calls the missing build script.
- **Legacy server file:** `main.js` expects a missing `public/index.html`, `public/index.css`, and `public/index.js`; the primary entry is Vite at `index.html`.

## 15. Deployment model

The development path is Vite:

```text
index.html
  -> src/main.ts
  -> src/index.tsx
  -> screen modules
```

The Firebase CLI configuration (`firebase.json`) associates the project with `database.rules.json`. The root `dist` directory contains a prior Vite build, but package scripts do not currently provide a repeatable build command.

The practical stabilization sequence is:

1. Add `build: vite build` and a type-check script.
2. Configure Tauri `frontendDist` to `../dist`.
3. Serve or deploy the Vite build rather than the legacy `main.js` server.
4. Add Firebase rules that authorize only authenticated room operations.
5. Move challenge generation behind a server endpoint.
6. Add worker execution limits and optional server-side verification.
7. Add automated tests for room transitions, transactions, challenge validation, and worker output.

## 16. Future work and implementation boundaries

The repository roadmap names endless or single-player mode, lobby settings, player colors, and bug attacks on match completion. These features are not implemented in the current source.

The game-over AI-analysis tab is also only a placeholder. Implementing it would require storing failed submission source, executing or comparing it with a known solution, and either sending only necessary diagnostic context through a secure backend or presenting a deterministic diff locally.

A multiplayer implementation can evolve through either of two architectures:

- **Short-term:** retain Firebase, add authentication and strict rules, and place AI generation and challenge execution behind an application backend.
- **Long-term:** introduce a stateful matchmaking service with authoritative timer, host election, connection presence, room lifecycle, challenge scheduling, and server-side result verification.

## Conclusion

PatchIt! demonstrates a complete vertical prototype for a competitive debugging game: a lobby, Firebase room synchronization, a timed match, interactive JavaScript editing, worker-based test execution, per-player scoring, pool refilling, and rematch presentation are all represented in source.

Its central technical distinction is the separation of gameplay state from code execution: Firebase coordinates players and challenge indexes, while Web Workers execute and validate source independently of the SolidJS UI. AI generation augments a deterministic local challenge set and enforces both schema and runtime validity before play.

The next engineering stage is production hardening rather than feature expansion: authenticated presence and authorization, secure API boundaries, server-verified execution, repeatable builds, deployed database rules, and automated tests.
