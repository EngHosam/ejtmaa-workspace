---
trigger: glob
globs: "**/backend/src/app/orm/models/Customer.ts, **/backend/src/app/orm/models/Meeting.ts, **/backend/src/app/helpers/meetingNotifyTemplateMode.ts, **/backend/src/app/orchestrator/requesters/MeetingRequester.ts, **/backend/src/app/validation/joi_rules.ts, **/backend/src/app/gql/bridges/**/MeetingBridge.ts, **/website/src/app/ui/components/customer/meetings/**, **/website/src/app/ui/components/customer/hooks/useCustomerMeetingDetails.ts"
description: "Meeting approve completeness, schedule lead and invite-gap gates, contact-aware notify templates, draft-only edit lock, and cancel"
---

# Meeting lifecycle — approve, draft-only edit, cancel

Authoritative contract: `docs/platforms/backend/contracts/meeting-domain.md` §9. Website: `docs/platforms/website/flow-customer-meetings.md` §6.

## Ability (Customer)

- `MEETING` subs: `create` | `read` | `update` | `delete` | `approve` | `cancel` | `exportReport` with optional `meeting` target. The requester's `updateTemplates` sub reuses the `update` Ability — do not add a template Ability sub.
- `update` (and every child write — roster, agenda, decisions): `DRAFT` + `notify_status === NOT_STARTED`. Approval closes editing for good (`MEETING_NOT_DRAFT`); nothing demotes a meeting back to `DRAFT`.
- `delete`: `DRAFT` + `NOT_STARTED` only.
- `approve`: **active subscription first** (`Customer.getCurrentSubscription` → else `MEETING_ACTIVE_SUBSCRIPTION_REQUIRED`) + `DRAFT` + `NOT_STARTED` + `notify_start_at >= now` (`MEETING_NOTIFY_TIME_PASSED`) + quorum + ≥1 agenda + template mode rules (`PRE_START` decisions are optional for approval; when present, live voter check-in still requires voting on them). Draft create/update stays allowed without a subscription. Website UX for the subscription hint is draft **schedule notes** only — not a readiness checklist row (`flow-customer-meetings.md` §6.5). Live handshake / LiveKit `org_host` use the same helper under `meeting-domain.md` §9.1c — do not fold those into approve completeness.
- `cancel`: status `DRAFT` or `WAITING_TO_START` only (`MEETING_ALREADY_STARTED`). This is the only escape hatch for a wrongly approved meeting.
- `exportReport`: org-owned + status `COMPLETED` only (`MEETING_NOT_COMPLETED`). Do **not** require an active subscription — customers keep download access to past completed meeting reports after subscription expiry.
- Quorum counts **voting** rows only: `countParticipants({ where: { type: IN (CHAIRPERSON, MEMBER) } })`. `VIEWER` never counts.
- Meeting stays non-actor. GQL extras on `_Meeting` only (not on unbounded list).

## Schedule policy

- The two windows are `MeetingModel.MIN_LEAD_MS` (10 min, how soon `datetime` may be) and `MeetingModel.NOTIFY_MIN_GAP_MS` (5 min, how close `notify_start_at` may sit to `datetime`). Declare them once on the model; Joi, Ability, and the requester read the statics. No window literal elsewhere in backend code.
- Keep `NOTIFY_MIN_GAP_MS` below `MIN_LEAD_MS`, otherwise a meeting created at the minimum lead has no valid invite start. `Meeting.ts` ends with a self-check that throws on that drift.
- A write that does not change the schedule must not carry it. Template FKs have their own `updateTemplates` sub for exactly that reason; do not fold a schedule-free write back into the full `update` payload.
- `datetime` on `create` / `update` validates through `isMeetingDatetime(joi)` (`datetime.tooSoon`); `notify_start_at` through `isMeetingNotifyStartAt(joi)` (`notify_start_at.past`, `notify_start_at.tooLate`), which reads its sibling through `smartHelpers.get("datetime")`, so both fields must live in the same payload.
- `notify_start_at` is **client-chosen** on create and update and persisted verbatim. Approve neither derives nor rewrites it.
- `approve` and `cancel` both clear `live_state` in the transaction and register `transaction.afterCommit` → `destroyMeetingLiveDoc(meetingId, { flush: false })`. `flush: true` here is a bug — it rewrites the BLOB that was just cleared.

## Template mode

Use `resolveMeetingNotifyTemplateMode` (backend helper). Do not invent a second approve engine on the website — callout may mirror the helper; Ability enforces.

WhatsApp slot types: `ADWHATS` | `ADWHATS_PRO`. Email slot: `EJTMAA_EMAIL` | `CUSTOM_EMAIL`.

## Forbidden

- Approving without an active customer subscription or without Ability completeness.
- Mutating meeting content after approval, or after notify leaves `NOT_STARTED`.
- Reintroducing demote-on-edit instead of `cancel`.
- Counting `VIEWER` rows toward quorum on either side.
- Re-declaring the schedule windows instead of reading the model statics.
- Starting notify pipeline inside `approve`.
- Attaching `canApprove` / `canCancel` / `canExportReport` to root-many `meetings` list.
- UI copy that states a schedule rule the Ability/Joi layer does not enforce (or that hides one it does).
---
