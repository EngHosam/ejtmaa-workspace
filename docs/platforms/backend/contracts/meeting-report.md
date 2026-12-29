# Meeting Report Contract (Completed Meeting Arabic Excel `.xlsx`)

On-demand Arabic RTL `.xlsx` report generation and authenticated binary download for completed organization meetings. Website consumer: [`../../website/flow-customer-meetings.md`](../../website/flow-customer-meetings.md) §6.6. HTTP mount contract: [`client-portal-http-website.md`](client-portal-http-website.md). Meeting domain contract: [`meeting-domain.md`](meeting-domain.md).

---

## 1) Scope & non-goals

**Shipped**

- Authenticated customer-only export of a 6-sheet Arabic RTL `.xlsx` workbook for any `COMPLETED` meeting owned by the customer's organization.
- In-memory `Buffer` generation via `xlsx-js-style` (`1.2.0`) streamed directly over HTTP — zero files written under `backend/static/reports/`.
- Bounded detail-only GraphQL ability `_Meeting.canExportReport: _Ability` (`MeetingBridge.loadExtra`, `prepareType === "one"` only) wired to the same `Customer.can("MEETING", { sub: "exportReport" })` policy enforced by the download controller.
- Accessible after subscription expiry: `exportReport` intentionally omits `Customer.getCurrentSubscription()` so organization owners retain download access to their historical completed meeting archives.

**Out of scope / intentionally omitted**

- No DB schema migrations: no `report_snapshot` column, and no `started_at` / `completed_at` columns on `meetings` (only the scheduled `datetime` is rendered).
- `MeetingParticipant.left_at` is intentionally omitted from Sheet 2 because no live-session UI control calls `actions.left()` yet.
- `TalkRecord` is intentionally omitted because live talk-queue state (`talkTurn`, `currentTalkMemberId`) is live-map-only and not persisted to `talk_records` on meeting completion (`talk-record-domain.md`).
- No supervisor (`cpanel/`) export surface and no org-host live-room download surface.

---

## 2) Authorization, HTTP surface & CORS

### 2.1 Ability & GraphQL gate

- Owner model: `CustomerModel` (`backend/src/app/orm/models/Customer.ts`).
- `Ability.MEETING.sub` includes `"exportReport"`.
- Enforcement inside `can("MEETING")`:
  1. Customer must own an organization (`ACTION_NOT_ALLOWED`).
  2. Target `meeting` resolves (`404` if missing).
  3. `meeting.organization_id === organization.id` (`NOT_PERMIT` otherwise).
  4. `meeting.status === "COMPLETED"` (`MEETING_NOT_COMPLETED` otherwise).
  5. **No** `getCurrentSubscription()` check.
- Localized denial key `MEETING_NOT_COMPLETED` in `backend/src/resources/trans/{ar,en}/messages.ts`.
- GraphQL exposure: `_Meeting.canExportReport: _Ability` in `backend/src/app/gql/definitions/customer.graphql` (mirrored to `website/src/types/gql/definitions/customer.graphql` and `gql-types/customer.ts`), resolved in `MeetingBridge.loadExtra` only when `prepareType === "one"` (never on unbounded root-many `meetings`).

### 2.2 HTTP route & controller

- Route module: `backend/src/app/http/routes/website.ts`.
- Router group: `CustomerCustomRouter = CustomRouter("/customer")(Authed(true, ["CUSTOMER"])())`, registered **before** `GlobalCustomRouter = CustomRouter("/")(Authed()())` so `/website/custom/customer/*` requests do not pass through `GlobalCustomRouter`'s middleware stack and `Authed(false)` DB queries twice.
- Endpoint: `GET /website/custom/customer/meetings/:id/report` → `MeetingReportController` (`backend/src/app/http/controllers/website/custom/MeetingReportController.ts`).
- Controller flow:
  1. `currentCustomer(this.req, true)` (`NOT_PERMIT` if missing).
  2. Validate `:id` with `validator.isUUID(meetingId)` (`404` before touching Postgres UUID columns).
  3. `await customer.can("MEETING", { sub: "exportReport", meeting: meetingId, throwMode: true })`.
  4. `await generateMeetingReport(meetingId)` → `{ buffer, asciiName, utf8Name }`.
  5. Set headers only after authorization and generation succeed:
     - `Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
     - `Content-Disposition: attachment; filename="<asciiName>"; filename*=UTF-8''<rfc5987(utf8Name)>`
     - `Cache-Control: no-store`
     - `X-Content-Type-Options: nosniff`
     - `Content-Length: String(buffer.length)`
  6. `this.res.status(200).send(buffer)`.

### 2.3 CORS

- `backend/src/resources/configs/http/express.ts` sets `exposedHeaders: ["Content-Disposition"]` inside the `cors` middleware so cross-origin `website/` clients can read the RFC 5987 filename header.

### 2.4 Failure modes

All thrown errors pass through `ErrorsFunnelMiddleware` (`backend/src/app/http/middlewares/ErrorsFunnelMiddleware.ts`), which responds with **HTTP 200** and `Content-Type: application/json` (`sJson` error envelope). Clients using `responseType: "blob"` MUST inspect `content-type` on resolved 200 responses before downloading (`../../website/flow-customer-meetings.md` §6.6).

| Condition | Thrown key | Notes |
|---|---|---|
| Missing auth token | `NOT_AUTH` | From `Authed(true, ["CUSTOMER"])` |
| Invalid/expired token or unverified/blocked user | `NOT_VALID_CREDENTIAL` | From `AuthenticationHttpMiddleware` |
| Malformed (non-UUID) `:id` or missing meeting | `404` | Checked via `validator.isUUID` before SQL |
| Customer has no organization | `ACTION_NOT_ALLOWED` | From `Customer.can("MEETING")` |
| Meeting belongs to another organization | `NOT_PERMIT` | Tenant boundary check in `Customer.can` |
| Meeting status is not `COMPLETED` | `MEETING_NOT_COMPLETED` | Localized in `ar`/`en` `messages.ts` |

---

## 3) Data loading strategy

In `generateMeetingReport(meetingId)` (`backend/src/app/helpers/MeetingReportHelper.ts`):

1. Load root with `belongsTo` associations only:
   `Meeting().findByPk(meetingId, { include: ["organization", "chairperson"] })` (throws `"404"` if absent).
2. Load the three `hasMany` collections in parallel to avoid a multi-`hasMany` SQL Cartesian product:
   - `meeting.getParticipants({ include: ["member"] })`
   - `meeting.getAgendaItems()`
   - `meeting.getDecisions({ include: ["votes"] })`

Every `include` uses registered Sequelize association names (never model factories/classes — `.agents/rules/sequelize-include-by-association-name.md`).

---

## 4) Deterministic ordering, accounting & edge cases

Pure logic lives in `buildMeetingReportModel(input)` (`MeetingReportHelper.ts`), consuming Arabic enum labels directly from `backend/src/resources/trans/ar/general.ts` (`arGeneral.enums.*`).

### 4.1 Comparators (deterministic tie-breakers)

- **Participants** (shared across Sheets 2, 5, 6): role priority `CHAIRPERSON` (0) → `MEMBER` (1) → `VIEWER` (2), then `name.localeCompare(other, "ar")`, then `memberId.localeCompare`.
- **Agenda items**: `sortOrder` ASC, then `id.localeCompare`.
- **Decisions** (shared across Sheets 4, 5, 6): phase priority `PRE_START` (0) → `DURING` (1), then `sortOrder` ASC, then `id.localeCompare`. Assigned sequential refs `ق1`, `ق2`, …, `قN`.

### 4.2 Quorum & voter eligibility

- **Eligible voters**: `type === "CHAIRPERSON" || type === "MEMBER"`. `VIEWER` rows are excluded from quorum, voting denominators, Sheet 5 (`مصفوفة التصويت`), and Sheet 6 (`سجل الأصوات التفصيلي`).
- **Attendance**: `attended = !!participant.attendedAt` (`حاضر` vs `غائب`).
- **Quorum**: `quorumMet = minMembersCount > 0 ? presentVoters >= minMembersCount : true` (`مكتمل` / `غير مكتمل`).

### 4.3 Per-(decision, voter) classification & closed accounting

1. Filter `decision.votes` to `memberId` values inside the eligible-voter set (`voterIds`) before computing `isNotOpened` or tallies. Orphan or non-eligible (`VIEWER`) vote rows cannot skew Sheet 4 or break cross-sheet totals.
2. `isNotOpened = decision.status === "NEW" && eligibleVotes.size === 0`.
3. For each eligible voter:
   - `isNotOpened` → `NOT_OPENED` (`لم يُطرح للتصويت`, `castAt: "—"`).
   - Matching eligible vote → `YES` (`موافق`) or `NO` (`غير موافق`) with `castAt` formatted in `Asia/Riyadh`. This preserves votes cast on `PRE_START` decisions even when the voter never recorded live attendance.
   - No vote on an opened decision:
     - `phase === "DURING" && !voter.attended` → `ABSENT` (`غائب`).
     - Otherwise (present non-voter on `DURING`, or any non-voter on `PRE_START`) → `NOT_VOTED` (`لم يُصوّت`).
4. Sheet 4 tallies (`yesCount`, `noCount`, `notVotedCount`, `absentCount`) are aggregated strictly from the classified cells above (`castCount = yesCount + noCount`):
   - For every opened decision (`!isNotOpened`): `yesCount + noCount + notVotedCount + absentCount === eligibleCount`.
   - For `isNotOpened`: all four buckets are `0` and all three percentage columns render `"—"` (no `NaN%` / `Infinity%`).
5. Percentages (1 decimal place, trailing `.0` trimmed, `"—"` on zero denominator):
   - `approvalOfCastLabel`: `castCount > 0 ? formatPercent(yesCount, castCount) : "—"`
   - `approvalOfEligibleLabel`: `!isNotOpened && eligibleCount > 0 ? formatPercent(yesCount, eligibleCount) : "—"`
   - `participationLabel`: `!isNotOpened && eligibleCount > 0 ? formatPercent(castCount, eligibleCount) : "—"`
6. Empty states: a completed meeting with 0 decisions still emits all 6 sheets, rendering a merged empty-state row (`لا توجد قرارات مسجّلة في هذا الاجتماع`) on Sheets 4, 5, and 6. Empty participants and empty agenda items render analogous merged empty-state rows on Sheets 2 and 3.

---

## 5) Workbook layout, styling & filenames

### 5.1 Six fixed Arabic RTL sheets

| # | Sheet name | Columns & summary rows |
|---|---|---|
| 1 | `ملخص الاجتماع` | 2-column executive summary across 4 sections: basic info (org, subject, type, status, scheduled datetime, chairperson, required quorum, meeting notify status & notify start time, report generated at, timezone `توقيت السعودية (الرياض)`), attendance & quorum summary (invited, eligible voters, present/absent voters & %, viewers total/present/absent, quorum status), invite delivery counts, and agenda + decision phase/status counts. |
| 2 | `الحضور والمشاركون` | `#`, `الاسم`, `الصفة`, `رقم العضوية` (`@`), `رقم الهوية` (`@`), `رقم الجوال` (`@`), `البريد الإلكتروني`, `حالة الحضور`, `وقت تسجيل الحضور`, `حالة الدعوة`, `القنوات المرسلة`, `القنوات الفاشلة` + bottom totals row. |
| 3 | `جدول الأعمال` | `#`, `بند جدول الأعمال`, `الحالة النهائية` + bottom totals row. |
| 4 | `ملخص القرارات` | `رقم القرار`, `نص القرار`, `المرحلة`, `نوع التصويت`, `الحالة النهائية`, `المؤهّلون للتصويت`, `موافق`, `غير موافق`, `إجمالي المصوّتين`, `لم يُصوّت`, `غائب`, `نسبة الموافقة من المصوّتين`, `نسبة الموافقة من المؤهّلين`, `نسبة المشاركة`. Includes all decisions (`PRE_START`, `DURING`, `LIVE`, `SECRET`, `NEW`, `CANCELED`, `UNDER_VOTING`, `ACCEPTED`, `REJECTED`). |
| 5 | `مصفوفة التصويت` | Eligible voters only (`CHAIRPERSON` + `MEMBER`, no `VIEWER`). Fixed cols: `#`, `اسم العضو`, `الصفة`, `رقم العضوية` (`@`), `حالة الحضور` + one dynamic column per decision (`ق1: <subject>` … `قN: <subject>`). Bottom 5 summary rows: `إجمالي الموافقين`, `إجمالي غير الموافقين`, `لم يُصوّت`, `غائب`, `الحالة النهائية للقرار`. |
| 6 | `سجل الأصوات التفصيلي` | Every decision × every eligible voter (public, secret, pre-start, new, canceled): `رقم القرار`, `نص القرار`, `المرحلة`, `نوع التصويت`, `حالة القرار`, `اسم العضو`, `الصفة`, `رقم العضوية` (`@`), `حالة حضور العضو`, `التصويت`, `وقت التصويت`. |

### 5.2 `XlsxReportHelper` & `xlsx-js-style` invariants

File: `backend/src/app/helpers/XlsxReportHelper.ts` (preserves legacy `generateXlsxReport`; adds `buildStyledXlsxWorkbookBuffer`).

- **No `#` in RGB values**: all colors in `TONE_STYLES` and `BORDER_SIDE` are 6-char hex without `#` (`0B2057`, `16366D`, `F0F4FA`, `E2EAF5`, `F7F9FC`, `DDE4EE`, `FAFBFD`, `FFFFFF`, `080E19`, plus Ejtmaa feedback pairs `D1FADF`/`067647`, `FEE4E2`/`B42318`, `FEF0C7`/`7A5200`, `D1E9FF`/`1D4ED8`, `EEF2F7`/`465366`).
- **RTL view**: `workbook.Workbook = { Views: [{ RTL: true }] }` emits `<sheetView workbookViewId="0" rightToLeft="1"/>` on every worksheet.
- **Merged spans**: every cell covered by `!merges` receives a styled stub cell matching its anchor cell so borders and fills span cleanly across merged rows.
- **Text preservation**: `isText: true` sets `t: "s"`, `z: "@"`, and `numFmt: "@"` for `membershipNumber`, `idNumber`, and `mobile`.
- **Timestamps**: `moment(value).tz("Asia/Riyadh").locale("en")` formatted as `YYYY-MM-DD hh:mm ص/م` (Western `0-9` digits; never calls global `moment.locale`).
- **Filenames**: `buildMeetingReportFileNames` produces pure-ASCII `meeting-report-YYYY-MM-DD.xlsx` (`.locale("en")`) and UTF-8 `تقرير-اجتماع-<sanitized>-YYYY-MM-DD.xlsx` truncated by Unicode codepoints (`Array.from(...).slice(0, 60).join("")`) so non-BMP characters cannot split surrogate pairs before `encodeRfc5987Value`.

---

## 6) Verification & self-check

- Module-tail inline IIFE self-check in `MeetingReportHelper.ts` (<1 ms, runs on import; no `XLSX.write` at boot) asserts voter exclusion of viewers, quorum count, decision sort order, `PRE_START` absent-voter vote preservation, orphan/viewer vote filtering, closed accounting identity, `NEW`+0-votes divide-by-zero safety, 0-decision model construction, and ASCII/UTF-8 filename sanitization.
- Existing `backend/package.json` verification scripts: `yarn generate-types`, `yarn type-check`, `yarn run build:js`.

---

## 7) Backend traceability map

| Path (under `backend/`) | Role |
|---|---|
| `src/app/orm/models/Customer.ts` | `Ability.MEETING.sub` += `"exportReport"`; org-owned + `COMPLETED` check without subscription gate |
| `src/resources/trans/ar/messages.ts` | Arabic `MEETING_NOT_COMPLETED` denial copy |
| `src/resources/trans/en/messages.ts` | English `MEETING_NOT_COMPLETED` denial copy |
| `src/app/gql/definitions/customer.graphql` | `_Meeting.canExportReport: _Ability` under bounded detail abilities |
| `src/app/gql/bridges/customer/MeetingBridge.ts` | `canExportReport` in `MEETING_ABILITY_EXTRAS` + root-one `loadExtra` |
| `src/app/gql/gql-types/customer.ts` | Generated by `yarn generate-types` (not hand-edited) |
| `src/app/helpers/XlsxReportHelper.ts` | Reusable multi-sheet RTL styled `buildStyledXlsxWorkbookBuffer` alongside legacy `generateXlsxReport` |
| `src/app/helpers/MeetingReportHelper.ts` | Pure report model, 6-sheet workbook builder, RFC 5987 filename helpers, parallel Sequelize DB loader, inline IIFE self-check |
| `src/app/http/controllers/website/custom/MeetingReportController.ts` | Authed customer `.xlsx` streaming controller |
| `src/app/http/routes/website.ts` | `CustomerCustomRouter` (`/customer`, `Authed(true, ["CUSTOMER"])`) mounted before `GlobalCustomRouter` (`/`) with `GET /meetings/:id/report` |
| `src/resources/configs/http/express.ts` | CORS `exposedHeaders: ["Content-Disposition"]` |
| `.types/controllers.ts` | Gitignored local controller type map updated with `MeetingReportController` so `yarn type-check` passes before first boot (regenerated on boot by `@nodejs/http`) |

## Related

- [`meeting-domain.md`](meeting-domain.md)
- [`client-portal-http-website.md`](client-portal-http-website.md)
- [`../../website/flow-customer-meetings.md`](../../website/flow-customer-meetings.md) (§6.6, §12.8)
- `.agents/rules/meeting-lifecycle-approve-lock.md`
- `.agents/rules/backend-xlsx-report-conventions.md`
- `.agents/rules/website-binary-blob-download.md`
- `.agents/skills/meeting-xlsx-report/SKILL.md`
