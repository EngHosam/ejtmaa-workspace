---
trigger: glob
globs: "**/backend/src/app/orm/models/Plan.ts, **/backend/src/app/gql/bridges/customer/PlanBridge.ts, **/backend/src/app/gql/bridges/supervisor/PlanBridge.ts, **/backend/src/app/gql/definitions/customer.graphql, **/backend/src/app/gql/definitions/supervisor.graphql, **/backend/src/app/gql/schemas/CustomerSchema.ts, **/backend/src/app/gql/schemas/SupervisorSchema.ts, **/docs/platforms/backend/contracts/plan-domain.md, **/docs/platforms/backend/contracts/supervisor-catalog-and-home.md"
description: "Plan (الباقة) catalog ORM/GQL invariants — dual pricing, naming, public ACTIVE reads"
---

# Plan catalog domain

Authoritative contract: `docs/platforms/backend/contracts/plan-domain.md`.

## Naming

- Model / table / GQL: **`Plan`** / `plans` / `_Plan`.
- Do **not** name the model `Package` (language-sensitive).
- Do **not** add a SKU `code` column unless product explicitly reintroduces it.
- Seed helpers must not be named `plan` / `plans` / `SeedPlan` (see `backend-demo-seed-conventions.md`).

## Shape

- Non-actor platform catalog — **no** `customer_id` / `organization_id`.
- Dual list prices on one row: `monthly_price` + `yearly_price` (SAR). Do **not** split monthly/yearly into two Plan rows.
- Do **not** store `billing_period` / single `price` on Plan — period is chosen when creating a subscription (requester-owned later; snapshotted on `Subscription`).
- Limits `max_members` / `max_meetings_per_month`: null means unlimited.
- No payment or subscription state on this model — entitlement lives on `Subscription` (`subscription-domain.md`).
- `hasMany(Subscription)` on `plan_id`; nested GQL is `_Subscription.plan` only (not `_Plan.subscriptions`).

## Customer GQL

- Roots `plans` / `plan(id)` with parent `{ public: true }` → `STATIC`.
- Bridge extends `CustomerBridgeBase` (not org-owned base).
- Visibility: `status = ACTIVE` on both list and detail; order `sort_order`, then `id`.
- MultiLang `name` / `description` → localized `String` via role `loadAttr`.
- Expose `monthly_price` / `yearly_price` (not a single `price`).

## Supervisor GQL / writes

- Supervisor roots `plans` / `plan` / `planStats` list **all** statuses (not ACTIVE-only). Search is MultiLang `name` ar/en.
- Writes are `PlanRequester` (`can("PLAN")`), not GraphQL mutations. Cpanel: `Forms.SUPERVISOR_PLAN`.
- `_Me.canDeletePlan(planId)` is a supervisor Me extra.
