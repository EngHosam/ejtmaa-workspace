---
trigger: glob
globs: "**/cpanel/**"
description: "Govern SSR control-panel work under cpanel using the documented foundation"
---

# CPanel Platform Governance

Use the documented cpanel foundation before changing `cpanel/`:
- `docs/platforms/cpanel/overview.md`
- `docs/platforms/cpanel/supervisor-home.md`
- `docs/platforms/cpanel/supervisor-state-lanes.md`
- `docs/platforms/cpanel/repository-inventory.md`
- `docs/platforms/cpanel/component-structure.md`
- `docs/platforms/cpanel/ui-foundation.md`
- `docs/platforms/cpanel/data-flow-and-gql.md`
- `docs/invariants/cpanel.md`
- `.agents/skills/cpanel-platform-governance/SKILL.md` for repeatable implementation and review workflow guidance

Current cpanel constraints:
- `cpanel/` is its own git repository.
- The platform is an SSR scaffold built around `src/client/*`, `src/server/*`, and `src/resources/configs/web-core.ts`.
- Respect the current folder ownership split: `resources/`, `services/`, `ui/base/`, `ui/components/`, `ui/layouts/`, `ui/pages/`, and `types/`.
- `ui/base/` is infrastructure bound to the shared framework/tooling layer; product/business reusable UI belongs in `ui/components/`.
- Use `ui/base/components/Utils.tsx` plus `resources/configs/theme.ts` and `resources/configs/utils.ts` as the control-panel UI foundation instead of inventing a parallel styling system.
- When composing through `Utils`, prefer existing component props (`bg`, `flt`, spacing, layout, typography, etc.) over `baseCssStyle`/`cssStyle`; use raw style escapes only for behavior that the primitive props do not already expose.
- For `SupervisorMainLayout`, keep one shared shell tree and let CSS/media queries own desktop-vs-mobile presentation; do not branch the full shell into separate desktop/mobile layouts or add layout-wide viewport-mode state when CSS can express the behavior.
- When a helper module belongs to one shared layout only, colocate it under that layout instead of placing it in a generic component file.
- Extend cpanel-specific `@my-ssr/web-core` route metadata only through `src/types/extends/global.ts`; do not invent route/layout fields in ad-hoc local typings.
- Do not place cpanel auth-routing middleware in `web-core.router.beforePageLoading`; keep router middleware invocation in the page lifecycle layer (`src/app/ui/base/core/MyPage.tsx`) because the earlier hook can run before `services.boot.server(...)` finishes `/custom/start` hydration during SSR prepare flow.
- For nested translation objects, bind `useTranslator` at the nested object node and read direct keys from that bound translator; do not fall back to dotted runtime key strings or mixed nested access styles.
- Keep route pages orchestration-first: extract only truly reusable UI into `ui/components/`, and do not create feature-specific wrapper components when shared primitives are the real reusable layer.
- Auth routes compose `ui/components/auth/AuthPageShell.tsx` the same way `website/` does: split brand panel + form card. Do not replace that shell with a generic admin card/`Container` width contract. Login keeps the native `<form>` submit wrapper from Website DNA (`Box As={"form"}` + `FormActionButton`).
- For larger route-owned surfaces, prefer section-level extraction over both extremes:
  - do extract route-shared or module-shared sections into `ui/components/`,
  - but do not split one route/module into file-per-private-helper when those helpers are only used inside a single section.
- Prefer requester/form-boundary submission with shared action components.
- Reuse the mature organizational lessons from `website/` where concepts overlap (shared UI foundation, adapters for reads, forms for writes, thin route pages, predictable usability). Use the SSR web bootstrap (`MyPage` + `web-core`).
- Backend integration must stay aligned with the backend `/cpanel` surface and the cpanel requester typing/config files.
- Future backend-owned reads should center on adapters and the GQL path; backend-owned writes should center on forms/requesters.
- Backend GraphQL SDL and generated type mirrors consumed by `cpanel/` belong under `src/types/gql/**`, with backend remaining the source of truth and sync happening by command-based copy rather than hand-editing copied mirrors.
- `supervisor` GraphQL mirrors are a cpanel concern; do not sync `supervisor` SDL/types into `website/` unless that client explicitly starts consuming supervisor role contracts.
- Local `graphql.config.yml` helper files belong only in UI subtrees that actually host GraphQL-aware code. Generic `src/app/ui/pages/` and `src/app/ui/components/` helpers point at `base.graphql` only; `pages/supervisor/` and `components/supervisor/` helpers point at the mirrored `base` + `supervisor` pair under `src/types/gql/`.
- Implemented supervisor routes: `Login`, occupancy `Home` (`/` empty `MyPage`, not in `publicRoutes`), dashboard `SupervisorHome`, customers / meetings / subscriptions directories, plan list+form, settings, `Error`. Declare `supervisorRouter` in `cpanel/src/resources/configs/routes.ts`; every `mustAuthedAs: ["SUPERVISOR"]` path goes through it (`supervisorRouter("")` → `/supervisor`). Do not hand-write `/supervisor/...` literals on workspace routes. `Login`, `Home`, and `Error` stay absolute. `publicRoutes` is `Login` only. Do not invent org routes, customer writes, or `SupervisorSupport` unless a product task asks. List/detail: `.agents/skills/cpanel-supervisor-read-directory/SKILL.md`. Home: `.agents/skills/cpanel-supervisor-home/SKILL.md`. Lanes: `docs/platforms/cpanel/supervisor-state-lanes.md`. Register fixed `/supervisor/...` segments before parametric `:id` on the same prefix (`plans/form` before `plans/form/:id`).
- Shared `Forms` keys in this checkout: `FORM1` (placeholder), `SUPERVISOR_PLAN`, `SUPERVISOR_SETTINGS`. `ADAPTER1` remains a placeholder; directories inherit `SUPERVISOR_GQL` with mount-private identifies.
- Supervisor chrome identity is `DATA_ADAPTERS.SUPERVISOR_ME` (`useMe` / `LoadCurrentSupervisor` → `Query.me { id name email }` on `API.DATA_ADAPTERS.SUPERVISOR.GQL` = `/data_adapters/supervisor/gql`). Do not invent `me` from `auth.supervisor` (start hydrates permissions only). Do not select `avatar_url` on supervisor `_Me`; that field is not in supervisor SDL.

Interpretation rule:
- Document current behavior only when it is directly evidenced by current cpanel files.
- Treat architecture/usability/data-flow guidance as governance for future implementation unless the repo already proves the behavior.

When making material cpanel architecture or contract changes, update the cpanel docs in the same task.
