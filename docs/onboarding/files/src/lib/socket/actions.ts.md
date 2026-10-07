# `src/lib/socket/actions.ts`

## What This File Is For
This file registers all Socket.IO board-event handlers and translates socket messages into service calls and broadcasts.

## Why This File Matters
It is the realtime command boundary where optimistic client actions become authoritative server-side mutations and where conflict responses are distributed to collaborators.

## Key Exports / Main Units
- `registerBoardSocket(socket)` (`actions.ts:52`)
  - Takes only the socket; services, presence and identity are imported directly (lines 2-15), so the handlers cannot be unit-tested without module mocking.
  - Installs handlers for board join/leave/heartbeat, moves, updates, create/archive/restore, templates, and permission updates.
- `roomName(boardId)`
  - Canonical room identifier helper.
- `startPresencePurgeLoop(io)`
  - Starts periodic inactive-presence updates.

## How It Works
- On connection, resolves the actor once via `getSessionUser()` (line 53), which reads `next/headers`. A socket callback has no Next request context, so this call is expected to reject; `server.ts:35` does not catch it (not executed in this review - verify first when running the app).
- `board:join`
  - Sets `lastKnownBoard`, joins the room (line 68) and touches presence (70-78) **before** loading the snapshot (80), which is the only membership check. If the load throws, the socket stays in the room and keeps receiving that board's broadcasts, and the rejection is unhandled. On success it emits `board:state`, `presence:change`, an optional `board:events-delta` if the client reports an older version (84-87), and `board:joined`.
- `board:move-card`, `card:update`, `card:create`, `card:archive`, `card:restore`
  - Delegate to board service and broadcast `board:event` with payloads; also emit `board:event:ack`.
- On `DomainConflictError`, emits `board:error` with both server/client version numbers.
- `board:heartbeat`
  - No membership check (104-116): updates presence for whatever `boardId` the payload names and broadcasts `presence:change` to that room.
- `board:leave` and disconnect
  - Remove presence and notify room changes.

## How It Connects To Other Files
- Uses `src/lib/services/board-service.ts` for mutations and snapshots.
- Uses `src/lib/presence/manager.ts` for real-time user presence state.
- Uses auth from `src/lib/services/auth.ts`.
- Emits/receives events handled by `src/hooks/useBoardSocket.ts`.

## Important Design Choices
- Types the socket contract with `ClientToServerPayloads` (lines 18-50). These are compile-time types only - they do not validate what a client actually sends.
- Uses room-scoped broadcast to limit updates to relevant collaborators.
- Sends both immediate ack and broadcast so sender can reconcile quickly.
- Emits presence changes on join/leave/heartbeat plus periodic purge.

## Things A Junior Dev Should Notice
- `board:join` sends both snapshot and delta in the same connect flow.
- `board:error` is emitted only by `board:move-card`: for "Card not found" (124-130) and for `DomainConflictError` (159-167). Its `catch` silently returns on any other error. Every other handler has no `try` at all, so service errors (including a viewer's "Permission denied") become unhandled promise rejections and the client hears nothing.
- `fromOrder` is emitted as empty string in move events created here, so consumer code should avoid depending on it.
- `board:move-card` loads snapshot first to validate source column membership before service call.

## Code Review Lens
- Correctness risks: no handler validates its payload (`zod` is a dependency but imported nowhere in `src/`). `card:update` dereferences `payload.patch.dueAt` (175) and throws on a missing `patch`; it also passes `patch` typed `any` (173).
- Edge cases: disconnect cleanup depends on finally-like disconnect event firing reliably.
- Maintainability: large handler map can grow; extract handlers as separate functions when adding features.
- Error handling: not all branches uniformly return after conflict handling.
- Security: role checks are service-level, but payload IDs and board IDs still need sanity constraints.

## Common Change Scenarios
- Add a new board event (e.g., comment created)
  - Add input type, auth/membership checks, persistence, and broadcast shape together.
- Harden heartbeat payload
  - Add schema validation and backpressure for high-frequency updates.
- Improve error payloads
  - Include operation codes but keep user-facing and internal fields separate.
- Add audit logs for socket failures
  - Add contextual logs with boardId and actorId.

## Suggested Exercises
- Trace conflict handling from `board:move-card` through `DomainConflictError` and client refresh path.
- Add a guard for malformed `cardId`/`boardId` before hitting service methods.
- Identify all events that mutate state and group them for a permissions audit.
- Compare emitted payload fields against expected reducer logic in client handlers.

## Observed Facts vs Inference
- Observed from code: this handler file both validates session state and orchestrates broadcasting through Socket.IO.
- Inference / likely intent: consistency over strict event schema validation to keep implementation speed high while the protocol is still stabilizing.

