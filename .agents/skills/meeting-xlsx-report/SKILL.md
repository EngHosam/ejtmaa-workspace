---
name: meeting-xlsx-report
description: "Ships or extends the authenticated Arabic RTL Excel (.xlsx) report for completed Ejtmaa meetings across backend (Customer exportReport Ability, bounded _Meeting.canExportReport extra, XlsxReportHelper + MeetingReportHelper 6-sheet builder, MeetingReportController on CustomerCustomRouter) and website (API.CUSTOM.CUSTOMER.MEETING_REPORT, raw-Axios useCustomerMeetingReport hook with HTTP 200 JSON error guard, CustomerMeetingDetailsScreen CTA). Use when modifying meeting report sheets/columns/formulas, debugging report downloads, or authoring a new authenticated Arabic RTL .xlsx export."
---

# Meeting Arabic Excel (`.xlsx`) Report

## When to Use

- Adding or changing sheets, columns, status labels, formulas, or formatting in the completed meeting Arabic `.xlsx` report.
- Changing who can export a meeting report or which meeting statuses allow export.
- Debugging `.xlsx` style corruption, RTL sheet direction, scientific-notation ID/phone cells, Arabic filename headers, or HTTP 200 JSON error blobs on download.
- Authoring another authenticated Arabic RTL `.xlsx` download across `backend/` and `website/`.

## Read First

- `docs/platforms/backend/contracts/meeting-report.md`
- `docs/platforms/website/flow-customer-meetings.md` (§6.6, §12.8)
- `.agents/rules/backend-xlsx-report-conventions.md`
- `.agents/rules/website-binary-blob-download.md`
- `.agents/rules/meeting-lifecycle-approve-lock.md`
- `.agents/rules/sequelize-include-by-association-name.md`
- `.agents/skills/backend-able-can-gql-contract/SKILL.md`
- `.agents/skills/gql-schema-bridge-generator/SKILL.md`

## Instructions

1. **Enforce permission once in `Customer.can` and mirror bounded detail GQL**
   - Keep export authorization in `CustomerModel.can("MEETING", { sub: "exportReport", meeting })` (`backend/src/app/orm/models/Customer.ts`): org ownership (`NOT_PERMIT`) + `status === "COMPLETED"` (`MEETING_NOT_COMPLETED`), with no active-subscription gate.
   - Expose `_Meeting.canExportReport: _Ability` only on root-one detail (`MeetingBridge.loadExtra` inside `prepareType !== "one"` guard). If SDL changes, run `yarn generate-types` in `backend/` and mirror `customer.graphql` + `customer.ts` to `website/src/types/gql/`.

2. **Keep report math pure, deterministic, and non-Cartesian (`MeetingReportHelper.ts`)**
   - Load root with `Meeting().findByPk(meetingId, { include: ["organization", "chairperson"] })` and `hasMany` children in parallel via `Promise.all([meeting.getParticipants({ include: ["member"] }), meeting.getAgendaItems(), meeting.getDecisions({ include: ["votes"] })])` using association names only.
   - Reuse Arabic enum labels from `backend/src/resources/trans/ar/general.ts` (`arGeneral.enums.*`).
   - Keep participant/agenda/decision comparators deterministic with ID tie-breakers.
   - Derive Sheet 4 (`ملخص القرارات`) tallies strictly from the exact per-`(decision, eligibleVoter)` cell classification used in Sheets 5 & 6 (filtering out non-eligible/`VIEWER`/orphan votes first), preserving `yes + no + notVoted + absent === eligible` for opened decisions, `notVoted=0`/`absent=0`/`"—"` for `NEW`+0-votes, and 0-decision empty-state rows across all 6 sheets.
   - Update the inline module-tail IIFE self-check whenever accounting or filename logic changes (keep it <1 ms; do not call `XLSX.write` at boot).

3. **Respect `xlsx-js-style` OOXML & streaming constraints (`XlsxReportHelper.ts`, `MeetingReportController.ts`)**
   - Use 6-char hex RGB values **without `#`**, `Workbook.Views = [{ RTL: true }]`, stub cells across every `!merges` span, and `isText: true` (`t: "s"`, `z: "@"`, `numFmt: "@"`) for membership/ID/mobile columns.
   - Stream the in-memory `Buffer` over `GET /website/custom/customer/meetings/:id/report` (`CustomerCustomRouter` registered **before** `GlobalCustomRouter` in `backend/src/app/http/routes/website.ts`), validating `validator.isUUID(meetingId)` first and setting `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, and dual pure-ASCII + codepoint-safe RFC 5987 `Content-Disposition`.
   - Keep `exposedHeaders: ["Content-Disposition"]` in `backend/src/resources/configs/http/express.ts`.

4. **Keep website download transport decoupled from `ParserMiddleware` (`useCustomerMeetingReport.ts`, `CustomerMeetingDetailsScreen.tsx`)**
   - Use raw `Axios.get<Blob>` against `URLS(myInstance).BASE_URL` + `API.CUSTOM.CUSTOMER.MEETING_REPORT(id)` (`encodeURIComponent(id)`), passing `token` and `language` only when non-empty and omitting `organizationId`.
   - Guard resolved HTTP 200 responses whose `content-type` is `application/json` or not `spreadsheetml`: parse JSON safely, toast `messages.main` via `toast.showToast`, and route `NOT_VALID_CREDENTIAL`/`NOT_AUTH` through `useWebCoreErrorsFunnel` with `throwResolved` omitted/`false`.
   - Parse `filename*=UTF-8''...` before `filename="..."`, guard SSR and concurrent clicks via `useRef`, defer `URL.revokeObjectURL`, and bind the `CustomerMeetingDetailsScreen` `FormActionButton` (`tone="primary"`, `downloadReportButton`) strictly to `canExportReport` + `exportingReport` (never `formLoading`).

5. **Verify without starting dev servers**
   - `backend/`: `yarn type-check`, `yarn run build:js`, and an offline Node round-trip check (`XLSX.read(buffer, { type: "buffer", cellStyles: true, cellNF: true })`) verifying 6 Arabic sheet names, `RTL === true`, `@` text cells, zero `rgb="#` in OOXML, and surrogate-pair filename encoding.
   - `website/`: `yarn type-check`.

## Compliance Checklist

- [ ] `Customer.can("MEETING", { sub: "exportReport" })` owns authorization; no subscription gate; `_Meeting.canExportReport` is detail-only.
- [ ] No files written to `backend/static/reports/`; in-memory `Buffer` streamed with `no-store` + `nosniff`.
- [ ] All `xlsx-js-style` RGB strings are 6-hex without `#`; `!merges` spans have stub cells; RTL view enabled; ID/phone/membership cells use `z: "@"`.
- [ ] Sequelize `include` uses association names only and avoids multi-`hasMany` Cartesian joins.
- [ ] `CustomerCustomRouter` stays registered before `GlobalCustomRouter` in `routes/website.ts`; CORS exposes `Content-Disposition`.
- [ ] `useCustomerMeetingReport` uses raw `Axios.get` (never `myInstance.getAxios()`), guards HTTP 200 JSON error blobs, and omits `throwResolved` on `useWebCoreErrorsFunnel`.
- [ ] `ar`/`en` mirrors synced (`backend` `messages.ts`, `website` `translations/{ar,en}.ts`, `website/src/types/gql/**`).
- [ ] `yarn type-check` passes in both `backend/` and `website/`.
