---
trigger: glob
globs: "**/backend/src/app/gql/bridges/**/*.ts, **/backend/src/app/gql/schemas/*Schema.ts"
description: "Explicit prepare* parent payloads (me/id/filter) vs thin bridges; no duplicate base logic"
---

# GQL root parent payload and thin bridge contract (Ejtmaa)

Use when editing **customer (and similar) role bridges**, **`CustomerSchema` / `SupervisorSchema` resolvers**, or any **`prepareManyGQLModels` / `prepareOneGQLModel`** root wiring.

## 1. Why the resolver passes explicit flags (`me`, `id`, `filter`, …)

- **Contract, not magic:** The object passed into `prepareManyGQLModels` / `prepareOneGQLModel` documents the **intended read mode** for reviewers and for bridges that branch on that mode (for example supervisor `CustomerBridge` list filters).
- **Consistency:** Match the same schema's existing patterns (customer owner roots use `me: true`; supervisor list/detail roots pass `id` and filter/pagination parents where required). Do not drop the flag because a thin bridge happens to inherit identical SQL from the role base today.

## 2. Role bridge base is the single place for default root SQL shape

- **`CustomerBridgeBase`** and **`SupervisorBridgeBase`** already implement default root **`many`** (`withListable`, `withReplacements`, `order: [["updated_at","desc"]]`) and root **`one`** with **`id`** (`withReplacements`, `where: { id }`), and **`getRootOrmParent`** for non-`me` payloads resolves to **`"STATIC"`** as appropriate.
- **Do not re-implement** that same `getOrmFindOptions` block in an entity bridge **only** to rebuild the same `FindOptions` the base already returns.

## 2b. Org-owned customer children → `CustomerOrganizationOwnedBridgeBase`

When a customer entity belongs to **Organization** (not directly to Customer) and roots use `{ me: true }`:

- Extend **`CustomerOrganizationOwnedBridgeBase`** (`MemberBridge`, `MessageTemplateBridge`, …).
- That base owns `getRootOrmParent` for `me` → `context.customer.getOrganization()`.
- Do **not** copy that method into each entity bridge.
- Do **not** put that resolve on `CustomerBridgeBase` (Me / Notification / Organization roots differ).

Contract: `docs/platforms/backend/contracts/message-template-domain.md` §4.

## 3. When an entity bridge *should* override `getOrmFindOptions`

Override **only** when the bridge adds **real, entity-owned policy** that the role base does not provide, for example:

- Extra **`where`** (status sets, tenancy, visibility rules).
- **Filter** mapping from GQL args to Sequelize.
- **Order** or **includes** that differ from the role default.

If removing the override changes nothing observable against the role base, the override is **forbidden** as dead duplication.

## 4. Same idea for adjacent concerns (do not duplicate the role base)

- Principal / owner guards align with `getRootOrmParent` for the active parent mode (see `gql-schemas-bridges-general.md` Ejtmaa addendum).
- **`public` in `getOrmFindOptions`:** Role bases do **not** read `parent.public`. Customer catalog roots that are not actor/org-scoped (example: `plans` / `plan(id)`) pass `{ public: true }` so the entity bridge can own visibility policy; keep explicit parent flags that match the active schema contract.

## 5. Inverse `belongsTo` nested field → parent bridge `GetOneParent` (mandatory)

When SDL exposes a **cardinality-safe** inverse/nested `belongsTo` on the child (examples: `_Member.organization`, `_MessageTemplate.organization`, `_Meeting.chairperson`, `_Meeting.whatsappTemplate`, `_MeetingParticipant.member`, `_Vote.member`):

- The nested field is prepared by the **target entity bridge**, not the child bridge.
- That target bridge's `GetOneParent` **must** include the **source ORM model** (e.g. `MeetingModel` on `MemberBridge` / `MessageTemplateBridge` / `OrganizationBridge`; `MeetingParticipantModel` / `VoteModel` on `MemberBridge` for nested `member`).
- Custom association `as` (e.g. `chairperson`, `whatsappTemplate`, `participants`) must match the SDL field name; still type the **source** model on the **target** bridge.
- Nested `hasMany` under a parent (examples `_Meeting.participants`, `_Meeting.agendaItems`, `_Meeting.decisions`, `_Decision.votes`) types `GetManyParent` on the child bridge to the parent model (`MeetingModel` or `DecisionModel`).
- Do **not** omit this when adding the SDL relation — typed parents document real nested prepare paths and prevent silent contract drift.
- Do **not** put the parent model on the child's `GetOneParent` for a high-cardinality nest that was intentionally omitted (B15).

Worked examples: `member-domain.md` §4, `message-template-domain.md` §4, `meeting-domain.md` §4, `meeting-participant-domain.md` §4, `agenda-item-domain.md` §4, `decision-domain.md` §4, `vote-domain.md` §4.

## 6. Quick checklist before merging

- [ ] Resolver passes the **correct explicit parent** for this schema (`me`, `id`, `filter`, and pagination args as required by sibling fields).
- [ ] Entity bridge `GetManyParent` / `GetOneParent` types **reflect** that payload.
- [ ] Every new nested SDL relation updated the **correct** bridge's `GetOneParent` / `GetManyParent` (including inverse `belongsTo` → target bridge).
- [ ] No **copy-paste** `getOrmFindOptions` that only mirrors **`CustomerBridgeBase` / `SupervisorBridgeBase`** defaults.
- [ ] Org-owned customer roots extend **`CustomerOrganizationOwnedBridgeBase`** (no duplicated `me` → Organization `getRootOrmParent`).

Related: `gql-schemas-bridges-general.md`, `docs/platforms/backend/patterns/gql-role-bridge-base-contract.md`.
