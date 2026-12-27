---
trigger: glob
globs: "**/backend/src/app/orm/models/MessageTemplate.ts, **/backend/src/app/orm/models/MessageChannel.ts, **/backend/src/app/orm/models/Customer.ts, **/backend/src/app/orchestrator/requesters/MessageTemplateRequester.ts, **/backend/src/app/validation/joi_rules.ts, **/backend/src/app/gql/bridges/**/MessageTemplateBridge.ts, **/backend/src/app/gql/bridges/**/MessageChannelBridge.ts, **/backend/src/app/gql/definitions/**/*.graphql, **/backend/src/app/gql/schemas/CustomerSchema.ts, **/backend/src/app/helpers/AdWhatsProDevApi.ts, **/backend/src/app/helpers/CustomerAdwhatsLists.ts, **/backend/src/resources/trans/**/general.ts, **/website/src/types/gql/definitions/**/*.graphql, **/backend/requesters.website.ts, **/website/src/types/requesters/requesters.website.ts"
description: "MessageTemplate delivery-kind + optional MessageChannel FK invariants"
---

# Message Template Domain

Authoritative contract: `docs/platforms/backend/contracts/message-template-domain.md`.

## Separation

- `MessageTemplate` stores **message library content** (and optional channel link), not SMTP/Ad Whats credentials.
- Credentials live on `MessageChannel` only (or the platform mailer for `EJTMAA_EMAIL`).

## Naming

- Template kind enum: `messageTemplateType` — `EJTMAA_EMAIL` | `CUSTOM_EMAIL` | `ADWHATS` | `ADWHATS_PRO`.
- Discriminator field on the model is `type` (not legacy `channel`).
- **Forbidden:** `messageTemplateChannel`, `WHATSAPP`, `EMAIL` as template kinds; do not confuse with `_MessageChannelType`.
- Do not invent a channel type `EJTMAA_EMAIL` — platform mail uses **no** channel row.

## Channel FK

- `message_channel_id` null **only** for `EJTMAA_EMAIL`.
- Other kinds require an org-owned channel whose `type` matches the template kind (`CUSTOM_EMAIL` / `ADWHATS` / `ADWHATS_PRO`).
- Write-path Joi/requester enforces this (not ORM nullability).
- ORM: `MessageTemplate.belongsTo(MessageChannel)` only. Do **not** add `MessageChannel.hasMany(MessageTemplate)` unless product/GQL also needs `_MessageChannel.messageTemplates` (circular import risk).
- Requester: `@requester("messageTemplate")` — website map `customer.messageTemplate`. Ability `MESSAGE_TEMPLATE` on `Customer`.
- Content by kind enforced in Joi with unused `.strip()`; persist flat `?? null` — **no** `attrsForType` (see `requester-type-conditional-strip.md`).
- `lang` is `AR` | `EN` (`messageTemplateLang`), `allowNull: false`, default `AR`. Write via `joi.select`. Pro write re-reads the approved list and overwrites `lang` (`ar`/`en` only) plus `meta_template_internal_name`. Do not trust client `lang` for Pro.
- `ADWHATS_PRO` requires form field `meta_template` (`joi.select({ raw: true })`) then persist `meta_template_id` + `meta_template_label` + `meta_template_internal_name` + `variables` JSONB map. Do **not** store SelectOption JSONB. Pro writes `body: null` (column must be nullable in Postgres). Approved-list helper keeps only `language === "ar"` or `"en"`.
- `read` must **not** echo `messageTemplate` id. Update locks `type`.
- `read` hydrate for choice/picker fields follows `requester-read-select-hydrate.md` (`toEnumForSelect` + `MessageChannel.forSelect` + `meta_template` rebuilt from id+label).
- `delete` blocked when a Meeting still references the template (`whatsapp_template_id` / `email_template_id`) via `CANNOT_DELETE_USED`.

## Content by kind

| type | subject/body | meta_template_id | variables |
|---|---|---|---|
| `EJTMAA_EMAIL` / `CUSTOM_EMAIL` | required on write | null | null |
| `ADWHATS` | body only | null | null |
| `ADWHATS_PRO` | null | required on write (+ `meta_template_label`) | JSONB `Record<string, string>` |

## GQL

- `_MessageTemplate` exposes `type`, `lang`, `messageChannel`, `subject`, `body`, `variables` (`JSONObject`), `meta_template_id`, `meta_template_label`, `meta_template_internal_name`.
- Helper root `adwhatsProApprovedTemplates(filter: { messageChannelId })` is not a Bridge. Org-owned `ADWHATS_PRO` channel with token + `adwhats_account_id` required; else `[]`.
- `_MessageChannelFilter` supports `type` + `status` (picker: `ACTIVE` + matching type).
- `MessageChannelBridge.GetOneParent` must include `MessageTemplateModel` for nested `messageChannel`.
- Meeting FKs stay `whatsapp_template_id` / `email_template_id` until an explicit rename slice.

## After SDL changes

Backend `yarn generate-types`, then mirror `base`/`customer` SDL + gql-types into `website/`.
