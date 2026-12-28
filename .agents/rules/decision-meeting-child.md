---
trigger: glob
globs: "**/backend/src/app/orm/models/Decision.ts, **/backend/src/app/orm/models/Meeting.ts, **/backend/src/app/gql/bridges/**/DecisionBridge.ts, **/backend/src/app/gql/schemas/CustomerSchema.ts, **/backend/src/app/gql/definitions/**/*.graphql"
description: "Decision under Meeting — default association naming, nested GQL only"
---

# Decision (Meeting child)

Authoritative contract: `docs/platforms/backend/contracts/decision-domain.md`.

## ORM

- Non-actor under `Meeting` (`meeting_id` FK).
- `modelName: "decision"` so default `hasMany` is `decisions` — **do not** add `as` on `Meeting.hasMany(Decision())`.
- Bridge `ident` and SDL field must stay `decisions`.
- Durable SQL (`phase` PRE_START / DURING); SQL remains durable authoring truth.
- Live session map seeds `decisions` (+ nested `votes` from SQL when present) — see `meeting-live-state.md` §1.2 / §9. DURING active decision is `status: "UNDER_VOTING"`. Not Yjs-only ownership.
- Enums: `decisionPhase`, `decisionStatus` (default `NEW`; includes `CANCELED`), optional `decisionVotingType`.
- Live map status union includes `CANCELED` — same spelling as SQL (`meeting-live-state.md`).

## Prepare writes

- `MeetingRequester.createDecision` accepts only `PRE_START` or `DURING`; persist
  the validated client phase with `NEW` status and null `voting_type`.
- While the Meeting update Ability permits the prepare window
  (`notify_status === NOT_STARTED`), update and delete apply equally to both
  phases. Do not reintroduce a PRE_START-only requester gate.
- Approve completeness does **not** require a `PRE_START` or `DURING` decision
  (pre-start decisions are optional for approval). When one or more `PRE_START`
  decisions exist on a meeting, voters must still vote on them before live
  check-in (`meeting-decisions-vote.md`).

## Customer GQL

- Nested only: `_Meeting.decisions: [_Decision]`.
- Expose `id`, `sort_order`, `subject`, `phase`, `status`, `voting_type` (+ timestamps / `total_count`).
- Do **not** expose `meeting_id` scalar; no root decision queries unless product reopens that decision.
- `DecisionBridge` extends `CustomerBridgeBase`; `GetManyParent = MeetingModel`.
- Shared enum wrappers live in `base.graphql` (`_DecisionPhase` / `_DecisionStatus` / `_DecisionVotingType`).

## Related children

- Votes: see `vote-domain.md` / `vote-decision-child.md` (`_Decision.votes` shipped).
- Talk records: see `talk-record-domain.md` / `talk-record-meeting-child.md` (`_Meeting.talkRecords` shipped; meeting-scoped with no `decision_id`).
