---
trigger: glob
globs: "**/website/src/app/helpers/ColorHelpers.ts, **/website/src/app/ui/components/meeting/hooks/useOrganization.ts, **/website/src/app/ui/components/meeting/**, **/docs/platforms/website/organization-host-routing.md"
description: "Meeting brand seeds are remapped to the association pair band in useOrganization only — do not persist"
---

# Meeting brand pair soften

Authority: `docs/platforms/website/organization-host-routing.md` §5.4, W62.

Calibration: `#2F5D50` / `#8FA99A` stay themselves.

## Law

`website/src/app/helpers/ColorHelpers.ts`:

- Keep hue of each input.
- `softenMeetingPrimary` pins saturation/lightness to `#2F5D50`.
- `softenMeetingSecondary` pins saturation/lightness to `#8FA99A`.
- Input must already be a parseable hex (hook `resolveSeed` first).
- Do not mix toward white.

## Call sites

- `useOrganization` after `resolveSeed` for both `primary_color` and `secondary_color`.
- `defaultOrganizationColors()` applies the same pair of helpers to navy / orange fallbacks.

## Forbidden

- Painting stored `primary_color` / `secondary_color` or raw `BrandColors` as meeting seeds.
- Re-implementing the remap in a page, chip, or broadcast file.
- Persisting the remapped hex on upsert / seed / `org/start`.
- Softening the customer organization form picker (that surface shows the stored value).
- Mixing either seed toward white as the meeting law.
