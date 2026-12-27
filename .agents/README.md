# Ejtmaa Antigravity Workspace Framework

Native Google Antigravity customization framework for the **Ejtmaa** multi-repository platform (`backend/`, `website/`, `cpanel/`, and shared `docs/`).

## Directory Layout

- `.agents/rules/*.md` — Persistent architectural laws, domain invariants, and UI/API guardrails (109 rules, flat one-level discovery).
- `.agents/skills/<name>/SKILL.md` — Progressive-disclosure procedures, generators, and audit workflows (42 skills).
- `.agents/agents/<name>.md` — Specialized workspace subagents (4 subagents).

## Rules & Activation Modes

All rules use native Antigravity `snake_case` triggers and remain under the 24,000-byte per-file limit:

- **`always_on` (6 rules)**: Active on every turn (`constitution`, `arabic-rtl-responses`, `concise-comments`, `ponytail`, `readable-code-layout`, `workspace-git-repos`). Total footprint stays well within the 20,000-token rules budget.
- **`glob` (102 rules)**: Automatically load when reading or editing matching workspace files across `backend/`, `website/`, `cpanel/`, `docs/`, and `.agents/`.
- **`model_decision` (1 rule)**: Loaded on demand when task intent matches `description` (`use-code-search-for-projects`).
- **`manual`**: Invoked explicitly via `@<rule-name>` when needed.

## Skills

Skills load progressively from their `name` and `description` metadata and can also be invoked explicitly with `/<skill-name>`:

- **Planning & Documentation**: `/create-plan`, `/exec-plan`, `/go-doc`
- **Backend & Realtime**: `/backend-requester-governance`, `/backend-able-can-gql-contract`, `/backend-requester-read-select-hydrate`, `/backend-requester-whitespace-normalization`, `/gql-schema-bridge-generator`, `/gql-union-routing-reference`, `/orm-model-generator`, `/meeting-realtime-socket`, `/meeting-livekit-token`, `/nodejs-socket-server-event`, `/nodejs-socket-client-driver`, `/socket-event-mirroring`
- **Website (Customer SSR)**: `/website-platform-governance`, `/website-route-static-before-parametric`, `/website-confirm-modal`, `/website-entity-picker`, `/website-form-field-group`, `/website-customer-*`, `/website-meeting-*`, `/website-link-href-audit`, `/website-semantic-color-audit`, `/website-utils-style-prop-audit`
- **Manual-Only Audit Skill**: `/website-text-clr-audit` (`disable-model-invocation: true` — run explicitly via slash command)
- **CPanel (Supervisor SSR)**: `/cpanel-platform-governance`, `/cpanel-supervisor-home`, `/cpanel-supervisor-read-directory`

## Custom Subagents

- `backend-architect` — Scoped to `backend/` (requesters, ORM, GraphQL, sockets, LiveKit, MyFatoorah).
- `website-specialist` — Scoped to `website/` (Customer SSR, Utils/theme tokens, customer portal, Meeting shell).
- `cpanel-specialist` — Scoped to `cpanel/` (Supervisor SSR, dashboard, read directories, plans, settings).
- `governance-reviewer` — Strictly read-only reviewer for Constitution, invariants, security, and GQL mirror parity audits.

## Authoritative Project References

- Full Constitution: `docs/governance/constitution-full.md`
- Documentation Map: `docs/README.md`
- Workspace Overview: `docs/workspace-overview.md`
- Platform Invariants: `docs/invariants/backend.md`, `docs/invariants/website.md`, `docs/invariants/cpanel.md`
