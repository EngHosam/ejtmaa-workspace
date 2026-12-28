# Website Form Foundation (Customer)

Customer portal contract (see `overview.md`).

## 1) Scope

Web-native requester form foundation for `website/`: the typed requester route map, shared `FORMS` identities, route-scoped create/edit form screens, shared form field surfaces, and the `useForm` / `useShallowForm` / `FormInput` hook contract — all on the website web-core form stack.

## 2) Web-native approach (governance)

- **Requester endpoint typing** — `website/src/types/requesters/requesters.website.ts` (shipped):
  - `visitor.auth`: `registerCustomer` | `login` | `resetPassword`,
  - `customer.customer`: `readSettings` | `updateSettings`,
  - `customer.member`: `read` | `create` | `update` | `delete`,
  - `customer.messageChannel`: `read` | `create` | `update` | `delete`,
  - `customer.messageTemplate`: `read` | `create` | `update` | `delete`,
  - `customer.organization`: `read` | `upsert`,
  - `customer.notification`: `deleteAll`,
  - `customer.subscription`: `subscribe`.
  - `customer.meeting`: `create` | `read` | `update` | `delete` | `approve` | participant/agenda/decision child subs (see `requesters.website.ts`).
  - Planned subs not yet shipped: `visitor.auth` `loginSocial` | `registerCustomerSocial` (Google social).
  - Endpoint builders (shipped): `API.FORMS.R("auth")(sub)` (visitor), `API.FORMS.CUSTOMER.R(requester)(sub)`.
- **Shared `FORMS` registrations** — `website/src/resources/configs/store/forms.ts` stores the requester endpoint builder (not a preselected `sub`); callers pass the truthful `sub` at send time.
  - `Forms.FORM1` — empty inherit for mockups / local tools.
  - `Forms.CUSTOMER_MEMBER` — `API.FORMS.CUSTOMER.R("member")` (shipped member create/edit).
  - `Forms.CUSTOMER_MESSAGE_CHANNEL` — `API.FORMS.CUSTOMER.R("messageChannel")` (shipped channel create/edit).
  - `Forms.CUSTOMER_MESSAGE_TEMPLATE` — `API.FORMS.CUSTOMER.R("messageTemplate")` (shipped template create/edit).
  - `Forms.CUSTOMER_ORGANIZATION` — `API.FORMS.CUSTOMER.R("organization")` (shipped org settings upsert).
  - `Forms.CUSTOMER_MEETING` — `API.FORMS.CUSTOMER.R("meeting")` (create form + details roadmap writes).
  - `Forms.CUSTOMER_SUBSCRIPTION` — `API.FORMS.CUSTOMER.R("subscription")` (subscribe → MyFatoorah payment URL).
- **Form hooks (web-core)** — same ownership split as cpanel:
  - `useForm` reads an already-existing form entry,
  - `useShallowForm` injects a form reducer entry on mount (route/modal/scoped forms),
  - the screen owns layout, `sub` selection, duplicate-submit guards (`submittingRef`), read-on-edit hydration, and after-success behavior,
  - field hooks own value/errors; submit handlers send only the `sub`,
  - temporary private `useShallowForm` forms use `removeOnExit: true` by default; create drafts that must survive SPA nav use stable `formIdentify` + `removeOnExit: false`.
- **Read-on-edit**: edit routes pass only identity; edit mode hydrates via a `read` sub on entry. Show `Loadable` during injection + edit `read` in flight. Settings-like single-path forms (organization) always `read` on enter; after successful upsert they full-`redirect` to `CustomerHome` (see `flow-customer-organization.md`).
- **Multi-path create+update**: one route identify with `path: { create, update }` — `.cursor/rules/website-multi-path-form-routes.mdc`. Typed href builders live under `resources/configs/customer/formRoute.ts`. Single-path settings forms do **not** use multi-path.
- **Customer form screens**:
  - auth: `/login`, `/register`, `/reset-password` — `API.FORMS.R("auth")`; see `flow-auth.md`,
  - member form: `/customer/members/form` (+ `/:id`) — `Forms.CUSTOMER_MEMBER`; see `flow-customer-members.md` §5,
  - message-channel form: `/customer/message-channels/form` (+ `/:id`) — `Forms.CUSTOMER_MESSAGE_CHANNEL`; see `flow-customer-message-channels.md`,
  - message-template form: `/customer/message-templates/form` (+ `/:id`) — `Forms.CUSTOMER_MESSAGE_TEMPLATE`; see `flow-customer-message-templates.md`,
  - meeting form: `/customer/meetings/form` — `Forms.CUSTOMER_MEETING` create-only path; details roadmap uses the same form identity for modal/page writes — see `flow-customer-meetings.md`,
  - organization settings: `/customer/organization` — `Forms.CUSTOMER_ORGANIZATION`; see `flow-customer-organization.md`,
  - subscription checkout: `/customer/subscription` — `Forms.CUSTOMER_SUBSCRIPTION` (`subscribe`); see `flow-customer-subscription.md`,
  - account settings: `/customer/settings` — planned (`Forms.CUSTOMER_SETTINGS` not registered yet); see `flow-settings.md`,
  - notification delete-all — see `flow-notifications.md`.
- **Shared form field surfaces** under `src/app/ui/components/form/`:
  - `FormTextField`, `FormActionButton`, `FormAvatarField`, `FormColorField`, `FormFieldGroup`, `FormChoiceField`, `FormEntityPickerField`, `FormDateTimeField`, `FormInputWrapper`, `FormProvider`,
  - template helpers: `FormTemplateVariableInsert`, `FormMessageTemplateVariablesField` (see §3.2c; consumer `flow-customer-message-templates.md`),
  - Compose from `Utils` + semantic theme tokens.
  - Modals: `ENTITY_PICKER` (`openEntityPicker`), `DATETIME_PICKER` (`openDateTimePicker`), `CONFIRM` (`confirm`), plus registered meeting form modals (`MEETING_BASICS`, `MEETING_PARTICIPANT_ADD`, `MEETING_SUBJECT`, `MEETING_TEMPLATES`) via `ModalBase` / `ModalsManager` — registry `resources/configs/store/modals.ts`.
  - **Meeting form modals are real forms** — each registered modal owns `useShallowForm` + `FormProvider` + shared `Form*` fields + `d.send({ sub })` exactly like route screens. Do **not** share the parent page form context, raw `<input>` state, or inject JSX via a generic `render` callback. Presentational `FormModal` supplies title/subtitle/chrome only. Canonical: `MeetingBasicsModal`, `MeetingParticipantAddModal`, `MeetingSubjectModal`, `MeetingTemplatesModal`.

## 3) Field surface contracts (shipped)

### 3.1 `FormTextField`

- Controlled via `useFormInput({ name })`.
- Native direction follows the page locale (**do not** set Utils `ltr` / `ta_l` on the input). Use logical `textAlign: "start"` so Arabic caret/typing works.
- Placeholder contrast (Chromium/WebKit): because the native `<input>` / `<textarea>` sets `WebkitTextFillColor: inputTextColor` for autofill readability, `"&::placeholder"` MUST also set `WebkitTextFillColor: placeholderColor` (`semanticColor.textTertiary`) with `opacity: 1` so Chromium/WebKit does not inherit dark `textPrimary` into placeholder text.
- Optional `suffix` — chrome after the input (string or node). When present, the input+suffix row is Utils `ltr` so the suffix stays on the **visual right** in both `ar` and `en`. The bare input (no suffix) still follows page direction.
- Rule: `.cursor/rules/website-form-text-field-direction.mdc`.
- Product convention for customer workspace forms: **no placeholders** unless the product owner explicitly asks.

### 3.2 `FormInputWrapper`

- Title: `variant="inputTitle"`.
- Subtitle: `variant="caption"` + `semanticColor.textTertiary` (must read quieter than the title).
- Errors: `semanticColor.stateError`.
- Optional `actionArea` — beside title (legacy/rare).
- Optional `headerArea` — **above** the input chrome (e.g. template placeholder insert chips). Prefer this over packing tools into `actionArea` next to the title.
- Optional `bareField` — no pad/border/fill chrome (choice lists, Pro variables table).
- Optional field shorthands: `fieldMinH`, `fieldPt`, `fieldPb`, `fieldAi_fs`; `fieldCssStyle` only for non-shorthand escapes.

### 3.2b `FormTextField`

- Supports `headerArea` / `actionArea` forwarded to the wrapper.
- Native input/textarea uses `ElementStyles.inputReset` in `baseCssStyle` (not `buttonReset`).
- Multiline chrome via wrapper `fieldMinH` / `fieldPt` / `fieldPb` / `fieldAi_fs`.

### 3.2c Template placeholder helpers (message templates)

| Component | Role |
|---|---|
| `FormTemplateVariableInsert` | Human-labeled chips; inserts `{{key}}` into named text field |
| `FormMessageTemplateVariablesField` | Fixed Pro variable → slot number rows; seeds defaults `1`–`4` |
| `messageTemplatePlaceholders.ts` | Shared keys + i18n label keys + `normalizeMessageTemplateVariables` |

UX locks: chip **labels** are human text (tokens only after insert into the field value); chips use `headerArea` above the input, not `actionArea` beside the title; Pro table uses “variable number” wording (not “Meta slot”). Full consumer: `flow-customer-message-templates.md` §6.

List these under shared form surfaces in §1 when adding more template helpers.

### 3.3 `FormAvatarField`

- Form field name: optional `name` prop, default **`avatar_file`**. Organization settings passes `name="logo_file"`.
- Value is the uploaded filename string (empty string clears on backend update when sent).
- Immediate multipart: `uploadEntityMediaFile` → `API.ACTIONS.MULTIPART_UPLOAD` → `uploadedName`.
- URI helpers: `mediaStaticRoot` / `mediaImageUri` (`website/src/app/helpers/media.ts`).
- Preview priority: local object URL → form field value → optional `currentAvatarUrl`.
- Visual: compact navy identity circle (`primaryActionBackground` / `FiUser` / absolute `cover` image fill) + quiet accent text action — Ejtmaa identity language (same family as `IdentityAvatar`), not Masdaria camera-chip / stretched input-shell chrome.
- Rule: `.cursor/rules/website-form-avatar-field.mdc`.

### 3.4 `FormColorField`

- Controlled via `useFormInput({ name })`.
- Native `input type="color"` swatch + hex text in one `FormInputWrapper` row.
- Optional `fallback` hex for the picker when the form value is empty/invalid (org form uses `BrandColors.navy` / `BrandColors.orange`).
- W29: `baseCssStyle` holds only `...ElementStyles.inputReset`; behavior/pseudo styles in `cssStyle`; padding via `p={0}` shorthand on the swatch.
- Placeholder contrast: its hex `<input>` sets `WebkitTextFillColor: placeholderColor` + `opacity: 1` inside `"&::placeholder"` (same Chromium/WebKit rule as `FormTextField` §3.1).
- Rule: `.cursor/rules/website-form-color-field.mdc`.

### 3.4b `FormFieldGroup`

**File:** `website/src/app/ui/components/form/FormFieldGroup.tsx`

A titled cluster of related fields inside one card. Use when two or more fields share one explanation.

| Concern | Contract |
|---|---|
| Chrome | `Col` `gap={1.15}` `p={1.15}` `w={"100%"}` — `cardBackground` + `shellBorder` + `card.radius` |
| Title | required `title` — `cardTitle` / `textPrimary` |
| Subtitle | optional `subTitle` — `caption` / `textSecondary`; omit the node when absent |
| Body | `children` (the fields). Same outer `gap` as the header block |
| Memo | `withMemo` |

Not `FormInputWrapper` (one field). Not `SectionHeading` (page chrome). Not a one-off `Col` card. Do not attach a group explanation as `subTitle` on the first field only.

Rule: `.cursor/rules/website-form-field-group.mdc`. Canonical consumer: organization identity colors (`flow-customer-organization.md` §4.1).

### 3.5 `FormChoiceField`

**File:** `website/src/app/ui/components/form/FormChoiceField.tsx`

| Concern | Contract |
|---|---|
| Control | `useFormInput({ name })` |
| Purpose | Discrete **form** values as equal-width tiles (e.g. meeting `type`) |
| Not for | List/history filters — those use `FilterOptionChip(s)` (underline tabs) |
| Selected | Soft accent fill (`canvasAccentSoftBackground`) + accent border + `FiCheck` |
| Unselected | `inputBackground` + `inputBorder` |
| Read-only | When `!setValue` **or** `readOnly` prop: `opc` muted + `cursor: not-allowed` + `disabled` |
| Wrapper | `FormInputWrapper` — default chrome via Utils shorthands; `bareField` for chrome-less lists/tables; optional `fieldMinH` / `fieldPt` / `fieldPb` / `fieldAi_fs`; `fieldCssStyle` only for non-shorthand escapes |
| Click | `extra.onClick` → `setValue(option.value)` |
| Value normalize | `choiceFieldValue(value)` — string or SelectOption `{ value }` → string (shared with conditional form branching) |
| Read hydrate | Backend `read` should return SelectOption via `toEnumForSelect` for enum-backed choices — `docs/platforms/backend/patterns/requester-read-select-hydrate.md` |

Canonical consumers: `CustomerMeetingFormScreen` type field; `CustomerMessageChannelFormScreen` / `CustomerMessageTemplateFormScreen` type (create editable / update `readOnly`); `CustomerMessageTemplateFormScreen` `lang` (`AR` / `EN`; create default `AR`; Pro `readOnly`, value from picker `language`).

### 3.6 `FormEntityPickerField` + `ENTITY_PICKER`

**Files:**

- Field: `website/src/app/ui/components/form/FormEntityPickerField.tsx`
- Modal: `website/src/app/ui/components/modals/EntityPickerModal.tsx`
- Wrapper: `SelectableEntityCard.tsx`
- Types: `modals/entity-picker/types.ts`
- Registry: `modals/entity-picker/configs/index.ts` + one file per `ident`
- Shipped config: `configs/members.tsx` (`listable: "members"`, GQL `EntityPickerMembers`, `CustomerMemberCard` + **`selected`**)
- Shipped config: `configs/messageChannels.tsx` (`listable: "messageChannels"`, `searchable: false`, filter `status: ACTIVE` + optional `type`, `CustomerMessageChannelCard` + **`selected`** — same selection chrome as members)
- Shipped config: `configs/adwhatsAccounts.tsx` (`listable: "adwhatsAccounts"`, `searchable: false`, filter `{ token }`)
- Shipped config: `configs/adwhatsProAccounts.tsx` (`listable: "adwhatsProAccounts"`, `searchable: false`, filter `{ token }`)
- Shipped config: `configs/adwhatsProApprovedTemplates.tsx` (`listable: "adwhatsProApprovedTemplates"`, `searchable: false`, filter `{ messageChannelId }`, `getLanguage`)

#### Field

| Concern | Contract |
|---|---|
| Open | `openEntityPicker({ ident, title, multi?, initValue, filter?, … })` |
| Single store | `{ value, label, avatarUrl?, language? }` or `null` when cleared |
| Multi store | `EntityPickerSelection[]` |
| Read hydrate | Backend `read` should return `{ value, label }` via related `model.forSelect(lang)` — `docs/platforms/backend/patterns/requester-read-select-hydrate.md` |
| Chrome | Chips with `IdentityAvatar` + label; empty uses `emptyLabel`; pick action button |
| Clear | `clearLabel` (optional fields only) renders a destructive text action in `FormInputWrapper.actionArea` while a value is selected; caller owns the label like every other label on this field; writes `null` (single) / `[]` (multi) |
| Read-only | When `!setValue` |

#### Modal

| Concern | Contract |
|---|---|
| Adapter id | `entity-picker-${ident}` inherit `config.inheritedAdapterIdentify` |
| Search | Optional: `searchable` (config/prop, default true). When on: draft + Enter → `committedSearch` → `buildFilter`. When off: no `SearchField` |
| Filter extras | `filter` prop → `buildFilter(search, extras)` (e.g. channel `type`) |
| List scroll | `Col` `minH` when empty/busy + `maxH` cap + `customScroll` (not `ovr_y`) so `Empty` overlay has height |
| Pagination | Map `thereMoreRecords`; `LoadMoreButton`; `mLoad({ query })` without reload |
| Selection | Single replaces; multi toggles; `SelectableEntityCard` + config `Card` |
| Confirm | Passes full selection meta including `avatarUrl` and `language` |
| Escape / route change | Closes modal |
| i18n | `ui.modals.entityPicker.*` |

Skill: `.cursor/skills/website-entity-picker/SKILL.md`. Scroll: `.cursor/rules/website-custom-scroll-contract.mdc`.

Canonical consumers: meeting chairperson (`ident="members"`); template channel (`ident="messageChannels"`); channel Ad Whats account (`ident="adwhatsAccounts"` / `adwhatsProAccounts`); Pro meta template (`ident="adwhatsProApprovedTemplates"`).

### 3.7 `FormDateTimeField` + `DATETIME_PICKER`

**Files:**

- Field: `website/src/app/ui/components/form/FormDateTimeField.tsx`
- Modal: `website/src/app/ui/components/modals/DateTimePickerModal.tsx`
- Theme helper: `website/src/resources/emotion/styles/datepicker.ts` → `datepickerTheme`
- Library CSS: `react-datepicker/dist/react-datepicker.css` via `dependencies.scss` only

#### Field

| Concern | Contract |
|---|---|
| Value | ISO string in form reducer |
| Chrome | Date chip + time chip (or `emptyLabel`) + pick action |
| Open | `openDateTimePicker({ title, initValue, minDate?, confirmLabel? })` — the modal receives the floor, **not** the copy |
| Props | `pastDateError` (required) + `minDateError` (optional, used when `minDate` is set) |
| After pick | `<= Date.now()` → `input.set(iso, [pastDateError])`; else `minDate` violated → `input.set(iso, [minDateError \|\| pastDateError])`; else `set(iso, [])` |

Two distinct errors because a floor is not always "the past": the meeting `datetime` floor is `now + 12h`, so a tomorrow-morning pick is a valid future date that still violates the rule and needs its own copy (`flow-customer-meetings.md` §6.5). Field-level ownership of the message keeps the modal copy-free and reusable.

#### Modal

| Concern | Contract |
|---|---|
| Calendar | `react-datepicker` **inline**; class `ejt-datepicker` (+ `--rtl` for `ar`) |
| Layout | Calendar **full width** of modal (flex weeks/days); not compact centered inline-block |
| Time | 5-minute chip grid (step must stay under `MEETING_MIN_LEAD_MS` so a near-term slot is selectable); scroll Col `minH={0}` + `maxH` + `customScroll` |
| Theme | `getColor(semanticColor…)` → `datepickerTheme({…})` on calendar wrapper `cssStyle` |
| Initial draft | `initValue` is shown **as stored**, even when it is below `minDate` or in the past; only the empty case falls back to the next valid 5-minute slot at or after `max(now, minDate)` |
| Invalid draft | Confirm is `disabled` while the draft is `<= now` or `< minDate`; disabled slots stay visibly disabled |
| Confirm | Returns ISO via `onSelect`; cancel / Escape closes |
| Light selected day | `primaryActionBackground` / `primaryActionText` |
| Dark selected day | `accentActionBackground` / `accentActionText` |
| i18n | `ui.modals.dateTimePicker.*` |

Rule: `.cursor/rules/website-third-party-widget-emotion-theme.mdc`. **Forbidden:** brand-hex SCSS overlay (deleted `react-datepicker-theme.scss`); silently clamping or auto-advancing the user's value to satisfy `minDate` (W59) — the picker shows what the record holds and blocks confirm instead.

Canonical consumer: meeting `datetime` (create screen + `MeetingBasicsModal`).

### 3.8 `ConfirmModal`

**File:** `website/src/app/ui/components/modals/ConfirmModal.tsx`

| Concern | Contract |
|---|---|
| API | `await confirm(description, tone?)` → `Promise<boolean>` |
| Tone | `"danger"` (default) or `"primary"` — maps to `FormActionButton` |
| Chrome | Same card shell as other modals: `semanticColor.cardBackground`, border, radius, shadow |
| Confirm | `closeMe({ onClosed: onConfirm })` then resolve `true` (WILL_CLOSE replaces `onClosed`) |
| Cancel / backdrop | resolve `false` |
| Registry | `Modals.CONFIRM` / `cancelable: true` in `resources/configs/store/modals.ts` |
| i18n | `ui.modals.confirm.*` |
| Forbidden | `window.confirm` / `window.prompt` for product confirms |

Canonical consumers: member + message-channel form delete. Rule: `.cursor/rules/website-confirm-modal.mdc`.

### 3.8b `FormModal` chrome + registered customer form modals

**Problem solved:** A generic registered `FORM` identity that accepted `render: (close) => ReactNode` stored a JSX factory on Redux modal state. That path crashed intermittently (`render is not a function`) and white-screened the customer details page.

**Shipped contract:**

| Layer | Path / identity | Role |
|---|---|---|
| Presentational chrome | `website/src/app/ui/components/modals/FormModal.tsx` | Title / optional subtitle / card shell only. **Not** registered. No `openForm`. |
| Customer form modals | `website/src/app/ui/components/customer/modals/` | One Component per write surface; each owns `useShallowForm` + `FormProvider` + `Form*` + `submittingRef`. |
| Registry | `resources/configs/store/modals.ts` | `MEETING_BASICS`, `MEETING_PARTICIPANT_ADD`, `MEETING_SUBJECT` (+ shared pickers/confirm). |

**Open helpers (data + callbacks only — ConfirmModal pattern):**

| Helper | Identity | Required open props | Form `sub`(s) |
|---|---|---|---|
| `openMeetingBasics` | `MEETING_BASICS` | `title`, `meetingId`, optional `subtitle`, `onSuccess` | `read` on enter → `update` on save |
| `openMeetingParticipantAdd` | `MEETING_PARTICIPANT_ADD` | `title`, `meetingId`, optional `subtitle`, `onSuccess` | `addParticipant` (default type `MEMBER`) |
| `openMeetingSubject` | `MEETING_SUBJECT` | `title`, `meetingId`, `mode`, `subjectLabel`, `submitLabel`, optional `initialSubject`, `onSuccess`; mode-specific `entityId` / `phase` | `createAgendaItem` / `updateAgendaItem` / `createDecision` / `updateDecision` |

**Placement (non-negotiable):** customer-only registered form modals live under `customer/modals/` — not shared `components/modals/`, not under `customer/meetings/` (screens/rows/cards). Rule: `.cursor/rules/website-customer-form-modal-placement.mdc`. Skill: `.cursor/skills/website-customer-form-modal/SKILL.md`.

**Forbidden:** Redux `render` / JSX body factories; module-level “current body” maps; editing `ModalBase` for product form bugs; sharing the parent page form into modal bodies; manual success toasts in `afterSentSuccess`.

**Failure / UX:** field Joi errors via form reducer; `Loadable` while basics `read` / inject; Save/Add `loading` scoped by `currentSub`; cancel / backdrop closes via `cancelable: true`; success → `onSuccess` (typically details `refresh`) then `closeMe({})`. Nested `ENTITY_PICKER` / `DATETIME_PICKER` remain separate registered modals.

Canonical consumer: `CustomerMeetingDetailsScreen` — `flow-customer-meetings.md` §6.3–§6.4.

### 3.9 `FormActionButton` tones

`tone`: `primary` | `neutral` | `secondary` | `danger`.

- `danger` uses `semanticColor.dangerActionBackground` + primary-on-fill text (confirm modal confirm action).
- Native `<button>` always filled via `bg` shorthand + `baseCssStyle={{...ElementStyles.buttonReset}}`; hover/cursor in `cssStyle` (`extra.onClick`).

### 3.10 Multi-action form loading

When a screen has Save + Delete (or multiple `sub` sends on one form):

- Map `saving` = `status === "SENDING" && (currentSub === "create" \|\| currentSub === "update")`
- Map `deleting` = `status === "SENDING" && currentSub === "delete"`
- Pass `loading={saving}` / `loading={deleting}` on the matching `FormActionButton`
- Both stay `disabled` while any `formLoading` / `!exist`
- Do **not** bind Save `loading` to bare `status === "SENDING"` (that spins Save during delete)

Canonical: `CustomerMemberFormScreen`, `CustomerMessageChannelFormScreen`.

### 3.11 Success toasts

Automatic via `ResMainMessageMiddleware` — do not re-toast in `afterSentSuccess`. Rule: `.cursor/rules/website-form-success-toast-automatic.mdc`. Canonical member form: `CustomerMemberFormScreen`. Organization form: after upsert → `useRouter().redirect` to `CustomerHome` (`flow-customer-organization.md`). Meeting create: after success → `d.reset()` then `CustomerMeetingDetails` with `replace: true` (`flow-customer-meetings.md`).

## 4) Verification checklist

- Website `forms.ts` registers identities storing the requester builder (not a preselected `sub`).
- `requesters.website.ts` mirrors backend `requesters.website.ts` unions (W18).
- Route-scoped forms use `useShallowForm` + `inheritedFormIdentify`; submit sends only the `sub`.
- `loading = !exist || !!formLoading`; `Loadable` during injection + edit `read` where applicable.
- Shared field surfaces live under `src/app/ui/components/form/`.
- Form success toasts are automatic — no duplicate manual toasts in `afterSentSuccess`.
- Multi-path forms use one identify + `formRoute` href builders.
- Destructive confirms use `confirm()` (`CONFIRM` modal), never `window.confirm`.
- Multi-action forms scope button `loading` by `currentSub` (§3.10).
- Customer write form modals: one registered identity each under `customer/modals/`; compose `FormModal` chrome; open with data + callbacks only (§3.8b).
- `yarn type-check` passes in `website/`.

## 5) Traceability (form foundation — shared surfaces)

| Path | Role |
|---|---|
| `website/src/resources/configs/store/forms.ts` | `CUSTOMER_MEMBER`, `CUSTOMER_ORGANIZATION`, `CUSTOMER_MEETING`, `CUSTOMER_MESSAGE_CHANNEL`, `CUSTOMER_MESSAGE_TEMPLATE`, `CUSTOMER_SUBSCRIPTION` |
| `website/src/resources/configs/customer/formRoute.ts` | `buildCustomerMemberFormHref`, `buildCustomerMeetingFormHref`, `buildCustomerMessageChannelFormHref`, `buildCustomerMessageTemplateFormHref` |
| `website/src/types/requesters/requesters.website.ts` | `customer.member`, `customer.messageChannel`, `customer.messageTemplate`, `customer.organization`, `customer.meeting` |
| `website/src/app/ui/components/form/FormInputWrapper.tsx` | `headerArea`, `bareField`, field shorthands |
| `website/src/app/ui/components/form/FormTextField.tsx` | `headerArea` / `inputReset` / direction + optional `suffix` / `::placeholder` `WebkitTextFillColor` + `opacity: 1` (§3.1) |
| `website/src/app/ui/components/form/FormTemplateVariableInsert.tsx` | human-label insert chips (§3.2c) |
| `website/src/app/ui/components/form/FormMessageTemplateVariablesField.tsx` | Pro variable → number rows (§3.2c) |
| `website/src/resources/configs/customer/messageTemplatePlaceholders.ts` | placeholder keys + normalize |
| `website/src/app/ui/components/form/FormAvatarField.tsx` | avatar / logo field |
| `website/src/app/ui/components/form/FormColorField.tsx` | color field + hex input `::placeholder` `WebkitTextFillColor` + `opacity: 1` (§3.4) |
| `website/src/app/ui/components/form/FormFieldGroup.tsx` | titled field cluster card (§3.4b) |
| `website/src/app/ui/components/form/FormChoiceField.tsx` | discrete form choice tiles |
| `website/src/app/ui/components/form/FormEntityPickerField.tsx` | entity picker field → modal |
| `website/src/app/ui/components/modals/EntityPickerModal.tsx` | `ENTITY_PICKER` shell (search + customScroll + loadMore) |
| `website/src/app/ui/components/modals/SelectableEntityCard.tsx` | selectable wrapper around page cards |
| `website/src/app/ui/components/modals/entity-picker/configs/` | per-entity gql + Card (`members.tsx`, `messageChannels.tsx`, `adwhatsAccounts.tsx`, `adwhatsProAccounts.tsx`, `adwhatsProApprovedTemplates.tsx`) |
| `website/src/app/ui/components/modals/entity-picker/configs/index.ts` | registry of idents |
| `website/src/app/ui/components/modals/entity-picker/types.ts` | selection shape (`avatarUrl`, `language`, `searchable?`) |
| `website/src/resources/configs/store/modals.ts` | `ENTITY_PICKER`, `DATETIME_PICKER`, `CONFIRM`, `MEETING_BASICS`, `MEETING_PARTICIPANT_ADD`, `MEETING_SUBJECT`, `MEETING_TEMPLATES` (no generic `FORM`) |
| `website/src/app/ui/components/form/FormDateTimeField.tsx` | datetime field → `DATETIME_PICKER` modal |
| `website/src/app/ui/components/modals/DateTimePickerModal.tsx` | datetime modal shell |
| `website/src/app/ui/components/modals/ConfirmModal.tsx` | `CONFIRM` shell + `confirm()` helper |
| `website/src/app/ui/components/modals/FormModal.tsx` | Presentational form-modal chrome (§3.8b; not registered) |
| `website/src/app/ui/components/customer/modals/MeetingBasicsModal.tsx` | `MEETING_BASICS` + `openMeetingBasics` |
| `website/src/app/ui/components/customer/modals/MeetingParticipantAddModal.tsx` | `MEETING_PARTICIPANT_ADD` + `openMeetingParticipantAdd` |
| `website/src/app/ui/components/customer/modals/MeetingSubjectModal.tsx` | `MEETING_SUBJECT` + `openMeetingSubject` |
| `website/src/app/ui/components/customer/modals/MeetingTemplatesModal.tsx` | `MEETING_TEMPLATES` + `openMeetingTemplates` |
| `.cursor/rules/website-customer-form-modal-placement.mdc` | Placement + no Redux JSX-body factory |
| `.cursor/skills/website-customer-form-modal/SKILL.md` | Repeatable customer form-modal workflow |
| `website/src/resources/emotion/styles/datepicker.ts` | `datepickerTheme` (`.ejt-datepicker`) |
| `website/src/resources/emotion/styles/scroll.ts` | `customScroll` helper |
| `website/src/app/helpers/entityMedia.ts` / `media.ts` | upload + URI |
| `website/src/app/ui/components/form/FormTextField.tsx` | direction + optional `suffix` |
| `website/src/resources/configs/urls.ts` | `ORG_PUBLIC_DOMAIN` for org subdomain suffix |
| `website/src/app/ui/components/form/FormInputWrapper.tsx` | subtitle color |
| `docs/platforms/website/flow-customer-members.md` | end-to-end member UI |
| `docs/platforms/website/flow-customer-message-channels.md` | end-to-end message-channel UI |
| `docs/platforms/website/flow-customer-organization.md` | end-to-end organization UI |
| `docs/platforms/website/flow-customer-meetings.md` | end-to-end meetings UI |
| `docs/platforms/backend/contracts/member-domain.md` §9 | member requester |
| `docs/platforms/backend/contracts/message-channel-domain.md` §5 | message-channel requester |
| `docs/platforms/backend/contracts/organization-domain.md` §9 | organization requester |
| `docs/platforms/backend/contracts/meeting-domain.md` | meeting requester + filter |

## 6) Related

- `docs/platforms/website/flow-auth.md`
- `docs/platforms/website/flow-customer-members.md`
- `docs/platforms/website/flow-customer-message-channels.md`
- `docs/platforms/website/flow-customer-organization.md`
- `docs/platforms/website/flow-customer-meetings.md`
- `docs/platforms/website/flow-settings.md`
- `docs/platforms/website/flow-notifications.md`
- `docs/platforms/website/data-flow-and-gql.md`
- `docs/invariants/website.md` (W11, W18, W62)
- `.cursor/rules/website-multi-path-form-routes.mdc`
- `.cursor/rules/website-confirm-modal.mdc`
- `.cursor/rules/requester-read-no-entity-id-echo.mdc`
- `docs/platforms/backend/patterns/requester-read-select-hydrate.md`
- `.cursor/rules/requester-read-select-hydrate.mdc`
- `.cursor/skills/backend-requester-read-select-hydrate/SKILL.md`
- `.cursor/skills/website-confirm-modal/SKILL.md`
- `.cursor/rules/website-shallow-form-submit-and-cleanup.mdc`
- `.cursor/rules/website-form-avatar-field.mdc`
- `.cursor/rules/website-form-color-field.mdc`
- `.cursor/rules/website-form-field-group.mdc`
- `.cursor/skills/website-form-field-group/SKILL.md`
- `.cursor/rules/website-third-party-widget-emotion-theme.mdc`
- `.cursor/rules/website-custom-scroll-contract.mdc`
- `.cursor/rules/website-customer-form-modal-placement.mdc`
- `.cursor/skills/website-customer-member-form/SKILL.md`
- `.cursor/skills/website-customer-message-channels/SKILL.md`
- `.cursor/skills/website-confirm-modal/SKILL.md`
- `.cursor/skills/website-customer-organization-form/SKILL.md`
- `.cursor/skills/website-customer-meeting-form/SKILL.md`
- `.cursor/skills/website-customer-form-modal/SKILL.md`
- `.cursor/skills/website-entity-picker/SKILL.md`
