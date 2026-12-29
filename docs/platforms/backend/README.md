# Backend Documentation Index

## Overview

- [`overview.md`](overview.md) — Platform architecture and active domain surface.

## Contracts

| Document | Scope |
|---|---|
| [`http-and-requesters.md`](contracts/http-and-requesters.md) | HTTP mounts, middleware, requester dispatch |
| [`graphql-and-types.md`](contracts/graphql-and-types.md) | Customer + supervisor GQL schemas and codegen |
| [`client-portal-http-website.md`](contracts/client-portal-http-website.md) | `/website` client portal contract |
| [`account-settings-requesters.md`](contracts/account-settings-requesters.md) | Customer account settings on `/website` |
| [`external-http-mount-and-myfatoorah-callbacks.md`](contracts/external-http-mount-and-myfatoorah-callbacks.md) | `/external` mount + MyFatoorah finalize callbacks |
| [`myfatoorah-invoice-payment-domain.md`](contracts/myfatoorah-invoice-payment-domain.md) | MyFatoorahInvoice + subscription.subscribe + payment GQL reads |
| [`supervisor-admin-read-surfaces.md`](contracts/supervisor-admin-read-surfaces.md) | Supervisor admin read surfaces |
| [`supervisor-catalog-and-home.md`](contracts/supervisor-catalog-and-home.md) | Plans, subscriptions, meetings, `home` extras |
| [`supervisor-customers-and-stats.md`](contracts/supervisor-customers-and-stats.md) | Customer management and stats |
| [`organization-domain.md`](contracts/organization-domain.md) | Organization tenant ORM + GQL + seed + website `read`/`upsert` requester |
| [`member-domain.md`](contracts/member-domain.md) | Member ORM + customer GQL reads (`_MemberFilter.search`) |
| [`message-channel-domain.md`](contracts/message-channel-domain.md) | MessageChannel ORM + customer GQL + helper roots + `testConnection` + website CRUD |
| [`message-template-domain.md`](contracts/message-template-domain.md) | MessageTemplate ORM + customer GQL + write path (kinds, channel FK, `.strip()`, `meta_template` picker) |
| [`meeting-domain.md`](contracts/meeting-domain.md) | Meeting ORM + customer GQL reads + write/approve/export abilities |
| [`meeting-report.md`](contracts/meeting-report.md) | Completed meeting 6-sheet Arabic RTL `.xlsx` report: `exportReport` ability, non-Cartesian loader, HTTP stream, CORS |
| [`meeting-invite-notify.md`](contracts/meeting-invite-notify.md) | Scheduled invite send: claim, queues, pace, delivery arrays, finalize |
| [`meeting-participant-domain.md`](contracts/meeting-participant-domain.md) | MeetingParticipant roster ORM + nested GQL |
| [`agenda-item-domain.md`](contracts/agenda-item-domain.md) | AgendaItem ORM + nested GQL under Meeting; durable `status`; live-map session fields |
| [`decision-domain.md`](contracts/decision-domain.md) | Decision ORM + nested GQL; live `decisions` / nested `votes` from SQL |
| [`vote-domain.md`](contracts/vote-domain.md) | Vote ORM + nested GQL under Decision; durable casts vs live nest |
| [`talk-record-domain.md`](contracts/talk-record-domain.md) | TalkRecord ORM + nested GQL; live `talkTurn` / `currentTalkMemberId` vs SQL |
| [`plan-domain.md`](contracts/plan-domain.md) | Plan (الباقة) catalog ORM + public customer GQL |
| [`subscription-domain.md`](contracts/subscription-domain.md) | Subscription (الاشتراك) entitlement ORM + GQL reads + `subscribe` static + expire task |
| [`livekit-media-plane.md`](contracts/livekit-media-plane.md) | LiveKit helper + org-host join-token HTTP (`{ token, url }`) + participant JWT cache; browser client in `../website/flow-meeting-broadcast.md` |
| [`socket-event-mirroring.md`](contracts/socket-event-mirroring.md) | Socket notify events |
| [`meeting-realtime-socket.md`](contracts/meeting-realtime-socket.md) | `/meeting` namespace: handshake auth, room, `meeting.live.*` events |
| [`meeting-live-state.md`](contracts/meeting-live-state.md) | Meeting CRDT document, `live_state` BLOB, registry; live agenda + talk-queue + decisions/votes seeds |

## Patterns

| Document | Scope |
|---|---|
| [`graphql-and-bridges.md`](patterns/graphql-and-bridges.md) | GQL schema and bridge patterns |
| [`requesters-and-orchestration.md`](patterns/requesters-and-orchestration.md) | Requester orchestration |
| [`requester-read-select-hydrate.md`](patterns/requester-read-select-hydrate.md) | `read` SelectOption hydrate (`toEnumForSelect` / `forSelect`) |
| [`gql-source-corpus.md`](patterns/gql-source-corpus.md) | Ejtmaa GQL source corpus |
| [`gql-pattern-atlas.md`](patterns/gql-pattern-atlas.md) | Reusable GQL pattern families |
| [`gql-role-bridge-base-contract.md`](patterns/gql-role-bridge-base-contract.md) | Role bridge base contract |
| [`gql-schema-bridge-authoring-standard.md`](patterns/gql-schema-bridge-authoring-standard.md) | Schema/bridge authoring |
| [`gql-worked-reference-pack.md`](patterns/gql-worked-reference-pack.md) | Worked reference pack |
| [`gql-union-routing-reference.md`](patterns/gql-union-routing-reference.md) | Union routing |
| [`gql-constitution-map.md`](patterns/gql-constitution-map.md) | GQL constitution map |
| [`gql-complex-problems-cookbook.md`](patterns/gql-complex-problems-cookbook.md) | Complex problems cookbook |
| [`gql-complex-problems-playbooks.md`](patterns/gql-complex-problems-playbooks.md) | Complex problems playbooks |
| [`gql-anti-patterns-blacklist.md`](patterns/gql-anti-patterns-blacklist.md) | Anti-patterns blacklist |
| [`gql-refusal-matrix.md`](patterns/gql-refusal-matrix.md) | Refusal matrix |
| [`gql-evaluation-suite.md`](patterns/gql-evaluation-suite.md) | Evaluation suite |
| [`gql-scoring-rubric.md`](patterns/gql-scoring-rubric.md) | Scoring rubric |
| [`orm-constitution-map.md`](patterns/orm-constitution-map.md) | ORM constitution map |
| [`orm-model-authoring-standard.md`](patterns/orm-model-authoring-standard.md) | ORM authoring standard |
| [`orm-model-baseline-audit.md`](patterns/orm-model-baseline-audit.md) | ORM baseline audit |
| [`orm-model-compliance-checklists.md`](patterns/orm-model-compliance-checklists.md) | ORM compliance checklists |
| [`orm-model-worked-examples.md`](patterns/orm-model-worked-examples.md) | ORM worked examples |
| [`models-owners-abilities-security.md`](patterns/models-owners-abilities-security.md) | Models, owners, abilities |
| [`scheduler-console-seed-db.md`](patterns/scheduler-console-seed-db.md) | Scheduler, console, seed |

## Modules

- [`modules/runtime-integrations.md`](modules/runtime-integrations.md) — Provider integrations (platform mailer SMTP, `emails/main.twig`, LiveKit, payments).
- [`modules/nodejs-socket-library.md`](modules/nodejs-socket-library.md) — `@nodejs/socket` framework reference (drivers, routing, handler array, limitations).

## Playbooks

- [`playbooks/add-update-fix.md`](playbooks/add-update-fix.md) — Operational checklists.

## Invariants

- [`../../invariants/backend.md`](../../invariants/backend.md)
