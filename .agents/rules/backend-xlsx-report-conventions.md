---
trigger: glob
globs: "**/backend/src/app/helpers/XlsxReportHelper.ts, **/backend/src/app/helpers/*ReportHelper.ts, **/backend/src/app/http/controllers/**/custom/*ReportController.ts, **/backend/src/app/http/routes/website.ts, **/backend/src/resources/configs/http/express.ts"
description: "Backend Excel (.xlsx) workbook styling, RTL, streaming security, non-Cartesian loading, route mount order, and RFC 5987 Content-Disposition conventions"
---

# Backend Excel Report Conventions

Authoritative reference: `docs/platforms/backend/contracts/meeting-report.md`, `backend/src/app/helpers/XlsxReportHelper.ts`, `backend/src/app/helpers/MeetingReportHelper.ts`, `backend/src/app/http/controllers/website/custom/MeetingReportController.ts`.

## `xlsx-js-style` OOXML & RTL invariants

- **Never prefix RGB hex values with `#`.** `xlsx-js-style` requires 6-character hex strings (`"0B2057"`, `"DDE4EE"`). Passing `"#0B2057"` writes invalid OOXML `<fgColor rgb="#0B2057"/>` that triggers Excel corruption prompts.
- **Set workbook RTL explicitly for Arabic reports:** `workbook.Workbook = { Views: [{ RTL: true }] }`.
- **Style every cell in `!merges` spans:** Populate stub cells (`{ v: "", t: "s", s: anchorStyle }`) across every merged `(r, c)` so fills and borders render cleanly across spanned headers, banners, and total rows.
- **Protect numeric identifier strings from Excel coercion:** Columns holding phone numbers, national IDs, or membership numbers MUST set `t: "s"`, `z: "@"`, and `numFmt: "@"` so Excel preserves leading zeros and never converts values to scientific notation.
- **Use deterministic Western-digit timestamps in `Asia/Riyadh`:** Format dates via `moment(value).tz("Asia/Riyadh").locale("en")` (never mutate global `moment.locale`).

## Security, streaming & `Content-Disposition`

- **Stream sensitive reports in memory — never write to `static/reports/`.** `backend/static/` is served unauthenticated by `express.static`. Tenant/PII/voting reports MUST be built via `XLSX.write(workbook, { type: "buffer", bookType: "xlsx" })` and streamed from an authenticated controller with:
  - `Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`
  - `Cache-Control: no-store`
  - `X-Content-Type-Options: nosniff`
  - `Content-Length: String(buffer.length)`
- **Safe dual `Content-Disposition` filename:** Always provide a pure-ASCII `.locale("en")` fallback (`filename="meeting-report-YYYY-MM-DD.xlsx"`) alongside RFC 5987 UTF-8 encoding (`filename*=UTF-8''...`). Truncate Unicode subjects by codepoint (`Array.from(cleaned).slice(0, 60).join("")`) — never UTF-16 `.slice()` — so non-BMP characters cannot split surrogate pairs and throw `URIError` in `encodeURIComponent`.
- **Keep CORS `exposedHeaders: ["Content-Disposition"]`** in `backend/src/resources/configs/http/express.ts` so cross-origin frontends can read the filename header.
- **Validate UUID route params before SQL:** Call `validator.isUUID(id)` and throw `"404"` before querying Postgres UUID columns.

## Query safety & route mount order

- **Never join multiple `hasMany` associations in one `findByPk({ include })`.** Load `belongsTo` relations on the root query and fetch `hasMany` collections in parallel via `Promise.all([model.getParticipants({ include: ["member"] }), ...])` using registered Sequelize association names only (`.agents/rules/sequelize-include-by-association-name.md`).
- **Mount prefix-specific custom routers before catch-all `/`.** In `backend/src/app/http/routes/website.ts`, keep `CustomerCustomRouter = CustomRouter("/customer")(Authed(true, ["CUSTOMER"])())` declared **before** `GlobalCustomRouter = CustomRouter("/")(Authed()())` so `/website/custom/customer/*` does not execute `GlobalCustomRouter` middleware and auth DB lookups twice.
