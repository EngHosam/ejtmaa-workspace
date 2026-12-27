---
trigger: glob
globs: "**/backend/src/app/orm/models/Subscription.ts, **/backend/src/app/orm/models/Customer.ts, **/backend/src/app/gql/bridges/customer/SubscriptionBridge.ts, **/backend/src/app/gql/bridges/supervisor/SubscriptionBridge.ts, **/backend/src/app/gql/definitions/customer.graphql, **/backend/src/app/gql/definitions/supervisor.graphql, **/backend/src/app/scheduler/tasks/ExpireSubscriptionsTask.ts, **/docs/platforms/backend/contracts/subscription-domain.md, **/docs/platforms/backend/contracts/supervisor-catalog-and-home.md"
description: "Subscription (الاشتراك) customer entitlement ORM/GQL invariants — statuses, current scope, expire task"
---

# Subscription domain

Authoritative contract: `docs/platforms/backend/contracts/subscription-domain.md`.

## Ownership

- Owned by **Customer** (`customer_id`) — not Organization.
- Also `plan_id` → Plan. Snapshot commercial terms on the row; do not rely on live Plan prices for history.

## Statuses

- Only `ACTIVE` | `EXPIRED` | `REPLACED`.
- Do **not** add `PENDING` / `CANCELED` without an explicit product decision (checkout belongs on invoice later).

## Current entitlement

- `Customer.hasOne(Subscription().scope("current"), { as: "currentSubscription" })`.
- Scope `current` must stay a **function**: `ACTIVE` and `ends_at > new Date()`.
- GQL `_Me.currentSubscription` uses that association + `SubscriptionBridge` (`ident = "subscription"`). Do **not** add `CurrentSubscriptionBridge`.

## Writes and jobs

- Entitlement create: `Subscription.subscribe(...)` (static) — new `ACTIVE` row, prior customer `ACTIVE` → `REPLACED`, calendar window from period.
- Payment finalize / requesters call that static; do not duplicate replace+create inline.
- Natural end → `EXPIRED` via `ExpireSubscriptionsTask` (hourly): `ACTIVE` + `ends_at <= now` → `EXPIRED`.

## Customer GQL

- Roots `subscriptions` / `subscription(id)` with `{ me: true }` → Customer parent.
- Nested `_Subscription.plan`; `PlanBridge.GetOneParent` includes `SubscriptionModel`.

## Supervisor GQL

- Roots `subscriptions` / `subscription` / `subscriptionStats` are platform-wide (not `{ me: true }`).
- Search matches customer `name` / `email` then `customer_id IN`.
- Cpanel directory is read-only. No supervisor Subscription requester.
