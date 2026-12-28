---
trigger: glob
globs: "**/website/src/app/ui/components/meeting/hooks/useMeetingLive.tsx, **/website/src/app/ui/components/meeting/hooks/useMeetingLiveMe.ts, **/website/src/resources/configs/meeting-socket.ts, **/website/src/app/services/socket.ts, **/backend/src/app/socket/controllers/meeting/**/*, **/backend/src/app/socket/middlewares/MeetingAuthenticationIOMiddleware.ts, **/backend/src/resources/configs/socket/io.ts"
description: "Meeting realtime transport on /meeting — useMeetingLiveInstance, meeting_auth, meeting.live.*, connect_error vs meeting.live.error"
---

# Meeting realtime socket (`/meeting`)

Applies to **transport + document binding** on both sides of the Meeting session.
Product linking / can / actions / meeting / me / linking gate UI: `.agents/rules/website-meeting-live-session.md`.
Document/state rules (Yjs, `live_state`, registry): `.agents/rules/meeting-live-state.md`.

Authority: `docs/platforms/backend/contracts/meeting-realtime-socket.md`, `docs/platforms/website/organization-host-routing.md` §5.1–§5.2.

## Placement

- Transport module: `website/src/app/ui/components/meeting/hooks/useMeetingLive.tsx` — **not** under `ui/base/hooks`. File is `.tsx` because it exports `MeetingLiveProvider` JSX.
- Mount: `MeetingLiveProvider` wraps the Meeting tree once in `MeetingLayout.tsx`.
- Meeting socket config: `website/src/resources/configs/meeting-socket.ts` (root configs sibling of `socket.ts`, not under `configs/socket/`).
- Backend meeting controllers: `backend/src/app/socket/controllers/meeting/`, all extending `MeetingIOControllerBase`.
- Meeting auth: `MeetingAuthenticationIOMiddleware` (`meeting_auth`) — not actor `auth`. After ACTIVE org proof, require the org customer’s `getCurrentSubscription` (else `MEETING_ACTIVE_SUBSCRIPTION_REQUIRED`). Same gate family as approve + LiveKit `org_host` (`flow-customer-subscription.md` §11).
- Register only in `backend/src/resources/configs/socket/io.ts` under namespace `/meeting`.

## Naming (ThemeManager-shaped)

| Symbol | Role |
|---|---|
| `useMeetingLiveInstance(data)` | Private transport owner (socket + Yjs + SyncedStore). Call **only** inside `MeetingLiveProvider`. |
| `MeetingLiveProvider` | Reads `Meeting` route params; calls the instance once; publishes `MeetingLiveHookOp`. |
| `useMeetingLive()` | Public context reader (default export). No args. Empty default outside the provider. Low-level `connected` / `synced` / `error` / `meeting` / `batch`. |
| `useMeetingLiveMe()` | Current route member's `meeting.participants[memberId]` SyncedStore proxy (or `undefined`). Index helper for session `me`; product UI prefers `useMeetingLiveSession().me`. Must not clone. |
| `useMeetingLiveSession()` | Product context reader — `{ linking, can, actions, meeting, me }` under `MeetingLiveSessionProvider` (nested under `MeetingLiveProvider`). Owned by `.agents/rules/website-meeting-live-session.md`. |

## Events

Dotted names under `/meeting`. Shipped set:

| Event | Direction | Payload |
|---|---|---|
| `meeting.live.sync` | both | in `{ stateVector? }`, out `{ update, stateVector }` |
| `meeting.live.update` | both | `{ update }` |
| `meeting.live.start` | in | none (manager lifecycle SQL `STARTED`) |
| `meeting.live.complete` | in | none (manager durable reflect) |
| `meeting.live.error` | out | `{ code: "NOT_VALID" \| "MEETING_NOT_LIVE" \| "NOT_CHAIR" }` |

A new meeting event is added in three places at once: `io.ts` (`controllers` + `/meeting` `routes`), `MEETING_BOUND_EVENTS` in `MeetingIOControllerBase`, and the instance hook (listeners and/or emit helpers). Do **not** add outbound `meeting.live.completed`.

All five events in `MEETING_BOUND_EVENTS` stay bound for every authenticated roster socket so a participant delegated mid-session via `managerMemberId` can invoke `start` / `complete` without reconnecting.

## Backend contract

1. The bound-event set and `isLiveManager(fields, participant)` live in `MeetingIOControllerBase`; every handler returns `this.meetingBoundEvents()` because the handler-array return is absolute. Role/participant reads use `currentParticipant(this.socket)` — never raw `socket.data`.
2. Rejections go through `rejectLive(code)` — emit `meeting.live.error` and return `this.meetingBoundEvents()`. A refused write must never leave the socket inert.
3. Room join happens in the connection controller only.
4. CRDT writes are gated on `MEETING_LIVE_STATUSES`; `getOrCreate` refuses non-live → map to `rejectLive("MEETING_NOT_LIVE")`. Lifecycle start/complete reload `meeting`, check status, and verify `isLiveManager` (`CHAIRPERSON` or active non-left `managerMemberId` in the live doc; `NOT_CHAIR` otherwise). Trust ceiling: `meeting.live.update` does not restrict CRDT keys by participant type.
5. Controllers read context via `currentOrganization` / `currentMeeting` / `currentMember` / `currentParticipant`.
6. `meeting.live.*` is a namespace session protocol — never mirrored into frontend event registries.
7. `meeting.live.update` must not write SQL. Start/complete own the B25 lifecycle SQL path; complete delegates to `completeMeetingLiveToSql`. No server Yjs rebroadcast on start/complete.

## Instance hook contract (`useMeetingLiveInstance`)

`useMeetingLiveInstance({ memberId, memberToken, meetingId })` must:

1. Gate on `useClientPreparing` / CSR readiness and require all three ids.
2. Create its own session via `createSocketInstance(getMeetingSocketInstanceConfig(...))` — never `myInstance.getSocket`. Keep the socket in a `socketRef` so lifecycle emits work outside the effect.
3. Build SyncedStore as `{ [MEETING_LIVE_MAP]: Partial<MeetingLiveMap> }` with initializer `{ [MEETING_LIVE_MAP]: {} }` only (no nested `participants: {}`); expose `meeting` as `liveStore[MEETING_LIVE_MAP]`.
4. Emit `meeting.live.sync` with the local state vector on every `connect`.
5. Answer the server `stateVector` in the sync reply with the diff the server is missing.
6. Register `meeting.live.sync` / `meeting.live.update` / `meeting.live.error` through `socket.registerListener`, and use native `socket.on` for `connect` / `connect_error` / `disconnect`.
7. On `disconnect` reason `io server disconnect`, call `socket.connect()`.
8. On `meeting.live.error`, expose the code (incl. `NOT_CHAIR`) and drop `synced`.
9. On `connect_error`:
   - `err.type === "TransportError"` → clear connected/synced only; leave `error` alone; keep Socket.IO reconnection.
   - otherwise (incl. handshake `NOT_VALID_CREDENTIAL`) → `error = "NOT_VALID"`, `socket.io.opts.reconnection = false`, `socket.disconnect()`.
10. Expose `emitLiveStart` / `emitLiveComplete` (thin emits; no product math).
11. Cleanup: unregister listeners → `off` (including `connect_error`) → `disconnect` → clear `socketRef` / state.

Credentials for the instance come from `MeetingLiveProvider` via `useCurrentParams({ ident: "Meeting", mapParams: p => p })`.

Handshake auth failures are **`connect_error`**, never `meeting.live.error`. Linking UI is derived in `useMeetingLiveSession` from `error` / connected / synced.

## Forbidden

- Calling `useMeetingLiveInstance` (or re-opening a Meeting socket session) from screens, header, drawer, or footer — use `useMeetingLive()` / `useMeetingLiveSession()` under `MeetingLiveProvider`.
- Cloning the object from `useMeetingLiveMe()` (spread / `Object.assign` / new literal) before writing — return and mutate the proxy so `batch` reaches the CRDT.
- Putting this module in `ui/base/hooks`, or splitting the socket out into a second hook beside it.
- Emitting bare `sync` / `update` instead of the dotted `meeting.live.*` names.
- Returning a narrowed listener set (or `[]`) from a rejection path.
- Using shared boot `prepareSocket` / `getSocket` for Meeting.
- Treating a handshake `organizationId` as meeting authorization, or adding a tenant-wide socket namespace to serve Meeting.
- Nesting the Meeting config factory under `configs/socket/` as a peer of boot fragments.
- Keeping the live module as `.ts` while it exports JSX provider markup (must be `.tsx`).
- Stopping Socket.IO reconnection on transport-only `connect_error` (`TransportError`).
- Leaving auth handshake `connect_error` without setting session `error` (UI would stick on PENDING).
- Encoding product linking / can / actions math inside `useMeetingLive` — that belongs in `useMeetingLiveSession`.
- Inventing outbound `meeting.live.completed`.
