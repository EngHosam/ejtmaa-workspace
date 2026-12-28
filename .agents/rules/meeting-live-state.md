---
trigger: glob
globs: "**/backend/src/app/helpers/MeetingLiveDocHelper.ts, **/backend/src/app/orm/models/Meeting.ts, **/backend/src/app/socket/controllers/meeting/**/*, **/backend/src/app/gql/bridges/customer/MeetingBridge.ts, **/website/src/app/ui/components/meeting/**/*"
description: "Meeting live CRDT state — Yjs V2 codec on every hop, live_state BLOB never in GraphQL, registry-owned document, columns reflected on complete lifecycle only"
---

# Meeting live state (CRDT)

The collaborative document behind `meeting.live.*`. Transport rules are in `.agents/rules/meeting-realtime-socket.md`.

Authority: `docs/platforms/backend/contracts/meeting-live-state.md`, `docs/invariants/backend.md` B25.

## Non-negotiables

1. **V2 everywhere.** `encodeStateAsUpdateV2` / `applyUpdateV2` on the BLOB, the sync reply, and the broadcast. A V1 update from a local doc event is converted with `convertUpdateFormatV1ToV2` before it is emitted. Mixing codecs throws at runtime.
2. **`yjs` stays pinned and identical** in `backend/package.json` and `website/package.json`; `@syncedstore/*` is pinned too.
3. **`live_state` never reaches GraphQL.** `MeetingBridge` keeps `registerOrmAttrs = { expect: ["live_state"] }`. Any ORM column that must not be exposed goes in that exclusion list — auto-registration is the default.
4. **Codec + seed live only in `MeetingLiveDocHelper`.** Private helpers (`createLiveDoc` / `encodeLiveDoc` / `decodeLiveDoc` / `buildLiveParticipants` / `buildLiveAgendaItems` / `buildLiveDecisions` / `getLiveDoc`). `Meeting` ORM owns the `live_state` column only — no `LIVE_*` statics or instance live helpers on the model.
5. **The registry owns the document.** Read or create it through `getOrCreateMeetingLiveDoc(meetingId)`; never build a second `Y.Doc` for a meeting that may already be live, and never write `live_state` outside `MeetingLiveDocHelper`. `peekMeetingLiveDoc` returns the **registry entry reference** (callers may rebind `entry.meeting`).
6. **BLOB persistence is a side effect of document updates**, debounced in the helper. `meeting.live.update` must not call `update()` on meeting SQL columns.
6b. **A lifecycle reset clears both copies.** Requester approve/demote and complete reflect: `live_state = null` in the transaction and `destroyMeetingLiveDoc(meetingId, { flush: false })` in `transaction.afterCommit` — never before the commit, and never with the default flush (`meeting-live-state.md` §3.1 / §6).
7. **Durable reflect is `completeMeetingLiveToSql` only.** Input type `MeetingLiveCompleteFields` = `agendaItems` / `decisions` / `participants` only — **not** meeting `subject` / `type`, **not** talk queue, **not** `managerMemberId` / `screenShareMemberId`. Use `Meeting().transaction({ transaction }, async transaction => { … })`. Bind `entry.meeting = meeting` before updating the socket meeting instance — do not `.set` fields across two instances.
7b. **B25 lifecycle SQL exception (narrow):** `meeting.live.start` may write meeting `status → STARTED`; `meeting.live.complete` may run the full durable reflect. **`meeting.live.update` must not write SQL columns.** Start/complete must not encode or re-broadcast Yjs updates from the server.
8. **`getOrCreate` refuses non-live status** (`"MEETING_NOT_LIVE"`). Callers map that to `rejectLive("MEETING_NOT_LIVE")`.
9. **`MEETING_LIVE_MAP` is one shared constant** (mirrored in `types/meeting.ts`). Backend `doc.getMap(MEETING_LIVE_MAP)` and website SyncedStore root key must use it.
10. **SyncedStore root is empty `Partial`.** Shape `{ [MEETING_LIVE_MAP]: Partial<MeetingLiveMap> }`; initializer `{ [MEETING_LIVE_MAP]: {} }` only. Do not nest `participants: {}` / `agendaItems: {}` / `decisions: {}` (or other nested maps) in the SyncedStore initializer — that throws. Consumers read `liveStore[MEETING_LIVE_MAP]`.
11. **Live `participants`, `agendaItems`, `decisions`, and per-decision `votes` are nested `Y.Map`s.** Seed builds nested maps so collaborative field updates merge by identity. A plain object under those keys is not a collaborative map. Per-decision `votes` seeds from SQL `Vote` rows (empty `Y.Map` when none; no non-voter placeholders).
12. **Live map shape is the mirrored `MeetingLiveMap`** in `backend/src/app/types/meeting.ts` ↔ `website/src/types/meeting.ts` (no GQL / ORM / translation imports). Socket error codes (`MeetingLiveErrorCode`) stay next to transport — **not** in the mirrored file. Changing one mirror without the other is forbidden — see `.agents/rules/meeting-live-map-mirror.md`.
13. **No automatic BLOB schema migration.** Non-empty `live_state` is decoded as-is; missing nested maps are not back-filled on load. Requester reset (§3.1) or complete (§6) clears the BLOB so the next eligible sync re-seeds.
14. **Agenda session fields:** durable SQL `status` is mirrored into the live map on seed; `isLiveCreated` is map-only. Active agenda line is `status: "DISCUSSING"`. Cancel is `status: "CANCELED"` (no live delete). Do **not** add root `currentAgendaItemId`. Website chair or active delegated manager (`can.setAgendaItemStatus`) may flip live `status` via session `setAgendaItemStatus`; SQL agenda reflect lands on complete (§6).
15. **Talk-queue, delegation, and screen-share permission fields stay map-only.** Per-participant `talkTurn` and root `currentTalkMemberId`, `managerMemberId`, and `screenShareMemberId` are not SQL columns; they die with live-document reset and are never reflected in `completeMeetingLiveToSql`. Durable talk history remains `TalkRecord`. Set `currentTalkMemberId`, `managerMemberId`, and `screenShareMemberId` **after** `participants` in `createLiveDoc`. Client write rules: `.agents/rules/meeting-talk-queue.md`, `.agents/rules/website-meeting-live-session.md`.
16. **Decision session fields:** seed all SQL decisions; nest `votes` from SQL `Vote`; `isLiveCreated` map-only; status may be `CANCELED`. DURING active decision is `status: "UNDER_VOTING"` (at most one). Do **not** add root `currentDecisionId`. SQL decision/vote reflect lands on complete (§6). Client write rules: `.agents/rules/meeting-decisions-vote.md`.

## Known ceilings (do not "fix" silently)

Debounce with no maximum wait, no flush on shutdown, single process, handshake-snapshot status gate on peers, no presence writers yet. Documented in `meeting-live-state.md` §7 — change them deliberately and update that section, do not patch around them locally.

## Forbidden

- Exposing, logging, or returning the raw BLOB.
- Writing meeting SQL columns from `meeting.live.update` (or any non-lifecycle socket path).
- Server-side Yjs encode/rebroadcast from `meeting.live.start` / `meeting.live.complete`.
- Inventing `Meeting().sequelize.transaction` — use `Meeting().transaction({ transaction }, …)`.
- Syncing two meeting instances with `.set` instead of rebinding `entry.meeting`.
- Applying a client update without the status gate, or trusting `status` from the document as the lifecycle truth.
- Adding a second in-memory document store beside the helper registry.
- Re-adding live codec/statics onto `Meeting` ORM.
- Putting `MeetingLiveErrorCode` into the mirrored `types/meeting.ts` pair.
- Live-deleting an agenda map entry for cancel, or adding `isDeleted` on `MeetingLiveAgendaItem` — use `status: "CANCELED"`.
- Adding root `currentAgendaItemId` or `currentDecisionId`.
- Seeding `currentTalkMemberId` before `participants` in `createLiveDoc`.
- Storing plain `{}` as the Yjs value of `votes` under a decision — use an empty nested `Y.Map`.
- Pre-seeding empty vote slots for every participant under `votes`.
