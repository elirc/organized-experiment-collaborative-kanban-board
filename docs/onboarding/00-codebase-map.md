# Codebase Map

A real-time collaborative Kanban board: Next.js 14.2 App Router for pages and a few HTTP routes, a custom Node server that mounts Socket.IO on the same port, Drizzle ORM over PostgreSQL, and optional Redis for the Socket.IO adapter. About 2,670 lines of TypeScript across 30 `.ts`/`.tsx` files. There are no tests and no `test` script (`package.json` has `typecheck`, which runs `tsc --noEmit`).

This repository is an earlier snapshot of the project published as `elirc/d1`. That copy has since fixed several of the defects listed below (socket identity, join-before-authorize, version allocation, patch semantics, move scoping) and adds two test files and an `astraupskill/` course. None of that is in this repository; everything below was checked against the code here.

## Entry points

| Entry | File | What it does |
|---|---|---|
| Process | `server.ts:15-49` | `next({ dev })`, one `http.createServer`, Socket.IO at path `/api/socket.io` with `cors: { origin: "*" }` (line 25), Redis adapter only when `REDIS_URL` is set (28-32), a presence purge loop (38) and an outbox dispatch interval (40-42). `npm run dev` runs `tsx watch server.ts`, not `next dev`. |
| Socket connection | `server.ts:34-36` | Calls `registerBoardSocket(socket)` without awaiting it or catching its rejection. `registerBoardSocket` resolves identity with `getSessionUser()`, which reads `next/headers` - see "Socket identity" below. |
| Board page | `src/app/board/[boardId]/page.tsx:5-11` | Server component: `getSessionUser()` then `loadBoardSnapshot()`, renders `BoardSurface`. |
| HTTP routes | `src/app/api/boards/route.ts` (POST creates a board), `src/app/api/boards/[boardId]/route.ts` (GET snapshot, DELETE returns 501), `src/app/api/boards/[boardId]/events/route.ts` (GET audit log, `?afterVersion=`), `src/app/api/auth/route.ts` (placeholder message) | All mutations other than board creation go over the socket, not HTTP. |

## Layers and the files that own them

- **Client** - `src/components/board/BoardSurface.tsx` keeps a `baseBoard` plus a `useOptimistic` overlay (lines 92-93), emits moves on drag end (179-228), and applies remote events with `applyRemoteEvent` (66-78). `src/hooks/useBoardSocket.ts` owns the socket lifecycle, a 15 s heartbeat (32-44), and a board-version ref that it stamps onto every outgoing payload (103).
- **Transport** - `src/lib/socket/actions.ts` (293 lines): `registerBoardSocket` wires 11 client events plus `disconnect`. No handler validates its payload: `zod` is listed in `package.json` but imported nowhere in `src/`. `ClientToServerPayloads` (lines 18-50) is a compile-time type only.
- **Domain** - `src/lib/services/board-service.ts` (690 lines): `createBoard`, `loadBoardSnapshot`, `listAuditLog`, `createCard`, `moveCard`, `updateCardDetails`, `archiveCard`, `restoreCard`, `createTemplate`, `applyTemplate`, `updateRole`. Every function except `createBoard` starts with `getBoardRoleForUser` (61-65), which throws `"Board access denied"` for non-members.
- **Permissions** - `src/lib/services/permissions.ts` (owner/editor may edit and move; all three roles may "comment", though nothing calls `canComment`) and `membership.ts` (role lookup).
- **Identity** - `src/lib/services/auth.ts`: identity comes from `x-user-*` request headers read through `next/headers` (line 14); there is no session verification. See the review checklist.
- **Persistence** - `src/lib/db/index.ts` throws at import time if `DATABASE_URL` is missing (5-8). `src/lib/db/schema.ts` defines 15 tables; the services touch `users`, `boards`, `board_members`, `columns`, `cards`, `board_events`, `outbox`, `webhook_subscriptions` and `board_templates`. Labels, assignees, checklist items, comments and attachments exist in the schema only. The only unique constraint besides primary keys is `users.email`; in particular there is no unique index on `(board_id, version)` in `board_events` or on card `order_key`.
- **Background work** - `src/lib/outbox/dispatcher.ts` polls undelivered `outbox` rows and POSTs them; `src/lib/presence/manager.ts` is a module-level in-memory map.

## How data flows

- **Read:** page or `GET /api/boards/:id` -> `loadBoardSnapshot` (`board-service.ts:172-233`) -> role check, board row, non-archived columns, non-archived cards -> cards grouped by column in memory.
- **Mutation (move):** drag end (`BoardSurface.tsx:179`) -> `emit("board:move-card")` -> handler (`actions.ts:118-170`) reloads the snapshot to find the source column -> `moveCard` (`board-service.ts:322-439`) -> card UPDATE guarded by `version` + `appendBoardEvent(tx)` in one transaction -> `board:event` to the room, `board:event:ack` to the sender.
- **Version allocation:** `appendBoardEvent` (`board-service.ts:79-133`) **reads** `boards.version` through the shared `db` handle (83-87, not the `tx` it was given), computes `version + 1` in JavaScript (92), writes it back through `tx` (94), inserts a `board_events` row, and inserts one `outbox` row per webhook subscription.
- **Reconnect:** `board:join` with a `boardVersion` lower than the snapshot's -> `listAuditLog(afterVersion)` -> `board:events-delta`. The client does not currently understand those rows (see the checklist).
- **Webhooks:** every `OUTBOX_DISPATCH_INTERVAL_MS` (default 5 s) -> `dispatchOutboxEvents` -> POST `{ id, payload }` -> mark delivered, or bump `attempts` and push `nextAttemptAt` out by `min(attempts*30s, 10min)` (`dispatcher.ts:45`).
- **Presence:** join/heartbeat -> `touchPresence` -> `presence:change` to the room; every 15 s `purgeInactivePresence` marks users idle after 30 s without a heartbeat (`manager.ts:7`, `actions.ts:285-293`).

## Socket identity

`registerBoardSocket` begins with `const user = await getSessionUser();` (`actions.ts:53`), and `getSessionUser` begins with `await headers()` from `next/headers` (`auth.ts:14`). A Socket.IO connection callback runs outside any Next.js request, and in Next 14 `headers()` is only usable inside a request scope. The expected result is that `registerBoardSocket` rejects before registering any handler, and because `server.ts:35` neither awaits nor catches it, the rejection is unhandled. This was not executed here (no dependencies are installed); the later `elirc/d1` copy of this project replaces it with a `getSessionUserFromHeaders(socket.handshake headers)` adapter for exactly this reason. Verify it first if you run the app: connect one client and watch the server log.

## Invariants the code actually enforces

- Card edits and moves use optimistic concurrency on `cards.version`: the UPDATE includes `eq(cards.version, <read version>)` (`board-service.ts:408`, `482`) and an empty result becomes `DomainConflictError`.
- `createCard` checks that the column belongs to the board (`board-service.ts:269-274`).
- Card order is a LexoRank string (`src/lib/lexorank/index.ts`, `rankBetween` at line 84), so a move writes one row.

## Invariants people assume but the code does not enforce

- "Only members receive a board's events" - `board:join` calls `socket.join(room)` (`actions.ts:68`) and `touchPresence` (70-78) *before* `loadBoardSnapshot` authorizes the user (80). A non-member stays in the room after the snapshot call throws.
- "Board versions are unique and gap-free" - two concurrent mutations can read the same `boards.version` in `appendBoardEvent` and write the same `nextVersion`; nothing in the schema rejects the duplicate.
- "Every mutation is transactional" - false for archive, restore, template and role paths (they call `appendBoardEvent(db, ...)`).
- "The board-version check catches stale clients" - `moveCard` compares a board version with a card version (`board-service.ts:347-350`).
- "A card can only move within its board" - `moveCard` never checks that `targetColumnId` belongs to `boardId`.
- "Sending `null` clears a field" - `updateCardDetails` maps `null` to `undefined` (`board-service.ts:475-478`), and Drizzle leaves `undefined` columns untouched, so a description or due date can never be cleared.
- "Remote clients converge" - only `card:moved` is applied remotely, and always at the end of the target column (`BoardSurface.tsx:68-75`).
- "Presence works across instances" - the Redis adapter shares rooms, but presence state is per-process memory (`manager.ts:8`).

## Where to go next

[01-reading-order](01-reading-order.md) for a guided path and [02-review-checklists](02-review-checklists.md) for verified review findings. For a hands-on course built on the later, partly fixed copy of this code, see the `astraupskill/` folder of `elirc/d1`; its line numbers do not match this repository.
