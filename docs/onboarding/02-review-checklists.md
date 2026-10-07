# Code Review Checklists

Each section pairs a review question with what this codebase actually does today, with a `file:line` you can open. Items marked **open** are real defects in the current code; use them as calibration - if your review of a similar change would not have caught them, adjust your checklist. Verified against the source in this repository on 2026-10-06 by reading it; the one item checked by execution is marked **(ran)**. Nothing that needs PostgreSQL, Next.js or Socket.IO was run, because no dependencies are installed.

## Services and transactions

- **Do related writes share one transaction?** `createCard`, `moveCard` and `updateCardDetails` wrap the entity write and `appendBoardEvent(tx, ...)` in `db.transaction` (`src/lib/services/board-service.ts:285`, `399`, `471`). **Open:** `archiveCard`, `restoreCard`, `createTemplate`, `applyTemplate` and `updateRole` issue separate statements on `db` (`appendBoardEvent(db, ...)` at 524, 575, 618, 649, 681). A failure after the first write leaves state with no event.
- **Does the transaction see what it reads?** **Open:** `appendBoardEvent` reads `boards.version` through the module-level `db` (83-87) even when it was handed a transaction, computes `board.version + 1` in JavaScript (92) and writes that constant back (94). Two concurrent mutations can both read N and both write N+1, so two `board_events` rows share a version; there is no unique index on `(board_id, version)` to reject the second. A reconnecting client whose `afterVersion` is N+1 then misses the other N+1 event, because `listAuditLog` filters `gt(version, afterVersion)` (252). The fix is a single `UPDATE boards SET version = version + 1 ... RETURNING version` on `tx`, plus a unique index.
- **Is work done outside the transaction that the transaction depends on?** **Open:** `createCard` reads the last `orderKey` (276-283) before opening its transaction (285), so two concurrent creates in one column can compute the same key. Its last-card query also does not exclude archived cards.
- **Is every version check comparing like with like?** **Open:** `moveCard` compares `expectedBoardVersion` with `card.version` (347-350). The card-version predicate in the UPDATE (408) is the check that actually works.
- **Does every mutation bump the version it should?** **Open:** `archiveCard` and `restoreCard` change the card without touching `cards.version` (513-522, 562-573), so an edit made against the pre-archive version still succeeds.
- **Is every id scoped to the board?** `createCard` verifies the column belongs to the board (269-274). **Open:** `moveCard` does not: it loads the card scoped to the board (343) and queries neighbors scoped to board *and* target column (374-384), but writes `columnId: params.targetColumnId` (403) without checking that column exists on this board. A column id from another board passes the foreign key, and the card then disappears from both boards' snapshots (`loadBoardSnapshot` groups cards by this board's columns, 212-231). **Open:** `restoreCard` accepts `overrideColumnId` unchecked (549-551).
- **What if the requested neighbor is not there?** **Open (ran):** when `targetAfterCardId` is not found in the target column, `left` and `right` both stay `undefined` (386-396) and `rankBetween(undefined, undefined)` returns `getInitialRank()`, which is `"1"` - the same key the first card ever created in a column gets. A copy of the neighbor logic run with `node --experimental-strip-types --test` against the real `src/lib/lexorank/index.ts` confirmed: neighbors `"1"`,`"2"` and an unknown id produce `"1"`. Nothing makes `order_key` unique, so the two cards' order becomes undefined.
- **Does `null` mean "clear"?** **Open:** `updateCardDetails` sets `title: params.patch.title ?? undefined` and the same for `description`, `dueAt`, `isArchived` (475-478). Drizzle omits `undefined` keys from the `SET` list, so an explicit `null` is ignored and a due date or description can never be cleared. The socket handler also turns an *omitted* `dueAt` into `null` (`src/lib/socket/actions.ts:175`), which is harmless only because of this same mapping.

## HTTP routes

- **Do errors map to the right status?** None of the routes catch service errors. `GET /api/boards/:id` (`src/app/api/boards/[boardId]/route.ts:5-10`) lets "Board access denied" escape, so a non-member gets a 500 rather than a 403/404.
- **Is input validated before the service?** `POST /api/boards` checks only `payload?.title` (`src/app/api/boards/route.ts:8-10`). `?afterVersion=abc` on the events route becomes `Number("abc")` = `NaN` (`events/route.ts:11`), which is falsy, so `listAuditLog` silently returns the whole history.
- **Are list endpoints bounded?** `listAuditLog` has no `limit` (`board-service.ts:235-256`); the full event history of a busy board is returned on every reconnect delta.
- **Dead code:** `src/app/api/boards/route.ts:2` imports `loadBoardSnapshot` and never uses it; `GET` (25-27) returns `{ ok: true }`.

## Socket handlers

- **Can the server even resolve who the socket is?** **Open, not run:** `registerBoardSocket` awaits `getSessionUser()` (`src/lib/socket/actions.ts:53`), which calls `headers()` from `next/headers` (`src/lib/services/auth.ts:14`). A Socket.IO connection callback is not a Next.js request, and Next 14's `headers()` requires a request scope, so the expected outcome is a rejection before any handler is registered. `server.ts:35` calls `registerBoardSocket(socket)` without `await` or `.catch`, so that rejection is unhandled. Verify this first when you run the app; the later `elirc/d1` copy fixes it by injecting a handshake-header identity function.
- **Is the payload validated at the boundary?** **Open:** no handler validates anything. `zod` is a dependency but is imported nowhere in `src/`; `ClientToServerPayloads` (18-50) is a TypeScript type and does not exist at runtime. Only `board:join`, `board:leave` and `board:heartbeat` check that `boardId` is present (64, 94, 105). A `card:update` without `patch` throws at line 175 (`payload.patch.dueAt`).
- **Are authorization and transport ordered correctly?** **Open:** no. `board:join` joins the room (68) and records presence (70-78) *before* `loadBoardSnapshot` performs the membership check (80). A non-member who sends `board:join` for any board id stays in that room after the check throws and receives every subsequent `board:event`, including `card:updated` patches with titles and descriptions. `board:heartbeat` (104-116) has no membership check at all, so any socket can inject a presence entry into any board and trigger `presence:change` broadcasts there.
- **What happens when a handler throws?** **Open:** only `board:move-card` has a `try`/`catch` (134-169). Every other async handler (`board:join`, `card:update`, `card:create`, `card:archive`, `card:restore`, both template events, `permissions:update`) lets service errors - including the ordinary `"Permission denied"` a viewer gets - escape as unhandled promise rejections, and the client receives nothing. Under Node's default `--unhandled-rejections=throw` (Node 15+) an unhandled rejection terminates the process unless something installs a handler; no `unhandledRejection` handler exists in this repository. Not run here.
- **Is the client told the truth?** `board:move-card` swallows non-conflict errors without emitting anything (158-168: the `catch` only emits for `DomainConflictError`, then `return`s), so the client's optimistic move is never corrected. Its "Card not found" error sends the same number as both `serverVersion` and `clientVersion` (128-129).
- **Is anyone listening?** **Open:** `board:event:ack` is emitted seven times (157, 193, 214, 227, 242, 261, 273) and never subscribed to in `src/hooks` or `src/components`.
- **Is per-socket state right?** `lastKnownBoard` (54) holds one board, so a socket that joins two boards only has presence removed for the last one on disconnect (56-61).

## Client state

- **Are remote events applied faithfully?** **Open:** `applyRemoteEvent` handles only `card:moved` and inserts at the end of the column (`src/components/board/BoardSurface.tsx:66-78`); create, update, archive, restore and permission events are ignored until a refresh.
- **Does reconnect replay work?** **Open:** the delta is raw audit rows with `type: "card_moved"` in descending version order (`board-service.ts:235-256`); the client matches `"card:moved"` (`BoardSurface.tsx:68`).
- **Is the version sent the version meant?** `useBoardSocket`'s `emit` overwrites any `boardVersion` in the payload with its own ref (`src/hooks/useBoardSocket.ts:103`), which is 0 until the first `board:state`.
- **Is every error a conflict?** All `board:error` events go to `onConflict`, which shows "Conflict: ..." and refetches the board (`BoardSurface.tsx:138-141`).
- **Does undo carry concurrency info?** Undo/redo re-emit `board:move-card` without `expectedCardVersion` (251-257, 277-283), so they bypass the card-version check and always win.

## Identity and permissions

- **Where does identity come from?** Request headers only: `x-user-id`, `x-user-email`, `x-user-name`, `x-user-avatar` (`src/lib/services/auth.ts:15-18`). Anyone who can reach the server can claim any user id.
- **What happens with no identity?** The code upserts a user with the all-zero UUID (`auth.ts:37-55`), so every anonymous caller shares one account - and becomes `owner` of any board it creates.
- **Can a non-owner change roles?** No - `updateRole` requires `owner` (`board-service.ts:666-667`). But an owner can demote themselves or the last owner; nothing prevents a board with no owner.
- **Is the socket server open cross-origin?** `cors: { origin: "*" }` (`server.ts:25`). Combined with header-based identity, any page can drive the API if it can set those headers (browsers will not set custom headers on a plain WebSocket upgrade, but the polling transport and non-browser clients can).

## Background work

- **Can two instances deliver the same webhook?** Yes. `dispatchOutboxEvents` selects due rows with no lock (`src/lib/outbox/dispatcher.ts:13-17`); with two server processes (the setup the Redis adapter is for), both POST the same row. Delivery is at-least-once; receivers must dedupe on the `id` field.
- **Do retries stop?** No maximum attempts and no dead-letter state; backoff caps at 10 minutes (line 45). Non-2xx responses are treated as failures (32-34). There is no request timeout, so one hanging endpoint delays the rest of the batch.
- **Do intervals overlap?** `setInterval` in `server.ts:40-42` fires every 5 s whether or not the previous dispatch finished.
- **Is presence shared?** No - module-level map (`src/lib/presence/manager.ts:8`); behind a load balancer each instance sees only its own sockets' users.

## Tests

- **What is covered?** Nothing. There is no `tests/` directory and no `test` script; `npm run typecheck` (`tsc --noEmit`) is the only automated check.
- **Cheapest first tests:** `src/lib/lexorank/index.ts` has no imports and runs under `node --experimental-strip-types` as-is. `applyBoardFilters` (`src/lib/filter.ts`) is also pure. For the socket layer, `registerBoardSocket` takes only a `socket`, so testing it needs module mocking of `../services/auth` and `../services/board-service`; the `elirc/d1` copy made it injectable instead (`registerBoardSocket(socket, dependencies)`), which is the refactor to copy. Every **open** item above is untested.
