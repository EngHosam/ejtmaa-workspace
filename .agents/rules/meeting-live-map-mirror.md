---
trigger: glob
globs: "**/backend/src/app/types/meeting.ts, **/website/src/types/meeting.ts, **/backend/src/app/orm/models/Meeting.ts, **/backend/src/app/helpers/MeetingLiveDocHelper.ts, **/website/src/app/ui/components/meeting/**/*"
description: "Keep backend and website meeting.ts MeetingLiveMap mirrors identical — no external imports, update both sides on every change"
---

# Meeting live map mirror (`MeetingLiveMap`)

Authority: `docs/platforms/backend/contracts/meeting-live-state.md`, `docs/platforms/website/organization-host-routing.md` §5.1.

## Pair (must stay identical)

| Platform | Path |
|---|---|
| Backend | `backend/src/app/types/meeting.ts` |
| Website | `website/src/types/meeting.ts` |

These two files are a **byte-for-byte contract mirror** of the live CRDT map shape (`MeetingLiveMap` including `participants`, `currentTalkMemberId`, `managerMemberId`, `screenShareMemberId`, `agendaItems`, `decisions`, `MeetingLiveParticipant` with `talkTurn`, `MeetingLiveAgendaItem`, `MeetingLiveDecision` with nested `votes`, `MeetingLiveVote`, `MEETING_LIVE_MAP`, `MEETING_LIVE_STATUSES`, participant/connection/agenda/decision/vote unions and const arrays, type/status unions) plus the shared header comment.

## Non-negotiables

1. **Edit both files in the same change.** Any add/rename/remove of a field, union member, or exported const must land on **both** paths before the task is done.
2. **No external imports** in either file — no GQL types, no ORM models, no translation/`G_Tr` keys, no shared utils. Only TypeScript language constructs.
3. **Consumers import the local mirror** — backend from `app/types/meeting`, website from `types/meeting`. Live-document field types come only from that mirror.
4. **After editing, verify the two files match** (diff the pair). Drift is a defect even if each side type-checks alone.
5. When live map values must stay aligned with SQL/GQL enums, update domain enums **and** the mirrored unions in the same task — the mirror is the live-wire contract; GQL/ORM remain the persistence/API contracts.
6. Agenda live-mutation flag must be named `isLiveCreated` (session provenance). Do not use bare `isCreated` / `isUpdated` / `isLiveUpdated`. In-session cancel is `MeetingLiveAgendaItemStatus` `"CANCELED"` — do not add `isDeleted` or delete the nested map key for cancel.
7. Decision uses the same `isLiveCreated` flag; live status may be `"CANCELED"`. Per-decision `votes` is keyed by member id; seed empty (no per-participant placeholders).

## Forbidden

- Changing only `backend/.../meeting.ts` or only `website/.../meeting.ts`.
- Importing `_MeetingTypeValue` / `_MeetingStatusValue` / `MeetingType` / `MeetingStatus` into either mirror file.
- Defining a second live-map shape beside `MeetingLiveMap` for the same CRDT document.
- Naming agenda/decision session mutation flags `isCreated` / `isUpdated` / `isLiveUpdated` / `isDeleted`.
- Adding root `currentAgendaItemId` or `currentDecisionId` — active agenda/decision is status (`DISCUSSING` / `UNDER_VOTING`).
