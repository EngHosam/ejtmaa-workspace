---
name: website-meeting-broadcast
description: "Ships or extends the organization-host Meeting broadcast client: useMeetingLiveKitRoom (Room.connect, peer projection, camera/mic/screen-share publish with camera mutual exclusion, local sound autoplay gate, cooperative mute-all data channel) and MeetingLiveBroadcast (featured slot + remote grid with chair relocation to rank -1 during non-chair screen share, permissioned single-active screen share + self-placeholder + viewer expand/collapse + quick top-end tile grant/revoke + one-shot release + chair supremacy, track attach components, control switches, manager mute-all on can.muteAllMedia, permissioned screen share on can.shareScreen, non-chair raise-hand control, tile queue/floor badges and ranked peer order). Use when changing LiveKit client behavior on website/, adding a media control or tile state, debugging silent audio or a black tile, or wiring a new data-channel command. For the join-token HTTP path use meeting-livekit-token; for shell drawer/header IA use website-meeting-shell; for linking/can/actions use website-meeting-live-session; for talk-queue ordering rules use website-meeting-talk-queue."
---

# Website Meeting broadcast

## When to Use

- Editing `MeetingLiveBroadcast.tsx` or `hooks/useMeetingLiveKitRoom.ts`.
- Adding a media control, tile state, or placeholder to the broadcast stage (including live-map state chrome such as the talk-queue badges and the raise-hand control).
- Adding a data-channel command, or changing mute-all behavior / its gate.
- Debugging "video works, no audio", a black/blank tile, an eternal spinner, or a control whose label contradicts its state.
- Changing the join payload consumed by the room (`{ token, url }`).

## Read first

- `docs/platforms/website/flow-meeting-broadcast.md` (whole page — §5 hook, §6 stage, §10 ceilings, §11 failure modes)
- `.cursor/rules/website-meeting-livekit-broadcast.mdc`
- `docs/invariants/website.md` W60 (media element ownership)
- `docs/platforms/backend/contracts/livekit-media-plane.md` §6 (token contract)
- `docs/platforms/website/organization-host-routing.md` §5.3, §5.5 (session capability, mount ownership)

## Instructions

1. **Locate the state, don't duplicate it.** All room/media state lives in `useMeetingLiveKitRoom`. Add a field to that hook's return type; never hold a `Room`, `Track`, or connection flag inside the component or a page.
2. **Keep the token contract intact.** `Room.connect(url, token)` runs only for `status === "ready"`. If you extend the join payload, extend the union in `useMeetingLiveKitToken` (ready ⇒ all values present) and the backend `Result` together, and keep `error` propagating to broadcast `error`.
3. **Touching an attach component?** The attach effect depends on the track only; anything else (mute, volume, sink id, `fit`) never enters the `[track]` effect (imperative separate effect for element props; `<video>` stays absolutely positioned inside its `relative` tile, so all positioned tile overlays including the `hasFloor` rail MUST render **after** `<BroadcastVideoAttach>` in DOM order; never set `dir="auto"` on tile overlays inside `<Flex>`). Do not add `autoPlay` to `<audio>`, do not convert `el.muted` into a JSX attribute, and keep the featured tile at a stable React tree index across expand/collapse toggles (W60).
4. **New publish control:** extend `MeetingLiveKitPublishKind` + `setPublishEnabled` so the success/reject → `enabled` / `muted` / `unauthorized` mapping, stale-room cleanup, and `syncPeers` call stay in one place. Screen share (`{ audio: false }`) is permissioned via `can.shareScreen` (`isManager` or present non-manager matching `screenShareMemberId` with one-shot `releaseScreenShare` on stop and chair supremacy via `remoteChairSharing` / `isLocalScreenShareGrant`), mutually exclusive with camera on verified publish success only (using `syncPeers(room)` as the sole reconciler in mutual-exclusion callbacks), and reconciles browser native "Stop sharing" via `LocalTrackUnpublished` in `syncPeers`.
5. **New playback control:** model it like `soundStatus` — default off, SDK start call inside the click stack, revert on rejection. Never merge a playback control with a publish control.
6. **New data-channel command:** add a `CMD_*` constant, publish with `{ reliable: true }`, decode in `onDataReceived`, ignore unknown payloads. Gate the sender UI on a session `can.*` capability and state plainly in docs that the receiver applies it without authority (or implement server enforcement instead).
7. **New capability gate:** add it in `useMeetingLiveSession` (type + `canNone()` + `resolveCan`) and read `can.*` in the component. Gate-only capabilities have no `actions` entry — say so in the docs row.
8. **Stage states stay exclusive:** media stack / `Loadable` / `LaneFailed`. Reuse shared chrome with copy overrides instead of hand-rolling an icon + message, and remember `LaneFailed` is an absolute fill (parent must be `relative`).
9. **Stage scroll:** one `customScroll` owner wraps the featured slot (chairperson by default, or the single active screen-share presenter while chairperson camera relocates to rank `-1` of the grid) + remote grid; featured scrolls with the roster (never a non-scrolling strip above the grid). Pad the scroll content so the floating bar does not cover the last row.
10. **Floating controls:** `Absolute` over the stage (`z={2}`) + compact `cardBackground` / `shd` cluster (**no** page-background strip, **no** border on the cluster). Keep `MeetingPageOverlay` at a higher `z`. Mute-all well chrome stays nested inside the cluster.
11. **Copy:** add both `ar` and `en` under `ui.layouts.meetingLayout.broadcast` with identical key sets. A toggle label states the current state; the accessible name is the control noun; a mute-all name says "everyone else" (LiveKit excludes the sender).
12. **Identity comes from the session roster** (`meeting.participants`), with the LiveKit peer name as fallback only. LiveKit is a media plane, not an identity or attendance source.
13. **Live-map state on the stage:** talk queue uses tile chrome and an action-row control (never swaps the featured slot and never mutates publish/mute state). Permissioned screen share (`screenShareMemberId`) is the one live-map state that temporarily promotes the active presenter into the featured slot (relocating the chairperson camera to grid rank `-1`), exposes a quick top-end tile toggle (`can.manageScreenShare && !remoteChairSharing`), auto-releases non-manager shares on stop, and respects chair supremacy (`remoteChairSharing` + `isLocalScreenShareGrant`). Tile state badges are `role="img"` with a label; decorative rails are `aria-hidden`. If you order peers by live-map state, use the same total comparator (ordering key + stable id tie-break) as the page that owns the state. Contract: `.cursor/rules/meeting-talk-queue.mdc`, skill `website-meeting-talk-queue`.
14. **Document ceilings honestly.** If the change leaves a gap (no enforcement, no retry, no recovery), add it to `flow-meeting-broadcast.md` §10 and the `organization-host-routing.md` §8 limit list rather than implying it works.
15. **Verify with existing scripts only:** `yarn type-check` in `website/` (and `backend/` when the controller changed). Then the two-browser pass in `flow-meeting-broadcast.md` §13 — including the OS-level mic-mute case before suspecting the code.
