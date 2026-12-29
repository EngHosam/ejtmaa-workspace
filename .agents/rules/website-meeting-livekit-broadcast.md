---
trigger: glob
globs: "**/website/src/app/ui/components/meeting/MeetingLiveBroadcast.tsx, **/website/src/app/ui/components/meeting/MeetingHandRaisedOffIcon.tsx, **/website/src/app/ui/components/meeting/hooks/useMeetingLiveKitRoom.ts, **/website/src/app/ui/components/meeting/hooks/useMeetingLiveKitToken.ts"
description: "Website Meeting broadcast client — useMeetingLiveKitRoom room ownership, track attach lifecycle, mic vs sound, permissioned single-active screen share + camera mutual exclusion, cooperative mute-all, MeetingLiveBroadcast stage + viewer expand/minimize, raise-hand control and tile queue badges"
---

# Website Meeting broadcast (LiveKit client)

Authority: `docs/platforms/website/flow-meeting-broadcast.md`.
Join token / backend: `.agents/rules/livekit-media-plane.md`. Session `can` / linking: `.agents/rules/website-meeting-live-session.md`. Shell IA: `.agents/rules/website-meeting-shell.md`.
Workflow: `.agents/skills/website-meeting-broadcast/SKILL.md`.

## Ownership

- `useMeetingLiveKitRoom` is the **only** owner of `Room`, connection status, and media state. The component keeps no room, track, or connection state.
- Connect URL comes from the token response (`{ token, url }`). Never hardcode a LiveKit host and never add a website env key for it.
- `useMeetingLiveKitToken` stays a discriminated union: `ready` ⇒ `token` **and** `url`; anything else ⇒ both `null`. A partial payload must not reach `Room.connect`.
- Token `error` must surface as broadcast `error` (never `idle`) — an eternal spinner is a defect.
- Import `livekit-server-sdk` only in `backend/`; `livekit-client` only in `website/`.

## Track attach lifecycle (do not regress)

- The attach effect depends on **`track` only**. Adding a UI flag to it makes React `detach` → pause → clear `srcObject`, cancelling authorized playback.
- Element mute is imperative in its own effect (`el.muted = soundMuted`) — no React-controlled `muted` attribute on an attached element.
- `<audio>` carries **no** `autoPlay` / `playsInline` (playback belongs to `attach()` + `startAudio()`); `<video>` stays `muted` + `autoPlay` + `playsInline` with `position: "absolute", inset: 0` inside the `relative` tile (`objectFit: fit`, `"cover"` for cameras and `"contain"` for screen share — never add `fit` to the `[track]`-only attach effect). Because `<video>` is absolutely positioned with `z-index: auto`, every positioned tile overlay (including the `hasFloor` accent rail, top-end row, and bottom-start badge/chip) MUST render **after** `<BroadcastVideoAttach>` in DOM order so `<video>` never paints over it.
- `readPeer`: muted or unsubscribed remote (`!isLocal && !isSubscribed`) camera or screen-share publication → `videoTrack: null` / `screenShareTrack: null`. Muted mic publication → **keep** the track attached.
- Bind `RoomEvent.TrackPublished` (reconcile remote subscription while `Connected`, no redundant `syncPeers`) and `RoomEvent.TrackUnpublished` alongside `TrackUnsubscribed`, keep `syncPeers(room)` unconditional on `ParticipantConnected` (when `alive`), and reconcile local `screenShareStatus`, `videoStatus`, and `micStatus` (via live unmuted `Track.Source.Microphone` pub) inside `syncPeers` without clobbering `"unauthorized"` (catches browser native "Stop sharing" via `LocalTrackUnpublished`, mic unplug, and `republishAllTracks`).

## Selective camera subscription & room quality

- Connect with `ROOM_CONNECT_OPTIONS = { autoSubscribe: false }` and reconcile remote tracks through an explicit `Track.Source` allowlist (`shouldSubscribePublication`):
  - `Microphone` and `ScreenShare` → always subscribed (`true`).
  - `Camera` → subscribed iff `can.manageMeeting` (Chairperson or active Delegated Manager) **OR** publisher is `chairId` (featured or relocated to grid rank `-1`) **OR** publisher is `meeting.currentTalkMemberId` (active floor holder only; queued `talkTurn` hands stay manager-only). Delegated manager's own camera follows the member rule.
  - Any other `Track.Source` (`ScreenShareAudio`, `Unknown`) → `false`.
- Read `{ meeting, me, can }` from `useMeetingLiveSession()` and read-only `{ page }` from `useMeetingPage()` (never call `setPage`) directly inside `useMeetingLiveKitRoom()` (keep the zero-arg hook signature); compute `chairId` directly during render (no `useMemo` over the SyncedStore proxy), hold policy in `cameraVisibilityRef` and chair/live-page flags in `isChairRef` / `isOnLivePageRef` initialized with live values, and keep separate sync `useEffect`s placed before the room lifecycle effect.
- Guard `publication.setSubscribed(desired)` on `publication.isDesired !== desired`; pass `resync = true` **only** on `ConnectionState.Connected` to clean up any stale unsubscribed track (`!desired && !!publication.track`) or retry a missing desired track (`desired && !publication.track`) across signal resume / reconnect.
- `ROOM_OPTIONS` (all meetings): `adaptiveStream: { pixelDensity: 1, pauseVideoInBackground: false }`, `dynacast: false`, `videoCaptureDefaults: { resolution: VideoPresets.h540.resolution }`, `publishDefaults: { videoEncoding: VideoPresets.h540.encoding, audioPreset: AudioPresets.speech }` (keep `screenShareEncoding` at SDK default `h1080fps15`). Keep `<BroadcastVideoAttach>` attaching remote video via `track.attach(el)` on a sized `<video>` element so `adaptiveStream` (`ResizeObserver` / `IntersectionObserver`, `100ms` hide hysteresis, zero scroll listeners) measures tile dimensions and pauses off-screen or expanded-hidden grid tracks.
- Known and accepted ceilings: selective camera visibility is **client-side only** (not server-enforced privacy/authz; JWTs keep default `canSubscribe: true`), and `dynacast: false` keeps enabled cameras uploading simulcast layers even with zero subscribers.

## Mic vs sound

- Mic = my publish. Sound = my local playback. Two states, two controls, never merged.
- `soundStatus` starts `"enabled"` when a `Room` starts connecting (`resetMedia("enabled")`) and resets to `"muted"` on `disconnectRoom` (`resetMedia("muted")`) so idle / `LaneFailed` chrome never shows Sound active. Bind `RoomEvent.AudioPlaybackStatusChanged` **downgrade-only** (`alive && roomRef.current === room && !canPlayback` → `"muted"` + `muteAttachedRemoteAudio(room)`, plus `!room.canPlaybackAudio` check on `Connected`) so blocked autoplay never leaves a lying active button and never oscillates or leaves half-silent multi-peer rooms.
- Track effective mute synchronously in `soundMutedRef` (updated in lockstep via `updateSoundStatus`, no raw `setSoundStatus` calls outside it) separately from explicit user mute intent (`userMutedSoundRef`, reset in `resetMedia`); preserve **any** muted speaker state (manual or autoplay-downgraded) across SDK-internal `room.startAudio()` calls by guarding `alive && roomRef.current === room && soundMutedRef.current` and calling `muteAttachedRemoteAudio(room)` on `RoomEvent.SignalConnected` (`localParticipant.on(ParticipantEvent.AudioStreamAcquired, ...)`) and in a macrotask `setTimeout(..., 0)` inside `document` `visibilitychange` (clearing any pending `visibilityMuteTimer` and removing listeners on cleanup; never `queueMicrotask`), plus imperatively on `changeSoundStatus("muted")` and rejected `room.startAudio()`.
- Recovery to `"enabled"` runs `room.startAudio()` on `roomRef.current` inside the click stack in `changeSoundStatus("enabled")` (with stale-room guard `if (roomRef.current !== room) return;` on rejection that reverts to `"muted"` and re-mutes attached remote audio) or after a live local mic publish succeeds while `!userMutedSoundRef.current` (re-muting on rejection if `soundMutedRef.current` is still `true`).
- Camera and screen share never auto-publish, and non-chair roles (including Delegated Manager) start with `micStatus = "muted"`. For the **Chairperson only** (`me?.type === "CHAIRPERSON"`), `tryAutoEnableChairMic` calls `setPublishEnabled("mic", true)` **once per `Room`** (`didAutoEnableChairMicRef`, reset in `resetMedia`) on the first `ConnectionState.Connected && page === "live"` (prevents a hidden hot mic behind `MeetingPageOverlay` on reload and preserves the Chairperson's latest mic state across reconnects via LiveKit `republishAllTracks`).
- Guard all three publish kinds (`video`, `mic`, `screen`) with per-kind `pendingEnableRef` (avoiding duplicate prompts and LiveKit's 10s `waitForPendingPublicationOfSource` loop), verify live unmuted publication on settle, and set `"unauthorized"` in `.catch()` only while `roomRef.current === room && room.state === ConnectionState.Connected && enable` (an output status, never an input; mid-publish network drops still clear `pendingEnableRef` without reporting `"unauthorized"`).

## Screen share

- Permissioned, single-active, video-only via UI gate `can.shareScreen` (`STARTED && (isManager || (enterLive && screenShareMemberId === meId))`); video-only (`setScreenShareEnabled(true, { audio: false })`). Keep `screenShareSupported` SSR-safe (`useEffect` check of `navigator.mediaDevices?.getDisplayMedia`) and show the switch disabled with `title` / `aria-label` when unsupported or while the chairperson is actively sharing (`remoteChairSharing` → `screenShareChairActive`).
- Guard screen-share enable through the per-kind in-flight ref (`pendingEnableRef`), and guard both `.then()` and `.catch()` in `setPublishEnabled` against stale/disconnected rooms (stopping & unpublishing newly resolved tracks if the room disconnected while the picker was open).
- Camera and screen share are mutually exclusive on **verified publish success only** (confirm live unmuted publication before quietly disabling the opposite track; rely solely on `syncPeers(room)` as the single reconciler in both mutual-exclusion `.then()` callbacks so `"unauthorized"` is never clobbered; picker cancel leaves camera untouched).
- Render the single active `screenShareTrack` (priority: `chairId` → `managerMemberId` → `screenShareMemberId` → peer id) in the featured slot; when a non-chair participant shares in the featured slot, the chairperson's camera relocates temporarily to rank `-1` of `gridPeers` and returns once sharing stops. The active sharer sees `BroadcastLocalScreenPlaceholder` (avoiding infinite mirror); remote viewers (including the chairperson viewing a member's screen) see `fit="contain"` video plus opaque (`cardBackground` + `inputBorder`) screen-share badge and top-end Expand / Minimize button. Eligible remote tiles (and a non-manager presenting in the featured slot) show the compact top-end `screenShareAction` toggle button when `can.manageScreenShare && !remoteChairSharing` (rendered **after** `<BroadcastVideoAttach>`). Non-manager shares auto-release (`actions.releaseScreenShare()`) on the `enabled -> !enabled` falling edge, and active chair shares are never preempted by remote delegate grants (`isLocalScreenShareGrant`). Do **not** set `dir="auto"` on tile overlays or badges inside `<Flex>` (`stylis-plugin-rtl` flips CSS `direction: "ltr"` → `"rtl"` in Arabic automatically, whereas `dir="auto"` flips English LTR badges to RTL when a participant name is Arabic).
- Expanding preserves Featured `<Col>` at child index `0` inside `<Flex>` so `BroadcastVideoAttach` never unmounts/remounts (W60), keeps remote `BroadcastMicAttach` outside `<Flex>`, and auto-exits via both derived `expanded = canExpandScreen && screenExpanded` and `useEffect` reset.
- Known and accepted: LiveKit JWT grants do not restrict `canPublishSources` by `MeetingParticipant.type` — do not describe the UI gate as server authorization.

## Mute-all

- Commands are the fixed strings `ejtmaa.livekit.mute_all_videos` / `ejtmaa.livekit.mute_all_mics` over `publishData({ reliable: true })`; LiveKit excludes the sender.
- Gate the buttons on `can.muteAllMedia` (session capability), not on a local `me?.type` check.
- Known and accepted: the receiver applies any well-formed command from any peer. If enforcement is ever required, it belongs on the server (`roomAdmin` / `mutePublishedTrack`) — do not fake it with a client check and do not describe the UI gate as authorization.

## Stage

- Exclusive states only: media stack (`connected`) **or** `Loadable` (`connecting` / `idle`) **or** `LaneFailed` (`error`). No spinner or error card layered over live tiles.
- Failure copy goes through shared `LaneFailed` with `title` / `description`; pass `onRetry` only when a real retry path exists.
- Tiles keep `asp={16 / 9}` with the avatar placeholder when there is no track (sole exception: remote viewer expanded screen share drops `asp` for `flx_1` + `minH={12}` inside the single scroll owner to fill stage height with `objectFit: "contain"`); identity (name / avatar) prefers the session roster, LiveKit `name` is the fallback only.
- **One scroll owner** wraps featured chair + remote grid (`flx_1` / `minH={0}` / `overflowY: auto` + `customScroll` on org `iconSecondary`). The featured tile scrolls with the roster — do not park it outside the scroll column (`flexShrink: 0` strip or sticky featured).
- Controls float over the stage: `Absolute` (`b`, full width, `z={2}`, `pointerEvents: none`) + compact inner `Row` (`cardBackground`, `card.radius`, `shd={3}`, **no** border, `pointerEvents: auto`). Label states the current state (`Sound is on`), accessible name is the control noun (`Sound`), `aria-pressed` carries state, label hides at `SW.max_sm`. `MeetingPageOverlay` must stay above the bar (`z={3}`).
- Colors come from `useOrganization().colors` (`organization?.colors ?? defaultOrganizationColors()`), never `semanticColor` directly in this surface. Accent in that map is already paint-clamped (W62).

## Talk queue on the stage

Talk state is live-map only (`participants[*].talkTurn`, `meeting.currentTalkMemberId`) and never grants publish permission, forces unmute, or swaps the featured slot; active `currentTalkMemberId` (floor holder only, not queued `talkTurn`) enables client-side remote camera subscription for non-manager viewers. Contract: `.agents/rules/meeting-talk-queue.md`.

- **Talk queue never swaps the featured tile** (only active screen share may temporarily occupy the featured slot, relocating the chairperson to grid rank `-1`). Floor status is signalled with tile chrome, never by promoting the speaker into the featured slot.
- Tile chrome props are `queued` / `hasFloor` / `queuedAria` / `floorAria` and are mutually exclusive (`hasFloor` wins). Floor = accent border + inset start rail + accent name text + `FiMic` disc; queued = `HiOutlineHandRaised` disc on `sectionAccentBackground`. Both discs are `role="img"` with a label (they carry state), while the rail is `aria-hidden`.
- Grid order is a total rank: relocated chairperson (when a non-chair screen share is featured) → floor holder → local viewer → queued by `talkTurn` → everyone else by earliest `attendedAt ?? onlineAt`, then `participantId.localeCompare`. Keep the queued bucket on the same key the `talkQueue` page sorts by.
- Raise-hand button renders on `can.raiseHand || can.lowerHand` (never for the chair), and `raised` is `can.lowerHand` — no local pressed state.
- The raised label names the **cancel action** (`handRaised`), so it doubles as the accessible name; do not add a fixed `handAria` noun that contradicts it. `aria-pressed` carries state.
- Pressed icon is `MeetingHandRaisedOffIcon` (local `IconType`: `HiOutlineHandRaised` path + `FiMicOff`-style slash) so the cancel meaning survives at `SW.max_sm` where the label is hidden and replaced by the ahead-count.
- The count shown is **people ahead** (lower `talkTurn`, plus the floor holder when it is not me) — never the raw `talkTurn`.
- No pulse or badge on the hand button; the ambient queue signal is the manager's `talkQueue` drawer tile.

## Forbidden

- Mounting the broadcast outside the `STARTED` stack in `Meeting.tsx`, or creating a second `Room` anywhere.
- Playing back the local mic (self-echo).
- Putting visibility policy or chair/page values (`canSeeAllCameras`, `chairId`, `floorMemberId`, `isChair`, `isOnLivePage`) into the room-connection `useEffect` (would disconnect/reconnect `Room` on floor, delegation, or overlay page changes).
- Replacing subscriber-side `autoSubscribe: false` + `setSubscribed` with publisher-side `localParticipant.setTrackSubscriptionPermissions` without a separate audio strategy (disabling `allParticipantsAllowed` blocks `Microphone` for every omitted identity and forces O(N) allowlist resends on every join/leave).
- Adding further `Room` options (`webAudioMix`, enabling `dynacast`, etc.) or device pickers without a documented product decision.
- Deriving attendance from media join/leave.
