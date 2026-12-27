---
trigger: glob
globs: "**/website/src/app/ui/components/form/FormAvatarField.tsx, **/website/src/app/ui/components/customer/IdentityAvatar.tsx, **/website/src/app/helpers/entityMedia.ts, **/website/src/app/helpers/media.ts, **/website/src/app/ui/components/**/*Form*.tsx, **/docs/platforms/website/flow-form-foundation.md, **/docs/platforms/website/flow-customer-members.md, **/docs/platforms/website/flow-customer-organization.md"
description: "FormAvatarField contract — optional name (default avatar_file) + multipart helpers + Ejtmaa identity chrome"
---

# Website FormAvatarField

Applies when adding or changing the shared avatar/logo form field or its upload/URI helpers. Authority: `docs/platforms/website/flow-form-foundation.md` §3.3.

## Contract

1. Form field name is optional prop **`name`**, default **`avatar_file`**. Organization settings uses `name="logo_file"`. Value is the uploaded filename string.
2. Immediate upload via `uploadEntityMediaFile` → `API.ACTIONS.MULTIPART_UPLOAD` → store `uploadedName` with `useFormInput`.
3. Helpers stay minimal:
   - `website/src/app/helpers/entityMedia.ts` — `uploadEntityMediaFile` only
   - `website/src/app/helpers/media.ts` — `mediaStaticRoot` / `mediaImageUri` only
4. Do **not** invent parallel upload helpers, EntityMedia payload types, or Masdaria-only paths that do not exist in this repo.
5. Visual language is **Ejtmaa identity**: navy circle (`primaryActionBackground` + `FiUser` / image) + quiet accent text action. Image **fills** the circle with `absolute` + `w/h 100%` + `cover` (same fill contract as `IdentityAvatar`). Forbidden as the default chrome: Masdaria-style large camera chip, stretched full-width input shell around the avatar, or decorative overlays that fight `IdentityAvatar`.
6. Preview resolve order: local object URL → form field value → optional `currentAvatarUrl`.
7. Accept `image/png,image/jpeg`. Show a compact loading state while uploading; revoke object URLs on replace/unmount.

## Forbidden

- Copying Masdaria UI structure and calling it “ported” without matching Ejtmaa tokens/composition.
- Writing the raw `File` into the form reducer instead of the uploaded filename.
- Importing `customer/IdentityAvatar` into `form/` (reverse dependency) — mirror tokens inline instead.
- Inventing a second avatar component for logos — reuse `FormAvatarField` with `name`.

## Reference

- Field: `website/src/app/ui/components/form/FormAvatarField.tsx`
- Consumers: `CustomerMemberFormScreen`, `CustomerOrganizationScreen`
- Flow: `flow-form-foundation.md`, `flow-customer-members.md` §5.2, `flow-customer-organization.md` §5
