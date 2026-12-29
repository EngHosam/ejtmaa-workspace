---
trigger: glob
globs: "**/website/src/app/ui/components/**/hooks/*Report*.ts, **/website/src/app/ui/components/**/hooks/*Download*.ts, **/website/src/app/ui/components/**/hooks/*Export*.ts, **/website/src/resources/configs/axios/api.ts"
description: "Website binary blob download contract: bypass sys-core ParserMiddleware, guard HTTP 200 JSON error blobs, route auth errors safely, and clean up object URLs"
---

# Website Binary Blob Download Contract

Authoritative reference: `website/src/app/ui/components/customer/hooks/useCustomerMeetingReport.ts`, `docs/platforms/website/flow-customer-meetings.md` §6.6, `docs/platforms/website/data-flow-and-gql.md`.

## Transport & headers

- **Never call `myInstance.getAxios()` with `responseType: "blob"`.** `@typescript/sys-core`'s `ParserMiddleware` spreads `response.data` as `sJson`, and `website/src/resources/configs/axios.ts` reads `res.data["__global__"]`, which crashes on a `Blob`.
- Use raw `Axios.get<Blob>` with:
  - `baseURL: URLS(myInstance).BASE_URL`
  - `responseType: "blob"`
  - `timeout: 60000`
  - `headers`: attach `token` (`auth.getToken(myInstance)`) and `language` (`myInstance.getRouter().locale`) **only** when non-empty. Never send `token: null` and never attach `organizationId` on apex customer routes.
- Encode dynamic path parameters with `encodeURIComponent(id)` in `website/src/resources/configs/axios/api.ts`.

## HTTP 200 JSON error blob guard

- Backend `ErrorsFunnelMiddleware` returns errors (`NOT_AUTH`, `NOT_VALID_CREDENTIAL`, `NOT_PERMIT`, `404`, domain denial keys) with **HTTP 200** and `Content-Type: application/json`, so Axios **resolves** the promise with a JSON `Blob`.
- Always inspect `contentType = String(response.headers?.["content-type"] || response.data?.type || "").toLowerCase()` on resolved responses before triggering a download. If `contentType.includes("application/json")` or does not match the expected binary MIME (e.g. `spreadsheetml`):
  1. Parse `await blob.text()` via `JSON.parse` inside `try/catch` (proxy error pages may be non-JSON HTML).
  2. Display any valid `parsed.messages.main` items directly via `toast.showToast(item)` (do not cast an arbitrary parsed blob to `Res` for `preMessages.showOrSaveMessages`).
  3. Route `NOT_VALID_CREDENTIAL` and `NOT_AUTH` through `myInstance.useWebCoreErrorsFunnel(...)` with **`throwResolved` omitted or `false`**. Passing `throwResolved = true` throws a `RESOLVED` error into `catch` and triggers a false network-error toast.
  4. If no main message was shown, fall back to `toast.showToast` with `myInstance.getTranslator(t => t.axios.network_error)`.
  5. Return without creating an object URL or saving a corrupt file.

## Filename, concurrency & cleanup

- Parse `Content-Disposition` checking RFC 5987 `filename*=UTF-8''...` first (with `try/catch` around `decodeURIComponent`), then quoted `filename="..."`, then a codepoint-safe (`Array.from(...).slice(0, 60).join("")`) client fallback.
- Guard SSR (`typeof window === "undefined"`) and guard concurrent double-clicks synchronously with a `useRef` (resetting both ref and React loading state in `finally`).
- Defer `window.URL.revokeObjectURL(url)` with `window.setTimeout(..., 1000)` after `anchor.click()` + `anchor.remove()`; synchronous revoke aborts downloads in Safari and Firefox.
- Keep download button `disabled`/`loading` state decoupled from `useShallowForm`'s `formLoading`.
