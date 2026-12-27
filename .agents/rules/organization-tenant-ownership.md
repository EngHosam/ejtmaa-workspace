---
trigger: glob
globs: "**/backend/src/app/orm/models/Organization.ts, **/backend/src/app/orm/models/Customer.ts, **/backend/src/app/orm/models/MessageChannel.ts, **/backend/src/app/orm/models/MessageTemplate.ts, **/backend/src/app/orm/models/Meeting.ts, **/backend/src/app/orm/models/MeetingParticipant.ts, **/backend/src/app/orm/models/AgendaItem.ts, **/backend/src/app/orm/models/Decision.ts, **/backend/src/app/orm/models/Vote.ts, **/backend/src/app/gql/bridges/**/OrganizationBridge.ts, **/backend/src/app/gql/bridges/**/MessageChannelBridge.ts, **/backend/src/app/gql/bridges/**/MessageTemplateBridge.ts, **/backend/src/app/gql/bridges/**/MeetingBridge.ts, **/backend/src/app/gql/bridges/**/MeetingParticipantBridge.ts, **/backend/src/app/gql/bridges/**/AgendaItemBridge.ts, **/backend/src/app/gql/bridges/**/DecisionBridge.ts, **/backend/src/app/gql/bridges/**/VoteBridge.ts, **/backend/src/app/gql/bridges/**/CustomerOrganizationOwnedBridgeBase.ts, **/backend/src/app/gql/schemas/*Schema.ts, **/backend/src/app/gql/definitions/**/*.graphql"
description: "Organization tenant ownership and me-bound hasOne GQL read invariants"
---

# Organization Tenant Ownership

Authoritative contract: `docs/platforms/backend/contracts/organization-domain.md`.

## ORM

- `Organization` is a **non-actor** model.
- Own via `customer_id` → `Customer.id` with a **real FK** (no `constraints: false`).
- Enforce **one org per customer** with a unique index on `customer_id`.
- Do not remodel this as polymorphic `owner_type` / `owner_id` unless product ownership changes.
- On `Customer`: keep `hasOne(Organization)` + mixins `getOrganization` / `setOrganization` / `createOrganization`; do not move tenant identity fields onto Customer attrs.

## Attrs layout

Group Attrs comments as `//relations`, `//info`, `//virtual` and keep `attributes()` field order aligned.

## Customer GQL root-one

For customer-role `organization` when `Customer.hasOne(Organization)` uses association key `organization` matching bridge `ident`:

- Resolver: `prepareOneGQLModel({ me: true })`
- Bridge stays minimal (`ident` / `typeIdent` / `ormModel` + typed `{ me: true }` parent)
- Do **not** add `as` or override `getRootOrmParent` / `getOrmFindOptions` unless the association key differs or default accessor scoping is insufficient

## Supervisor GQL

- List/detail roots live on supervisor schema; nested `_Customer.organization` requires `OrganizationBridge` registered.
- Keep list queries bounded (`withListable`) and deterministically ordered.
- Do not sync supervisor organization mirrors into `cpanel/` while that platform checkout is absent; website customer mirrors remain the only active frontend sync for this domain.

## Members (related)

- `Member` belongs to Organization; see `docs/platforms/backend/contracts/member-domain.md`.
- Customer GQL: root `members` / `member(id)` only — not nested `_Organization.members` (B15).
- Inverse `_Member.organization` requires `OrganizationBridge` `GetOneParent` to include `MemberModel`.

## Message channels (related)

- `MessageChannel` belongs to Organization; see `docs/platforms/backend/contracts/message-channel-domain.md` and `.agents/rules/message-channel-domain.md`.
- `message_channels` table; enum `messageChannelType`: `CUSTOM_EMAIL` | `ADWHATS` | `ADWHATS_PRO`; status `messageChannelStatus`: `ACTIVE` | `DISABLED` (default `ACTIVE`).
- Credentials live on the channel row; platform email templates (`EJTMAA_EMAIL`) do not use a channel.
- Customer GQL: root `messageChannels` / `messageChannel(id)` — credential columns including `smtp_password` / `adwhats_token` are in SDL (product choice).
- Inverse `_MessageChannel.organization` requires `OrganizationBridge` `GetOneParent` to include `MessageChannelModel`.

## Message templates (related)

- `MessageTemplate` belongs to Organization; see `docs/platforms/backend/contracts/message-template-domain.md` and `.agents/rules/message-template-domain.md`.
- Kind enum `messageTemplateType`: `EJTMAA_EMAIL` | `CUSTOM_EMAIL` | `ADWHATS` | `ADWHATS_PRO`; optional `message_channel_id` (null only for `EJTMAA_EMAIL`).
- Customer GQL: root `messageTemplates` / `messageTemplate(id)` — not nested under `_Organization`; fields include `type`, `variables`, `messageChannel`.
- Inverse `_MessageTemplate.organization` requires `OrganizationBridge` `GetOneParent` to include `MessageTemplateModel`.
- Inverse `_MessageTemplate.messageChannel` requires `MessageChannelBridge` `GetOneParent` to include `MessageTemplateModel`.
- No `MessageChannel.hasMany(MessageTemplate)` in current slice (template `belongsTo` only).
- Org-owned customer bridges extend `CustomerOrganizationOwnedBridgeBase` for `{ me: true }` → Organization.

## Meetings (related)

- `Meeting` belongs to Organization; see `docs/platforms/backend/contracts/meeting-domain.md`.
- Customer GQL: root `meetings` / `meeting(id)` only — not nested `_Organization.meetings` (B15).
- Nested `chairperson` / `whatsappTemplate` / `emailTemplate` require target bridges' `GetOneParent` to include `MeetingModel`.
- Inverse `_Meeting.organization` requires `OrganizationBridge` `GetOneParent` to include `MeetingModel`.
- No Zoom/Teams `platform` / external meeting `url` columns — LiveKit media via `LiveKitHelper` (`livekit-media-plane.md` / `.agents/rules/livekit-media-plane.md`).
- Invite start time is `notify_start_at` (not derived from `status`).

## Meeting participants (related)

- Roster join `MeetingParticipant` — see `docs/platforms/backend/contracts/meeting-participant-domain.md` and `.agents/rules/meeting-participant-roster.md`.
- Customer GQL: nested `_Meeting.participants` only (no root participant queries).
- ORM: `hasMany` / `belongsTo` only — no `belongsToMany` Meeting ↔ Member.

## Agenda items (related)

- `AgendaItem` under Meeting — see `docs/platforms/backend/contracts/agenda-item-domain.md` and `.agents/rules/agenda-item-meeting-child.md`.
- Customer GQL: nested `_Meeting.agendaItems` only; ORM `modelName: "agendaItem"` → default association (no `as`).

## Decisions (related)

- `Decision` under Meeting — see `docs/platforms/backend/contracts/decision-domain.md` and `.agents/rules/decision-meeting-child.md`.
- Customer GQL: nested `_Meeting.decisions` only; ORM `modelName: "decision"` → default association (no `as`).

## Votes (related)

- `Vote` under Decision — see `docs/platforms/backend/contracts/vote-domain.md` and `.agents/rules/vote-decision-child.md`.
- Customer GQL: nested `_Decision.votes` + `_Vote.member` only (no `meeting` on `_Vote`); ORM `modelName: "vote"` → default association (no `as`).
