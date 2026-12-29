# Website Flow — Meeting Broadcast (LiveKit client)

Organization-host live A/V surface inside the Meeting shell. Shell / session context: `organization-host-routing.md` §5.3–§5.5. Join-token backend contract: `../backend/contracts/livekit-media-plane.md` §6. Media-plane boundaries (LiveKit is A/V only): same page §2.

## 1) Scope

**Shipped**

- Website dependency `livekit-client@2.21.0` (exact pin) + lockfile entries.
- Backend join-token response now carries the client connect URL: `{ token, url }`.
- `useMeetingLiveKitToken` is a discriminated union — `ready` guarantees both `token` and `url`; every other status has both `null`.
- New central room hook `useMeetingLiveKitRoom` — one `Room` per ready `(token, url)`, connection status, local/remote peer projection, camera/mic publish toggles, local sound (playback) toggle, cooperative mute-all over the LiveKit data channel.
- `MeetingLiveBroadcast` replaced its temporary token probe with the real stage: featured chair tile + remote grid, per-track `<video>` / `<audio>` attach components, avatar placeholders, three control switches (camera / mic / sound), chair mute-all group.
- Stage chrome (viewport-locked Meeting shell): featured + remote grid share **one** vertical scroll owner; media controls float over the stage (`Absolute`) in a compact elevated cluster; `MeetingPageOverlay` stacks above that bar.
- Session capability `can.muteAllMedia` (chair or active delegated manager + `STARTED`) gates the mute-all group.
- Permissioned, single-active, video-only screen sharing (`can.shareScreen` = chair or delegated manager, or a present non-manager whose id matches `meeting.screenShareMemberId`; `audio: false`, camera ↔ screen share mutual exclusion, local self-placeholder card, viewer in-stage expand/collapse with `objectFit: "contain"`). When a non-chair participant shares their screen in the featured slot, the chairperson tile relocates temporarily to grid rank `-1` and returns once sharing stops. Non-manager permission is one-shot (auto-releases on `enabled -> muted` stop) and stops immediately on revoke, reassign, or chair share. Quick grant/revoke tile button appears on eligible remote tiles (and on a presenting non-manager's featured tile) for chair/delegated manager while the chair is not sharing.
- `LaneFailed` accepts optional `title` / `description`; broadcast failure and `MeetingLinkingScreen` FAILED both use it instead of hand-rolled icon + message chrome.
- i18n `ui.layouts.meetingLayout.broadcast.*` (ar + en) and `meetingLayout.linking.failedHint`.
- Client-side selective remote camera subscription (`autoSubscribe: false` + `RemoteTrackPublication.setSubscribed` allowlist) and `Room` bandwidth/quality tuning (`adaptiveStream: { pixelDensity: 1, pauseVideoInBackground: false }`, `dynacast: false`, `VideoPresets.h540` camera capture/encoding, `AudioPresets.speech`; screen share kept at SDK default `h1080fps15`): meeting managers (`can.manageMeeting`: Chairperson or active Delegated Manager) subscribe to all remote cameras; non-managers subscribe only to the Chairperson's camera (both featured and relocated to grid rank `-1`) and the active talk-floor holder's camera (`meeting.currentTalkMemberId`, not queued `talkTurn` hands); a delegated manager's own camera follows the member rule; `Microphone` and `ScreenShare` remain subscribed for everyone, local camera preview is unchanged, and unsubscribed remote cameras fall back cleanly to the avatar tile with zero UI/badge/i18n additions.
- Default-enabled remote audio playback (`soundStatus` starts `"enabled"` when a `Room` starts connecting, resets to `"muted"` on `disconnectRoom` idle/error, downgrades honestly to `"muted"` via `RoomEvent.AudioPlaybackStatusChanged(false)` if the browser blocks autoplay, preserves any muted speaker state — manual or autoplay-downgraded — via lockstep `soundMutedRef` across SDK-internal `AudioStreamAcquired` / macrotask `setTimeout(0)` iOS `visibilitychange` unmute loops and rejected `startAudio()` calls, and recovers via `room.startAudio()` on Sound click or successful local mic publish while not manually muted), Chairperson-only one-shot auto-mic on first `ConnectionState.Connected && page === "live"` (preserving latest mic state across reconnects via LiveKit `republishAllTracks`), per-kind `pendingEnableRef` publish guard with `ConnectionState.Connected` `.catch()` guard, and aligned `"طلبات المداخلة"` / `"Floor requests"` copy across the 9 `meetingLayout` talk-queue/hand keys.

**Not shipped**

- Server-side or peer-side authority for mute-all (see §10.1), or server-enforced track subscription permissions (see §10.7).
- LiveKit `roomAdmin` moderation (`mutePublishedTrack`, `removeParticipant`) from the website.
- Screen-share audio (`Track.Source.ScreenShareAudio`), multi-presenter screen sharing, active-speaker detection, device pickers, volume sliders, per-peer mute, pin/spotlight, recording / egress.
- Publish grants derived from `MeetingParticipant.type` (every roster member still gets LiveKit's default publish + subscribe grant).
- Media-driven attendance writes (`attended_at` / `left_at` stay on the session/socket path).
- In-UI retry for a failed room connection (page reload only), `webAudioMix`, and `dynacast` (kept `false` deliberately to avoid simulcast layer-resume delay; see §10.7).

## 2) Entry points

| Layer | Path / symbol |
|---|---|
| Mount owner | `website/src/app/ui/pages/Meeting.tsx` (`MeetingContent`) — mounts `MeetingLiveBroadcast` while `meeting.status === "STARTED"` |
| Stage component | `website/src/app/ui/components/meeting/MeetingLiveBroadcast.tsx` |
| Room hook | `website/src/app/ui/components/meeting/hooks/useMeetingLiveKitRoom.ts` |
| Token hook | `website/src/app/ui/components/meeting/hooks/useMeetingLiveKitToken.ts` |
| Session (capability + roster) | `website/src/app/ui/components/meeting/hooks/useMeetingLiveSession.tsx` |
| Org chrome | `website/src/app/ui/components/meeting/hooks/useOrganization.ts` |
| Failure chrome | `website/src/app/ui/components/Wrong.tsx` (`LaneFailed`) |
| Loading chrome | `website/src/app/ui/components/Loadable.tsx` |
| HTTP surface | `POST /website/custom/org/livekit_token` (`API.CUSTOM.ORG_LIVEKIT_TOKEN`) |

Mount chain: `MeetingLayout` (`MeetingLiveProvider` → `MeetingLiveSessionProvider` → `MeetingPageProvider`) → `MeetingShell` READY tree → `Meeting.tsx` `STARTED` stack → `MeetingLiveBroadcast`. The broadcast never mounts before linking is READY and never mounts outside `STARTED`.

## 3) Dependency

| Package | Version | Role |
|---|---|---|
| `livekit-client` | `2.21.0` (exact) | Browser SDK: `Room`, `RoomOptions`, `RoomConnectOptions`, `RoomEvent`, `ConnectionState`, `Participant`, `ParticipantEvent`, `RemoteParticipant`, `RemoteTrackPublication`, `Track`, `VideoPresets`, `AudioPresets` |

Transitive additions in `website/yarn.lock`: `@livekit/protocol@1.50.4`, `@livekit/mutex@1.1.1`, `@bufbuild/protobuf@^1.10.0`, `jose@^6.1.0`, and an `events@^3.3.0` range folded into the existing `events@3.3.0` entry.

`livekit-server-sdk` stays backend-only — the website never mints a token. `MeetingLiveBroadcast` imports `Track` as `import type` (it renders tracks, it does not construct a room); only the hook imports runtime symbols.

## 4) Token → connect contract

Backend `MeetingLiveKitTokenController` returns `{ token, url }`, where `url` is `LiveKitHelper.clientUrl()` (normalized to `ws` / `wss`). Consequence: the website has **no** LiveKit URL env key and must not hardcode a host — the connect URL always arrives with the JWT that authorizes it.

`useMeetingLiveKitToken` public shape:

```ts
| { status: "idle" | "pending" | "error"; token: null; url: null }
| { status: "ready";                     token: string; url: string }
```

| `status` | When |
|---|---|
| `idle` | `!can.enterLive`, or session `meeting.status !== "STARTED"`, or a missing route id (`memberId` / `memberToken` / `meetingId`) — **no** HTTP request |
| `pending` | Request in flight, or quiet network retry (3s) while still active |
| `ready` | Axios `READY` and **both** `token` and `url` mapped |
| `error` | Axios `ERROR` with a response body (`isResType`) — business/auth failure, no retry |

The union is the contract that keeps `Room.connect(url, token)` from being called with a partial payload: a response missing `url` degrades to `pending` (retry-eligible), never to a broken connect. Quiet retry uses `skipNetworkToast` (declared in `website/src/types/extends/global.ts`, honored in `resources/configs/axios.ts`).

## 5) Room hook — `useMeetingLiveKitRoom`

Takes **no arguments**. Reads `{ token, url }` from `useMeetingLiveKitToken`, reads `{ meeting, me, can }` directly from `useMeetingLiveSession` (for `can.manageMeeting`, `chairId`, `meeting.currentTalkMemberId`, and strict chairperson check `me?.type === "CHAIRPERSON"`), and reads `{ page }` (read-only; never calls `setPage`) from `useMeetingPage` so Chairperson auto-mic waits for `page === "live"` without changing the hook signature. Single source of LiveKit state for the broadcast; the component holds no room, track, or connection state of its own.

### 5.1 Public shape

| Field | Type | Meaning |
|---|---|---|
| `status` | `"idle" \| "connecting" \| "connected" \| "error"` | Stage state (derived — see §5.2) |
| `videoStatus` | `"enabled" \| "muted" \| "unauthorized"` | Local camera **publish** state |
| `micStatus` | same | Local microphone **publish** state |
| `screenShareStatus` | same | Local screen-share **publish** state (video-only, `audio: false`) |
| `screenShareSupported` | `boolean` | SSR-safe client capability flag (`navigator.mediaDevices?.getDisplayMedia`) hydrated in `useEffect` |
| `soundStatus` | `"enabled" \| "muted"` | Local **playback** of remote audio (never a publish state) |
| `local` | `MeetingLiveKitPeer \| null` | Local participant projection |
| `remotes` | `Record<string, MeetingLiveKitPeer>` | Remote peers keyed by LiveKit identity (= member id string) |
| `changeVideoStatus` / `changeMicStatus` / `changeScreenShareStatus` | `(status: MeetingLiveKitToggleStatus) => void` | Publish toggles |
| `changeSoundStatus` | same signature | Local playback toggle |
| `muteAllVideos` / `muteAllMics` | `() => void` | Publish a cooperative mute-all command |

`MeetingLiveKitToggleStatus = Exclude<MeetingLiveKitMediaStatus, "unauthorized">` — callers may ask for `enabled` / `muted` only; `unauthorized` is an outcome the hook reports, never an input.

`MeetingLiveKitPeer` = `{ participantId, name, videoTrack, screenShareTrack, micTrack }`.

### 5.2 Status derivation

Internal `status` follows `RoomEvent.ConnectionStateChanged`:

| `ConnectionState` | Internal status |
|---|---|
| `Connecting`, `Reconnecting`, `SignalReconnecting` | `connecting` |
| `Connected` | `connected` (+ peer sync) |
| `Disconnected` | `disconnectRoom("error")` |

The returned value is a projection, not the raw state:

```ts
const visibleStatus = ready ? status : tokenFailed ? "error" : "idle";
```

Two reasons, both load-bearing: React effects settle a frame after the token drops (a stale `connected` must not leak into the UI), and a rejected token never reaches the room at all, so token `error` has to surface as a broadcast error instead of an eternal spinner.

`error` is terminal for the mounted stage — there is no reconnect entry point (§10.3).

### 5.3 Peer projection (`readPeer`)

Read from publications, not from cached track events:

| Field | Source | Rule |
|---|---|---|
| `participantId` | `participant.identity` | LiveKit identity is the member id string minted by the backend |
| `name` | `participant.name \|\| participant.identity` | Display name resolution prefers the session roster in the component (§6.3) |
| `videoTrack` | `getTrackPublication(Track.Source.Camera)` | **`null` when the publication is muted, or when a remote publication is not subscribed** (`!isLocal && !isSubscribed`) — a muted or unsubscribed remote camera produces no frames, so the tile immediately falls back to the avatar without waiting for SFU renegotiation |
| `screenShareTrack` | `getTrackPublication(Track.Source.ScreenShare)` | **`null` when the publication is muted, or when a remote publication is not subscribed** (`!isLocal && !isSubscribed`) — rendered in the featured slot for the single active presenter (`audio: false`) |
| `micTrack` | `getTrackPublication(Track.Source.Microphone)` | Kept even while muted — dropping it would detach the element and tear down audio playback (§6.2) |

`syncPeers` rewrites both `local` and `remotes` on every relevant room event: `ParticipantConnected`, `ParticipantDisconnected`, `TrackSubscribed`, `TrackUnsubscribed`, `TrackUnpublished`, `TrackMuted`, `TrackUnmuted`, `LocalTrackPublished`, `LocalTrackUnpublished`, and on `Connected` (plus whenever reactive subscription reconciliation changes a remote track's desired state). `RoomEvent.TrackPublished` reconciles the new publication's subscription directly without a redundant `syncPeers` call (the peer map updates on `TrackSubscribed` / `TrackUnsubscribed`). `syncPeers` also reconciles `screenShareStatus`, `videoStatus`, and `micStatus` (via live unmuted `Track.Source.Microphone` publication `!!localMicPub?.track && !localMicPub.isMuted`, since `readPeer` intentionally keeps muted `micTrack` attached) against live local publications without clobbering `"unauthorized"` — so clicking the browser's native floating "Stop sharing" bar (`RoomEvent.LocalTrackUnpublished`), unplugging a mic, or reconnecting via `republishAllTracks` keeps all three publish switches accurate.

### 5.4 Publish control

`setPublishEnabled(kind, enable)` requires a room in `ConnectionState.Connected` (`connectedRoom` guard), guards screen-share enable with `canCaptureScreen()`, and guards **all three** publish kinds (`video`, `mic`, `screen`) with a per-kind in-flight ref (`pendingEnableRef`) to prevent duplicate prompts or LiveKit's 10-second `waitForPendingPublicationOfSource` loop (while leaving disables unblocked), then calls `setCameraEnabled` / `setMicrophoneEnabled` / `setScreenShareEnabled(true, { audio: false })` (or `setScreenShareEnabled(false)`):

- stale/disconnected room on settle (`roomRef.current !== room || room.state !== ConnectionState.Connected`) → stops & unpublishes any newly resolved track (`enable && pub?.track`) and returns without mutating state,
- screen share and camera are **mutually exclusive on verified publish success only**: confirming a live unmuted `ScreenShare` publication quietly disables an active camera (`setCameraEnabled(false)`), and confirming a live unmuted `Camera` publication quietly disables an active screen share (`setScreenShareEnabled(false)`). Both mutual-exclusion `.then()` callbacks rely solely on `syncPeers(room)` as the single status reconciler (preserving `"unauthorized"` with no redundant manual setters). Cancelling the browser picker rejects without touching the camera,
- microphone publish confirms a live unmuted `Track.Source.Microphone` publication before setting `micStatus` to `"enabled"`, and when `active && !userMutedSoundRef.current` calls `room.startAudio()` to unlock playback across all attached audio elements and restore `soundStatus` to `"enabled"` (guarded by `roomRef.current === room && !userMutedSoundRef.current`; on rejection, if `roomRef.current === room && soundMutedRef.current`, calls `muteAttachedRemoteAudio(room)`),
- reject (denied browser permission, missing device, cancelled picker) → only when `roomRef.current === room && room.state === ConnectionState.Connected && enable`, status becomes `unauthorized` (a failed disable or mid-publish network drop never clobbers into `"unauthorized"`, while `pendingEnableRef` still clears).

Camera and screen share never auto-publish, and non-chair roles (including Delegated Manager, Members, and Viewers) start with mic `muted`. For the **Chairperson only** (`me?.type === "CHAIRPERSON"`), `tryAutoEnableChairMic` calls `setPublishEnabled("mic", true)` **once per `Room`** on the first `ConnectionState.Connected && page === "live"` (`didAutoEnableChairMicRef`, reset in `resetMedia`): waiting for `page === "live"` prevents a hidden hot mic behind `MeetingPageOverlay` after an F5 reload onto `MeetingInitPage`, and firing at most once per `Room` guarantees that a brief signal/full reconnect preserves the Chairperson's latest mic state via LiveKit's `republishAllTracks` instead of re-unmuting a manually muted Chair.

### 5.5 Mic vs sound (two different controls)

| Control | State | Effect |
|---|---|---|
| Mic | `micStatus` | Publishes / mutes **my** microphone for everyone else |
| Sound | `soundStatus` | Mutes **my** playback of remote audio only — never touches any publication |

`soundStatus` starts `"muted"` only while idle/disconnected (`disconnectRoom` calls `resetMedia("muted")` so `LaneFailed` and idle chrome never light up Sound in active fill) and switches to `"enabled"` as soon as a `Room` starts connecting (`new Room(...)` → `resetMedia("enabled")`, resetting `soundMutedRef.current = false` and `userMutedSoundRef.current = false`). Every state change flows through `updateSoundStatus(nextStatus)` so `soundMutedRef` stays synchronously locked to `soundStatus === "muted"`, separate from explicit manual mute intent (`userMutedSoundRef`):

- **Honest autoplay downgrade:** `RoomEvent.AudioPlaybackStatusChanged(canPlayback)` is **downgrade-only** — when `alive && roomRef.current === room && !canPlayback` (e.g. direct F5 reload without a prior click), `soundStatus` immediately flips to `"muted"` and calls `muteAttachedRemoteAudio(room)` (and `Connected` checks `!room.canPlaybackAudio` defensively) so the button never claims to be on while silent. It never auto-flips back to `"enabled"` on `AudioPlaybackStatusChanged(true)` (avoiding Firefox/Safari muted-autoplay oscillation and preventing half-silent multi-peer rooms where an earlier paused element never had `startAudio()` called).
- **Click-stack & mic-publish recovery:** `changeSoundStatus(nextStatus)` records `userMutedSoundRef.current = nextStatus === "muted"`, calls `updateSoundStatus(nextStatus)`, imperatively calls `muteAttachedRemoteAudio(room)` on `"muted"`, and on `"enabled"` calls `room.startAudio()` **inside the click stack** on `roomRef.current` (works even while `Connecting`/`Reconnecting`, with stale-room guard `if (roomRef.current !== room) return;` on rejection so the button reverts to `"muted"` and re-mutes attached remote audio elements even on partial `Promise.all` failure). A successful local mic publish while `!userMutedSoundRef.current` also calls `room.startAudio()` to resume all remote audio elements together (and re-mutes on rejection if `soundMutedRef.current` is still `true`).
- **Preserving muted state against SDK internal `startAudio()`:** `livekit-client@2.21.0` internally invokes `room.startAudio()` (which synchronously sets `el.muted = false`) on `ParticipantEvent.AudioStreamAcquired` (first local mic capture) and on iOS Safari `visibilitychange`. The room effect binds `onAudioStreamAcquired` via `RoomEvent.SignalConnected` and a `document` `visibilitychange` handler that schedules a macrotask `setTimeout(..., 0)` (tracking and clearing `visibilityMuteTimer` on cleanup — never `queueMicrotask`, because native DOM event dispatch flushes microtasks between listeners before LiveKit's later-registered iOS `visibilitychange` listener runs). Both guard `alive && roomRef.current === room && soundMutedRef.current` and call `muteAttachedRemoteAudio(room)`, preserving **any** muted state (manual or autoplay-downgraded) while keeping `BroadcastMicAttach` untouched.

### 5.6 Mute-all (cooperative, data channel)

| Command | Payload string |
|---|---|
| Cameras | `ejtmaa.livekit.mute_all_videos` |
| Microphones | `ejtmaa.livekit.mute_all_mics` |

Sent with `localParticipant.publishData(..., { reliable: true })`; LiveKit delivers to other participants only, so the sender's own media is untouched. A receiver decodes the payload and applies `setPublishEnabled(kind, false)` locally. Unknown payloads are ignored.

This is a request, not enforcement — see the ceilings in §10.1 and §10.2.

### 5.7 Lifecycle

One effect owns the room, keyed on `ready` / `token` / `url` plus the stable callbacks:

1. Not ready → `disconnectRoom("idle")` and stop.
2. `new Room(ROOM_OPTIONS)` (§5.8), `status = "connecting"`, `resetMedia("enabled")`.
3. Bind the listener set (§5.3) including `SignalConnected` (`ParticipantEvent.AudioStreamAcquired` `soundMutedRef` guard), `AudioPlaybackStatusChanged` (downgrade-only + `muteAttachedRemoteAudio`), `ParticipantConnected` (reconcile participant + unconditional `syncPeers` when `alive`), `TrackPublished` (reconcile publication while `Connected`), `DataReceived`, and `document` `visibilitychange` (`soundMutedRef` macrotask `setTimeout(..., 0)` guard on iOS tab return).
4. `room.connect(url, token, { autoSubscribe: false })`; on `ConnectionState.Connected` run `reconcileRoomSubscriptions(room, cameraVisibilityRef.current, true)` (`resync = true`), `syncPeers(room)`, downgrade `soundStatus` + `muteAttachedRemoteAudio(room)` if `!room.canPlaybackAudio`, and call `tryAutoEnableChairMic()`; rejection → `disconnectRoom("error")`.
5. Cleanup (unmount, token change, meeting leaves `STARTED`) → `alive = false`, clear any pending `visibilityMuteTimer`, remove `document` `visibilitychange` and `localParticipant` `AudioStreamAcquired` listeners, and `disconnectRoom("idle")` (`resetMedia("muted")`).

Two lightweight sync effects (declared before the room lifecycle effect) keep refs current without ever disconnecting or recreating `Room`: `[canSeeAllCameras, chairId, floorMemberId, syncPeers]` reconciles remote subscriptions, and `[isChair, isOnLivePage, tryAutoEnableChairMic]` updates `isChairRef` / `isOnLivePageRef` and runs the one-shot Chairperson auto-mic as soon as `Connected && page === "live"`.

`disconnectRoom(next)` clears `roomRef` first, then `removeAllListeners()` + `disconnect()`, then sets the status and resets media state — so a late event from a dying room cannot repopulate peers. An effect-scoped `alive` flag guards the listeners and the connect rejection; imperative publish toggles and mute-all are guarded by `connectedRoom(roomRef)` (requiring `ConnectionState.Connected`), while `changeSoundStatus` reads `roomRef.current` directly (so `startAudio()` also works while `Connecting`/`Reconnecting` and stays a no-op on `idle`/`error`) with a stale-room check on rejection.

### 5.8 Selective camera subscription & room quality options

#### 5.8.1 Subscription allowlist & expected scenario matrix

To keep LiveKit downstream bandwidth bounded on large meetings without touching backend tokens or stage UI, the hook connects with `autoSubscribe: false` and reconciles every `RemoteTrackPublication` through an explicit `Track.Source` allowlist (`shouldSubscribePublication`):

| Remote `Track.Source` | Subscribed when |
|---|---|
| `Microphone` | Always (`true`) |
| `ScreenShare` | Always (`true`) |
| `Camera` | `can.manageMeeting` (Chairperson or active Delegated Manager) **OR** publisher is `chairId` (featured or relocated to grid rank `-1`) **OR** publisher is `meeting.currentTalkMemberId` (active floor holder only — queued `talkTurn` hands stay manager-only) |
| Any other (`ScreenShareAudio`, `Unknown`) | Never (`false`) |

Delegated manager asymmetry is intentional: an active delegated manager sees all remote cameras (`can.manageMeeting === true`), while their **own** camera is treated like a regular member's camera (visible to the Chairperson and themselves by default; visible to everyone only while they hold `currentTalkMemberId`). Every participant always sees their own local camera preview (`local.videoTrack`).

**Expected behavior scenarios (always active across all meeting sizes):**

| Scenario | Chairperson / Delegated Manager view | Regular member view | Publisher own tile / transport note |
|---|---|---|---|
| Regular member enables camera (no floor) | Sees live remote video | Sees avatar (`autoSubscribe: false`, 0 video bytes, no extra badges) | Sees own local preview (`local.videoTrack`) |
| Queued member (`talkTurn != null`, no floor) enables camera | Sees live remote video + hand badge | Sees avatar + hand badge (stays manager-only until granted floor) | Sees own local preview |
| Manager grants talk floor (`currentTalkMemberId = member`) | Sees live video in grid rank `0` + floor chrome | Immediately subscribes and renders live video in grid rank `0` | Zero LiveKit room reconnect |
| Floor ends (`null`) or transfers (`A → B`) | Keeps seeing all enabled cameras | Immediately unsubscribes `A` (`!isLocal && !isSubscribed` → instant avatar fallback, no frozen frame) and subscribes `B` | Zero LiveKit room reconnect |
| Chairperson enables camera (featured slot) | Sees own preview / Chair video | Subscribed and visible to everyone (`h540` cap) | — |
| Chairperson camera during non-chair screen share (grid rank `-1`) | Relocated Chair tile stays visible | Stays subscribed and visible to everyone; `adaptiveStream` downshifts to grid-tile layer | — |
| Delegated Manager viewing others | Subscribes to all remote cameras (`can.manageMeeting === true`) | N/A | Same viewing rule as Chairperson |
| Delegated Manager enables own camera (no floor vs with floor) | Chairperson sees video; Delegate sees own preview | Avatar when no floor; live video to everyone while `currentTalkMemberId === managerMemberId` | Follows regular-member publish visibility |
| Mid-meeting delegation grant / revoke (`managerMemberId`) | Promoted delegate immediately subscribes to all cameras; revoked delegate immediately drops non-chair/non-floor cameras to avatars | Unaffected | Reconciled in reactive `useEffect`; zero room reconnect |
| Active screen share (Chair, Delegate, or granted member) | Sees screen share in featured slot (`fit="contain"`) | `ScreenShare` always subscribed for everyone | Camera ↔ screen share mutual exclusion turns presenter camera off |
| Small vs large meetings (e.g. 8 vs 40 participants) | Unified policy always active | Unified policy always active | No participant-count threshold, no mid-meeting mode flip |
| Microphone audio & mute-all | `Microphone` always subscribed regardless of floor, scroll, or overlay | Same (`AudioPresets.speech`, 24 kbps, `dtx: true`, `red: true`) | Cooperative mute-all unchanged |

#### 5.8.2 Viewport, scroll, overlay, reconnect & architecture rationale

Room tuning (`ROOM_OPTIONS`, always active across all meetings):

| Option | Value | Purpose |
|---|---|---|
| `adaptiveStream` | `{ pixelDensity: 1, pauseVideoInBackground: false }` | Match downloaded simulcast layer to actual `<video>` tile size (`pixelDensity: 1` avoids 4× HiDPI bitrate on small grid tiles); pause scrolled off-screen and hidden expanded-mode grid tiles; keep video active on tab switch |
| `dynacast` | `false` | Deliberately kept off so simulcast layers stay hot with zero resume delay when a member gains the floor (§10.7) |
| `videoCaptureDefaults.resolution` | `VideoPresets.h540.resolution` (`960×540`, `25fps`) | Cap camera capture resolution for balanced bandwidth |
| `publishDefaults.videoEncoding` | `VideoPresets.h540.encoding` (`800 kbps` max) | Cap camera bitrate while keeping `screenShareEncoding` at SDK default `h1080fps15` |
| `publishDefaults.audioPreset` | `AudioPresets.speech` (`24 kbps`) | Speech-tuned Opus bitrate (keeps `dtx: true`, `red: true`) |

Observed `livekit-client@2.21.0` runtime mechanics:

- **Long-list scrolling (`IntersectionObserver`):** `BroadcastVideoAttach` attaches remote video via `track.attach(el)` on a sized `<video>` element, registering LiveKit's asynchronous browser `IntersectionObserver` + `ResizeObserver` (zero `scroll` event listeners, zero React re-renders, zero SDP renegotiation). When a tile scrolls out of the viewport (e.g. a manager scrolling a 40-member grid), LiveKit waits `REACTION_DELAY = 100ms` (hysteresis against rapid scroll flicker) and sends a lightweight `UpdateTrackSettings { disabled: true }` so the SFU stops forwarding RTP packets for that tile. Scrolling back in sends `disabled: false` immediately (~0.2–0.5s until the next keyframe resumes motion). Applies to **video only** — remote audio keeps playing while off-screen.
- **Expanded screen share:** unmounting the remote grid detaches grid `<video>` elements, so `adaptiveStream` automatically pauses hidden grid cameras until collapsed.
- **Internal drawer overlays (`MeetingPageOverlay`, `z={3}`):** the stage stays mounted underneath and `IntersectionObserver` ignores z-index occlusion, so visible tiles stay live with zero reconnect/resume flicker when closing the overlay.
- **Background browser tabs:** `pauseVideoInBackground: false` intentionally keeps video flowing on tab switch.
- **Reconnect & signal-drop recovery (`resync = true`):** reconciliation guards on `publication.isDesired !== desired` to avoid redundant `UpdateSubscription` signals. On `ConnectionState.Connected` **only**, `resync = true` additionally cleans up any stale unsubscribed track (`!desired && !!publication.track` — recovering from a `setSubscribed(false)` silently dropped during the ~250ms WebSocket-close window before `SignalReconnecting`) and retries a missing desired track (`desired && !publication.track` — recovering once from a prior `TrackSubscriptionFailed` without looping).
- **Why subscriber-side `autoSubscribe: false` instead of publisher-side `setTrackSubscriptionPermissions`:** disabling `allParticipantsAllowed` on a publisher blocks `Microphone` for every omitted identity, forcing every camera-on member to resend an O(N) identity allowlist on every join/leave just to keep audio audible. Subscriber-side `autoSubscribe: false` + `setSubscribed` governs `Camera`, `Microphone`, and `ScreenShare` independently in one reconciler with zero backend or token changes.

#### 5.8.3 Operational bandwidth & quota sizing

Estimated 1-hour downstream (egress) comparison grounded in `livekit-client@2.21.0` presets (prior defaults: `h720` ~1.2 Mbps realistic avg / 1.7 Mbps cap, `adaptiveStream: false`, `autoSubscribe: true`; shipped profile: `h540` 800 kbps cap, `h180` 160 kbps low simulcast layer for grid tiles, `AudioPresets.speech` 24 kbps + selective camera visibility):

| 1-hour meeting scenario | Prior defaults | Shipped profile | Downstream reduction |
|---|---|---|---|
| **40 participants**, 10 member cams + Chair (1 floor) | 429 video streams (~232 GB/hr) | 87 video streams (~12–14 GB/hr; +9 small tiles if a delegated manager is active) | **~94%** |
| **40 participants**, all 40 cams on (1 floor) | 1,560 video streams (~842 GB/hr) | 116 video streams max (~15 GB/hr max; lower as manager off-screen tiles pause) | **~98%** |
| **8 participants**, all 8 cams on (1 floor) | 56 video streams (~30 GB/hr) | 20 video streams (~2.6 GB/hr) | **~91%** |

**Quota note (LiveKit Cloud Free Build tier):** participant connection minutes (`5,000 min/month = connected participants × minutes`) are unchanged by camera visibility; only downstream egress (`50 GB/month`) and browser decode load are reduced. Because the free-tier egress-to-minute ratio is `50 GB / 5,000 min = 10 MB/min ≈ 1.33 Mbps` average downstream per participant, keeping non-manager viewers at ~0.5–0.7 Mbps total (Chair featured + active floor small tile + speech audio) ensures egress no longer exhausts ahead of participant minutes.

## 6) Stage component — `MeetingLiveBroadcast`

### 6.1 Composition

| Piece | Role |
|---|---|
| `BroadcastVideoAttach` | Attaches one video `Track` to an absolutely positioned `<video autoPlay playsInline muted>` (`position: "absolute", inset: 0`) filling its tile (`objectFit: fit`, `"cover"` for cameras and `"contain"` for screen share); `useEffect` depends on `[track]` only (W60). All positioned tile overlays (`hasFloor` accent rail, top-end row, bottom-start chip/badge) MUST render **after** it in DOM order so `<video>` never paints over them |
| `BroadcastMicAttach` | Attaches one remote audio `Track` to a bare `<audio>`; applies local mute imperatively |
| `BroadcastTileAvatar` | Round avatar (org `primaryActionBackground`) with image or `FiUser` on `actionIconOnFill`; `aria-hidden` |
| `BroadcastLocalScreenPlaceholder` | Clean centered card shown to the chair inside the featured tile while sharing (`FiMonitor` well, `screenShareSelfTitle`, primary Stop button) to avoid infinite mirroring |
| `BroadcastVideoTile` | `16 / 9` tile (`asp`, dropped while expanded to fill stage height with `minH={12}`), org `inputBackground` + `inputBorder` + card radius, placeholder **or** video **or** avatar, top-end badge/expand `Row`, opaque screen-share badge or name chip pinned bottom-start |
| `BroadcastStatusSwitch` | Camera / mic / sound / screen-share button: state-derived label + icon (`IconType`), `aria-pressed`, fixed accessible name, optional disabled state (`opc={0.55}`, `disabled`, `title`/`aria-label`/`aria-disabled`) |
| `BroadcastChairButton` | Mute-all button (no pressed state) |
| `BroadcastHandButton` | Non-chair raise / lower hand toggle (`aria-pressed`); accessible name equals the visible label |

Constants: `TILE_ASP = 16 / 9`, `FEATURED_AVATAR = 3.6`, `GRID_AVATAR = 2.6`.

**Tile talk-queue chrome.** `BroadcastVideoTile` takes `queued`, `hasFloor`, `queuedAria`, `floorAria`. It is the only talk-queue signal on the stage — the featured slot **stays the chair** and is never swapped for the floor holder.

| State | Chrome |
|---|---|
| `hasFloor` | Border switches to `accentActionBackground`, a `3px` accent rail is pinned `insetInlineStart: 0` (inset `0.7rem` top/bottom, `aria-hidden`), and the name chip text becomes `textAccent`. Corner disc: `accentActionBackground` + `FiMic` in `actionIconOnFill`, `role="img"` + `floorAria` |
| `queued` and not `hasFloor` | Corner disc: `sectionAccentBackground` + `HiOutlineHandRaised` in `textAccent`, `role="img"` + `queuedAria` |

The two discs share one corner slot and are mutually exclusive (`showQueueBadge = queued && !hasFloor`), so a member who is granted the floor loses the hand badge in the same render. Both discs are `role="img"` with a label rather than `aria-hidden`, because they carry state a sighted user reads from the tile.

### 6.2 Media element ownership (non-negotiable)

`BroadcastMicAttach` splits its effects on purpose:

| Effect | Dependencies | Why |
|---|---|---|
| `track.attach(el)` / `track.detach(el)` | `track` only | `attach` owns `srcObject` **and** starts playback. Re-running it when mute flips would `detach` first — which pauses the element and clears `srcObject` — cancelling the playback `startAudio()` just authorized |
| `el.muted = soundMuted` | `track`, `soundMuted` | Imperative on purpose: a React-controlled `muted` attribute fights `attach()` for the same element |

The `<audio>` element carries **no** `autoPlay` / `playsInline`: playback is owned by `attach()` plus the explicit `room.startAudio()` gesture. Video is the mirror-image case — `<video>` stays `muted` so it can autoplay frames without touching audio, and audio is never sourced from a video element.

Both attach components render `null` when `track` is `null`, so no orphan element lingers.

### 6.3 Stage layout and exclusive states

The stage is one `relative` column carrying `aria-busy` (and a `connecting` accessible label) while loading, with exactly one visual state mounted at a time:

| Condition | Rendered |
|---|---|
| `status === "connected"` | Media stack: featured tile (active screen share or chair) + remote grid |
| `connecting` or `idle` | Centered project `Loadable` (`3rem`) — `idle` covers the token round-trip |
| `status === "error"` | `LaneFailed` (`connectionError` + `connectionErrorHint`) filling the stage |

`LaneFailed` and `Loadable` replace the media stack; they are not overlays on live tiles.

**Scroll owner.** When `connected`, the media stack sits in one `Col` (`flx_1`, `minH={0}`, `overflowY: auto` + `customScroll` on org `iconSecondary`). That column is the **only** stage scroll owner — the page / shell must not grow with roster size.

Media stack geometry (inside the scroll owner): a `Flex` that is a column by default and a row from `lg`, with `direction: "ltr"` on the default breakpoint so tile order stays visual, not logical. Bottom pad on the `Flex` (`pb={5}` for viewers without share/moderation controls or expanded view, `pb={8}` when `can.shareScreen || can.muteAllMedia`) clears the floating action bar so the last grid row is reachable. The featured column is full width under `lg` and `50%` (`flex: 0 0 50%`) from `lg` (`alignItems: flex-start` on the row so the featured tile does not stretch to grid height). The remote grid is `Grid cols { default: 3, max_md: 2, max_sm: 1 }`.

**Screen share in the featured slot & viewer expand mode.** One active `screenShareTrack` occupies the featured slot at a time (deterministic priority: chairperson → delegated manager → `screenShareMemberId` → peer id). When a non-chair participant shares their screen, the chairperson's camera tile relocates temporarily to rank `-1` in `gridPeers` (first grid slot) while the presenting participant is excluded from `gridPeers`, and returns to the featured slot once sharing stops:

- The active sharer sees `BroadcastLocalScreenPlaceholder` instead of mirrored screen video, with an opaque screen-share bottom-start badge (`cardBackground` + `inputBorder` + `FiMonitor`) and no expand button.
- Remote viewers (including the chairperson viewing a member's screen) see the screen share with `objectFit: "contain"`, the opaque screen-share badge, and an opaque top-end Expand / Minimize button (`cardBackground` + `inputBorder`, `FiMaximize2` / `FiMinimize2`, icon-only under `SW.max_sm`). Do not set `dir="auto"` on tile overlays inside `<Flex>`: `stylis-plugin-rtl` flips CSS `direction: "ltr"` to `"rtl"` in Arabic automatically, whereas `dir="auto"` flips English LTR badges to RTL when a participant has an Arabic name.
- Eligible remote tiles (and a non-manager presenting in the featured slot) expose a compact top-end `screenShareAction` toggle button for chair/delegated manager (`can.manageScreenShare && !remoteChairSharing`).
- Chair screen-share supremacy: while the chairperson is sharing (`remoteChairSharing`), non-chair share switches disable with `screenShareChairActive` and active delegate shares stop automatically; a remote delegate grant never preempts an active chair share (`isLocalScreenShareGrant`).
- Non-manager grants are one-shot: stopping an active share (`enabled -> muted`) calls `actions.releaseScreenShare()`, while cancelling the OS picker preserves the grant.
- Expanding keeps Featured `<Col>` at child index `0` inside `<Flex>` (so `BroadcastVideoAttach` never unmounts/remounts, W60), switches `<Flex>` to `flx="1 0 auto"`, `minH="100%"`, column direction, hides the remote grid `<Col>` (remote `BroadcastMicAttach` elements stay mounted outside `<Flex>`), and lets the featured tile fill the stage height above the floating bar. `expanded` is derived (`canExpandScreen && screenExpanded`) and reset in `useEffect` when sharing stops.

**Featured tile scrolls with the roster.** The featured tile is a sibling of the grid **inside** the same scroll owner — not a sticky / flex-shrink-0 strip outside it. Scrolling the stage moves featured and remotes together.

Featured tile defaults to the chairperson (`chairId` from session roster `participants` where `type === "CHAIRPERSON"`), or switches to `activeScreenPeer` while a screen share is active. Name and avatar prefer roster values and fall back to the LiveKit peer name — LiveKit is a media plane, not an identity source. Grid peers = `local` and remotes excluding `featuredId`.

**Grid order (`gridPeers`).** Peers are sorted by a `[bucket, tiebreak]` rank so the queue and relocated chairperson stay legible:

| Bucket | Rows | Tiebreak |
|---|---|---|
| `-1` | relocated chairperson (only while a non-chair screen share occupies the featured slot) | — |
| `0` | the floor holder (`meeting.currentTalkMemberId`) | — |
| `1` | the local viewer | — |
| `2` | queued members | `talkTurn` ascending (same order managers see) |
| `3` | everyone else | earliest `attendedAt ?? onlineAt` (`Date.parse`; missing / unparseable → `+Infinity`, i.e. last) |

Equal ranks fall back to `participantId.localeCompare`, so the order is stable and identical on every client. Roster identity for each tile is re-read from `participants[peer.participantId]` (name / avatar / `talkTurn`), with the LiveKit peer name only as a fallback.

One `BroadcastMicAttach` is rendered per remote peer. Local audio is never played back (no self-echo).

### 6.4 Controls

Controls are **not** an in-flow sibling that reserves stage height. They float over the stage:

| Piece | Role |
|---|---|
| Outer `Absolute` | `b={0.75}`, full width, `z={2}`; `pointerEvents: "none"` so clicks pass through to tiles around the bar |
| Inner `Row` | Compact centered cluster: `cardBackground`, `card.radius`, `shd={3}`, **no** border; `pointerEvents: "auto"` restores hits on the buttons |

`MeetingPageOverlay` mounts at `z={3}` (sibling under `MeetingContent`) so exclusive floating pages cover the bar. Do not lower the overlay below the bar without isolating the broadcast stacking context.

Inside the cluster: three `BroadcastStatusSwitch` buttons — camera, mic, sound — plus a fourth permissioned screen-share switch (`can.shareScreen`, `LuScreenShare` / `LuScreenShareOff`), each with:

- label from state (`videoOn` / `videoOff`, `micOn` / `micOff`, `soundOn` / `soundOff`, `screenShareOn` / `screenShareOff` / `screenShareUnsupported`) so an active control never reads as its own inverse action,
- a fixed accessible name naming the control (`videoAria` / `micAria` / `soundAria` / `screenShareAria`; replaced by `screenShareUnsupportedHint` when unsupported or `screenShareChairActive` when disabled by an active chairperson share) because `aria-pressed` already carries the state,
- label hidden at `SW.max_sm` (icon-only on phones; the accessible name still applies),
- enabled chrome = org `primaryActionBackground` + `primaryActionText`; otherwise `inputBackground` + `textPrimary`; unsupported or chair-blocked screen-share renders disabled (`opc={0.55}`, `disabled`, `title`/`aria-label`/`aria-disabled`).

The manager mute-all pair sits in its own grouped well (`sectionAccentBackground` + `subtleDivider`) so it reads as moderation, not as a personal control, and renders only when `can.muteAllMedia` (chair or active delegated manager, §7).

**Raise-hand control (`BroadcastHandButton`).** Sits after the sound switch in the same floating cluster and renders only when `can.raiseHand || can.lowerHand` — i.e. never for the chair, who administers the queue on the `talkQueue` page instead (`organization-host-routing.md` §5.5). `raised` is `can.lowerHand`, so the button state is derived from the live map, not from local state.

| Trait | Shipped behavior |
|---|---|
| Click | `raised` → `actions.lowerHand`, otherwise `actions.raiseHand`. The action itself re-checks `can.*`, so a stale render cannot write |
| Label | `handRaised` (`Cancel request (:turn)`) when raised, `handLowered` (`Request the floor`) otherwise — the raised label states the **action** because pressing it cancels; that is the one deliberate exception to the state-label rule below |
| Icon | `MeetingHandRaisedOffIcon` (hand + slash) when raised, `HiOutlineHandRaised` otherwise — the slash mirrors `FiMicOff` so the cancel meaning survives when the label is hidden |
| Accessible name | Equals the visible label (no separate `…Aria` key), because the label already names the action; `aria-pressed` carries the raised state |
| Chrome | Raised → `primaryActionBackground` + `primaryActionText`; otherwise `inputBackground` + `textPrimary`; `inputBorder` in both |
| Phone (`SW.max_sm`) | Label hidden (`hideAt`); when raised, a bold tabular-nums count is shown instead (`showAt`), so the icon-only control still says how many are ahead |

`:turn` and the phone count are both `talkQueueAhead` — **people ahead of me**, not my raw `talkTurn`: every participant with a lower non-null `talkTurn`, plus `1` when someone else holds the floor. It reads `0` the moment the member is next and nobody is speaking. There is no pulse or badge on this button; the ambient queue signal belongs to the chair's drawer tile (`organization-host-routing.md` §5.4).

## 7) Session capability

`MeetingLiveCapability` includes `muteAllMedia` (`isManager && status === "STARTED"`), `shareScreen` (`status === "STARTED" && (isManager || (enterLive && screenShareMemberId === meId))`), `manageScreenShare` (`isManager && meetingLive`), and `releaseScreenShare` (`meetingLive && screenShareMemberId === meId`), all `false` whenever linking is not READY (via `canNone()`).

`muteAllMedia` and `shareScreen` remain **UI gates only** (no matching `actions` write for media transport); `manageScreenShare` backs `actions.setScreenShareMember(memberId | null)` and `releaseScreenShare` backs `actions.releaseScreenShare()`. Reading them from the component keeps role and delegation logic in the session contract instead of local `me?.type` checks. Governance: `.cursor/rules/website-meeting-live-session.mdc`.

## 8) Shared failure chrome

`LaneFailed` (`website/src/app/ui/components/Wrong.tsx`) now accepts optional `title` / `description`, each falling back to `ui.components.wrong.laneFailed` when blank — the same override shape `Empty` already had. Consumers in this change set:

| Consumer | Copy |
|---|---|
| `MeetingLiveBroadcast` | `broadcast.connectionError` + `broadcast.connectionErrorHint` |
| `MeetingLinkingScreen` (FAILED) | `linking.failedMessage` + `linking.failedHint` |

`MeetingLinkingScreen` returns early on `linking === "FAILED"` and renders `LaneFailed` inside a `relative` full-height wrapper on the org `pageBackground` (the component is an absolute fill, so it needs a positioned parent). Consequence: the FAILED screen shows the shared error card, not the org logo block — the PENDING path (logo / name / `Loadable` / `pendingStatus`) is unchanged. No retry button is passed anywhere: neither surface has a retry entry point today.

## 9) i18n

`ui.layouts.meetingLayout.broadcast` (identical key sets in `ar.ts` and `en.ts`):

| Key | en | ar |
|---|---|---|
| `connecting` | Connecting to broadcast… | جاري الاتصال بالبث… |
| `connectionError` | Could not connect to the broadcast | تعذر الاتصال بالبث |
| `connectionErrorHint` | Live video and sound are unavailable right now. Check your connection, then reload the page. | لا يمكن عرض الفيديو ولا سماع الصوت الآن. تحقق من اتصالك بالإنترنت ثم أعد تحميل الصفحة. |
| `videoOn` / `videoOff` | Camera is on / Camera is off | الكاميرا تعمل / الكاميرا متوقفة |
| `videoAria` | Camera | الكاميرا |
| `micOn` / `micOff` | Mic is on / Mic is muted | الميكروفون يعمل / الميكروفون مكتوم |
| `micAria` | Mic | الميكروفون |
| `soundOn` / `soundOff` | Sound is on / Sound is muted | الصوت يعمل / الصوت مكتوم |
| `soundAria` | Sound | الصوت |
| `muteAllVideos` (+ `…Aria`) | Turn off all cameras (+ everyone else's) | إيقاف كاميرات الجميع (+ ما عدا كاميرتي) |
| `muteAllMics` (+ `…Aria`) | Mute all microphones (+ everyone else's) | كتم ميكروفونات الجميع (+ ما عدا ميكروفوني) |
| `handLowered` | Request the floor | طلب مداخلة |
| `handRaised` | Cancel request (`:turn`) | إلغاء الطلب (`:turn`) |
| `tileQueuedAria` | Requested the floor | في قائمة طلبات المداخلة |
| `tileFloorAria` | Has the floor | معه الكلمة |
| `screenShareOn` / `screenShareOff` | Screen share is on / Screen share is off | مشاركة الشاشة تعمل / مشاركة الشاشة متوقفة |
| `screenShareUnsupported` | Screen share unsupported | مشاركة الشاشة غير مدعومة |
| `screenShareUnsupportedHint` | This browser does not support screen sharing | هذا المتصفح لا يدعم مشاركة الشاشة |
| `screenShareAria` | Screen share | مشاركة الشاشة |
| `screenShareBadge` | `:name`'s screen | شاشة `:name` |
| `screenShareSelfTitle` | You are sharing your screen | أنت تشارك شاشتك الآن |
| `screenShareStop` | Stop sharing | إيقاف المشاركة |
| `screenShareExpand` / `screenShareCollapse` | Expand screen / Minimize screen | تكبير الشاشة / تصغير الشاشة |
| `grantScreenShareAria` / `revokeScreenShareAria` | Allow screen share / Revoke screen share | السماح بمشاركة الشاشة / سحب إذن مشاركة الشاشة |
| `screenShareChairActive` | The chairperson is currently sharing their screen | رئيس الاجتماع يشارك شاشته حالياً |

Copy rules observed here: a toggle label states the **current state** (never the inverse action), the accessible name is a **noun** for the control, and the mute-all accessible name says "everyone else" because LiveKit excludes the sender. The hand control is the deliberate exception — `handRaised` names the cancel action, so it ships **without** a separate aria key and reuses the visible label as its accessible name (§6.4). Do not reintroduce a `handAria` / `handQueueAria` key; a fixed noun there would contradict the label the user reads.

`meetingLayout.linking` adds `failedHint`; `failedMessage` lost its trailing period because it is now a card **title**.

`meetingLayout.live.broadcastPlaceholder` was **deleted** from both locales: it belonged to the probe UI this change set replaced, and an unread key is drift. `meetingLayout.live` now holds `statusWaitingToStart`, `waitingLead`, `startMeeting`, `startMeetingAria` only.

## 10) Known ceilings (intentional, shipped state)

1. **Mute-all has no authority.** The receiving hook applies any well-formed command from any peer; the only gate is that the button is hidden for non-managers (`can.muteAllMedia`). A participant who can reach the room token can publish the same payload from a console. Product decision on record: UI gating is considered sufficient for now. Real enforcement would need `roomAdmin` + `mutePublishedTrack` on the backend, or a signed command.
2. **Mute-all is one-shot and cooperative.** A muted peer can immediately re-enable their camera/mic; there is no locked state, no "muted by chair" indicator, and no re-apply for someone who joins after the command.
3. **`error` is terminal for the mounted stage.** `Disconnected` or a failed `connect` sets `error` and the UI offers copy only ("reload the page"). The token hook retries **network** failures while `STARTED`, but a rejected token (`error`) does not retry, and a disconnected room is not re-created without a new token identity.
4. **`unauthorized` is sticky until the next attempt.** A denied camera/mic permission shows the off state; there is no browser-permission recovery guidance, and the status only changes when the user presses the control again.
5. **Sound starts enabled when a `Room` starts connecting, subject to browser autoplay policy.** Normal entry flows carry a prior user gesture (check-in / drawer / start meeting) so remote audio plays automatically; on a direct reload with no prior click, the browser blocks autoplay and `AudioPlaybackStatusChanged(false)` immediately downgrades the switch to muted until the user clicks Sound (`startAudio()`) or publishes a mic. If the browser still refuses `startAudio()`, the switch reverts to muted and re-mutes attached remote audio elements with no explanatory copy.
6. **A source-muted microphone is indistinguishable in the UI.** If the OS or headset mutes the device, the publication still exists and stays attached, so remote peers see "mic on" and hear silence. Nothing in the app can detect or fix that — it is an operator-side check during incident triage.
7. **The grid is unbounded, and selective camera visibility is client-side only.** Every remote peer still gets a tile (3 / 2 / 1 columns; no pagination or virtualization), while remote **camera** subscriptions are selectively gated (`autoSubscribe: false` + `setSubscribed` via `can.manageMeeting || chairId || currentTalkMemberId`) and down-scaled by `adaptiveStream` (`pixelDensity: 1`, `pauseVideoInBackground: false`) + `VideoPresets.h540` / `AudioPresets.speech`. Two explicit ceilings apply: (a) **no server-side privacy/subscription enforcement** — LiveKit JWTs still carry default `canSubscribe: true`, so a modified client could subscribe to any published camera (real enforcement would require server-side LiveKit track permissions or `updateSubscriptions`); (b) **`dynacast: false` uplink tradeoff** — because `dynacast` is intentionally left off alongside default `simulcast: true`, an enabled camera continues encoding and uploading its simulcast layers to the SFU even when zero remote viewers are subscribed to it (LiveKit Cloud meters downstream egress, not upstream).
8. **Every roster member gets LiveKit's default grant** (publish + subscribe). `MeetingParticipant.type` is not mapped to publish permissions, so a `VIEWER` can publish media as far as LiveKit is concerned.
9. **Media join is not attendance.** Connecting to the room does not write `attended_at` / `left_at`; attendance stays on the session/socket path.
10. **In-process `STARTED` peek** ceiling is inherited from the backend controller: a Node process without the live registry entry answers `MEETING_NOT_LIVE`, which the hook surfaces as broadcast `error` (`../backend/contracts/livekit-media-plane.md` §6.4).
11. **Talk-queue chrome is live-map only, and the floor grants no publish/mute control.** The hand badge, floor rail, and grid ordering are driven by `talkTurn` / `currentTalkMemberId`; holding the floor grants no publish permission, unmutes nothing, and never swaps the featured tile. Active `currentTalkMemberId` (floor holder only, never queued `talkTurn`) now enables client-side remote camera subscription for non-manager viewers (§5.8). A chair who wants only the floor holder heard still uses cooperative mute-all (ceilings 1–2). Queue ordering ceilings (client-allocated `talkTurn`, no durable trace): `organization-host-routing.md` §8 limits 14–15.
12. **Screen share is permissioned via UI/CRDT gate only, video-only, and single-active.** `can.shareScreen` opens the switch for chair, active delegated manager, or the single present non-manager matching `meeting.screenShareMemberId` (one-shot auto-release on stop), and the stage renders one `activeScreenPeer` in the featured slot (priority: chair → delegate → `screenShareMemberId` → peer id; relocating chair camera to grid rank `-1` while a non-chair presents; chair share cannot be preempted by a remote delegate grant), but LiveKit JWT grants do not restrict `canPublishSources` by `MeetingParticipant.type` (ceiling 8). Capture always passes `{ audio: false }` (no tab/system audio). On unsupported browsers (`!screenShareSupported`, e.g. most mobile browsers) or while `remoteChairSharing` is true for non-chairs, the switch renders disabled via `Utils` `disabled` + `opc={0.55}` + `aria-disabled="true"` + `title` / `aria-label` (`screenShareUnsupportedHint` or `screenShareChairActive`).

## 11) Failure modes

| Scenario | Behavior |
|---|---|
| Session not `STARTED` / missing route ids | Token `idle` → broadcast `idle` → `Loadable` (component is only mounted while `STARTED`, so this is a transient frame) |
| Token network failure | Token stays `pending`, quiet 3s retry (no toast) → stage keeps loading |
| Token rejected (`NOT_VALID_CREDENTIAL`, `MEETING_NOT_LIVE`) | Token `error` → broadcast `error` → `LaneFailed` |
| Response missing `url` | Union keeps `pending`; `Room.connect` is never called with a partial payload |
| `Room.connect` rejects (bad/expired JWT, unreachable host) | `disconnectRoom("error")` → `LaneFailed` |
| Server or network drops the room | `ConnectionState.Disconnected` → `error` (LiveKit's own reconnect attempts surface as `connecting` first) |
| Camera / mic permission denied | That control's status → `unauthorized`; the other controls keep working |
| Screen share picker cancelled or denied | `screenShareStatus` → `unauthorized` (retryable on next click); sharer's active camera stays untouched and a non-manager's one-shot permission is preserved |
| Active presenter clicks browser native "Stop sharing" bar | LiveKit fires `LocalTrackUnpublished` → `syncPeers` resets `screenShareStatus` to `muted` and clears `BroadcastLocalScreenPlaceholder`; non-manager calls `actions.releaseScreenShare()` (one-shot auto-expire); viewers auto-exit expanded mode and relocated chairperson camera returns to featured slot |
| Unsupported browser (no `getDisplayMedia`) | Permitted sharer's screen-share switch renders disabled with `screenShareUnsupportedHint`; viewers still watch and expand an active screen share normally |
| Chairperson starts sharing while delegated manager or granted member shares | `remoteChairSharing` disables non-chair switches (`screenShareChairActive`) and stops non-chair screen share; remote delegate grants never preempt an active chair share (`isLocalScreenShareGrant`) |
| Browser blocks audio playback | `AudioPlaybackStatusChanged(false)` (or a rejected `startAudio()`) reverts `soundStatus` to `muted` and imperatively calls `muteAttachedRemoteAudio(room)`; any muted state (manual or autoplay-downgraded) stays muted across `AudioStreamAcquired` and iOS `visibilitychange` until the user clicks Sound or completes a verified mic publish while not manually muted |
| Mid-publish network drop (`Reconnecting` / `SignalReconnecting`) | `setPublishEnabled` `.catch()` clears `pendingEnableRef` while skipping `"unauthorized"` (`room.state !== ConnectionState.Connected`) |
| Chairperson first enters live broadcast (`Connected && page === "live"`) | One-shot `tryAutoEnableChairMic` enables the Chairperson's mic automatically; denied permission sets `micStatus` to `unauthorized` without retrying, and subsequent reconnects preserve the Chairperson's latest mic state (`republishAllTracks`) |
| Peer mutes camera | Publication `isMuted` → `videoTrack: null` → avatar tile (no black or white frame) |
| Non-manager views non-chair / non-floor peer with camera on | Camera publication stays unsubscribed (`autoSubscribe: false` / `!isSubscribed`) → `videoTrack: null` → avatar tile (zero extra badges or blank frames); local preview stays visible to the publisher |
| Signal resume / reconnect after WS drop | `ConnectionState.Connected` runs `reconcileRoomSubscriptions(..., true)` (`resync = true`) so any dropped unsubscribe (`!desired && !!track`) is re-sent and any failed subscribe (`desired && !track`) is retried once |
| Peer mutes mic | Track stays attached; audio goes silent without tearing down playback |
| Chair not connected to the room | Featured tile renders the roster avatar and name |
| Meeting leaves `STARTED` / component unmounts | Effect cleanup removes listeners, disconnects the room, and resets publish + sound states to `muted` (`resetMedia("muted")`) |

## 12) Traceability map (this change set)

### `backend/`

| Path | State | Where described |
|---|---|---|
| `src/app/http/controllers/website/custom/MeetingLiveKitTokenController.ts` | modified — `Result` adds `url`; step 7 returns `LiveKitHelper.clientUrl()` | §4; `../backend/contracts/livekit-media-plane.md` §6.2–§6.3 |
| `src/app/helpers/LiveKitHelper.ts` | unchanged — `clientUrl()` already existed and is now consumed | `../backend/contracts/livekit-media-plane.md` §5.3 |
| `lib/**`, `.types/**`, `.exporters/**`, `.webpack_root.ts` | generated build / autoload output present in the working tree; not behavioral, not narrated | — |

### `website/`

| Path | State | Where described |
|---|---|---|
| `package.json` | modified — `livekit-client@2.21.0` exact pin | §3 |
| `yarn.lock` | modified — client + transitive entries | §3 |
| `src/app/ui/components/meeting/hooks/useMeetingLiveKitRoom.ts` | **added** — central room hook (status, peers, publish, sound, mute-all, lifecycle) | §5 |
| `src/app/ui/components/meeting/MeetingLiveBroadcast.tsx` | modified — probe UI replaced by the real stage, attach components, controls, chair group | §6 |
| `src/app/ui/components/meeting/hooks/useMeetingLiveKitToken.ts` | join fetch — idle unless `can.enterLive && STARTED` + route ids; union `{ status, token, url }` | §4 |
| `src/app/ui/components/meeting/hooks/useMeetingLiveSession.tsx` | modified — `muteAllMedia` capability (type, `canNone`, `resolveCan`) | §7 |
| `src/app/ui/components/meeting/MeetingLinkingScreen.tsx` | modified — FAILED early return renders `LaneFailed`; PENDING path unchanged | §8 |
| `src/app/ui/components/Wrong.tsx` | modified — `LaneFailed` optional `title` / `description` | §8 |
| `src/resources/translations/ar.ts` | modified — `broadcast.*` added, `linking.failedHint` added, `failedMessage` punctuation, `live.broadcastPlaceholder` removed | §9 |
| `src/resources/translations/en.ts` | modified — same key set | §9 |
| `src/app/ui/pages/Meeting.tsx` | unchanged — already the `STARTED` mount owner | §2 |
| `lib/tsconfig.tsbuildinfo` | generated by `yarn type-check`; not narrated | — |

### Workspace root (`docs/` / `.cursor/`)

| Path | State | Where described |
|---|---|---|
| `docs/platforms/website/flow-meeting-broadcast.md` | **added** — this page | — |
| `docs/platforms/backend/contracts/livekit-media-plane.md` | modified — `{ token, url }`, hook union, probe removal, client consumer | backend contract |
| `docs/platforms/backend/contracts/client-portal-http-website.md` | modified — response shape + hook line | HTTP index |
| `docs/platforms/backend/modules/runtime-integrations.md` | modified — §7b website client row | integration index |
| `docs/platforms/backend/README.md` | modified — LiveKit contract row mentions the client | backend index |
| `docs/platforms/website/organization-host-routing.md` | modified — §5.3 FAILED chrome + capability row, §5.5 broadcast body, §8 limits, §10 / §10m, §11 | shell contract |
| `docs/platforms/website/README.md` | modified — flow index + change-set pointer | website index |
| `docs/platforms/website/component-structure.md` | modified — meeting shell component list | component index |
| `docs/platforms/website/shared-ui-and-shell.md` | modified — `LaneFailed` override props | shared UI |
| `docs/invariants/website.md` | modified — W60 media element ownership | invariants |
| `docs/README.md` | modified — website doc index row | root index |
| `.cursor/rules/website-meeting-livekit-broadcast.mdc` | **added** — durable broadcast invariants | governance |
| `.cursor/rules/livekit-media-plane.mdc` | modified — response + hook API, probe removed | governance |
| `.cursor/rules/website-meeting-live-session.mdc` | modified — FAILED chrome + `muteAllMedia` gate-only | governance |
| `.cursor/rules/website-meeting-shell.mdc` | modified — pointer: broadcast internals live in the new rule | governance |
| `.cursor/skills/website-meeting-broadcast/SKILL.md` | **added** — broadcast extension workflow | governance |
| `.cursor/skills/meeting-livekit-token/SKILL.md` | modified — `{ token, url }`, probe removed, hand-off to broadcast skill | governance |
| `backend` / `website` gitlinks | modified pointers only — no root behavior | — |

### Talk-queue follow-up (later change set)

| Path | State | Where described |
|---|---|---|
| `src/app/ui/components/meeting/MeetingLiveBroadcast.tsx` | modified — `BroadcastHandButton`, tile `queued` / `hasFloor` chrome, `talkQueueAhead`, ranked `gridPeers` | §6.1, §6.3, §6.4 |
| `src/app/ui/components/meeting/MeetingHandRaisedOffIcon.tsx` | **added** — hand-with-slash `IconType` for the pressed state | §6.4 |
| `src/resources/translations/ar.ts`, `src/resources/translations/en.ts` | modified — `broadcast.handRaised` / `handLowered` / `tileQueuedAria` / `tileFloorAria` | §9 |

Full inventory for that change set (session actions, chair page, drawer pulse, header cleanup): `organization-host-routing.md` §10o.

### Screen-share follow-up (later change set)

| Path | State | Where described |
|---|---|---|
| `src/app/ui/components/meeting/hooks/useMeetingLiveSession.tsx` | modified — `can.shareScreen` UI gate (chair + `STARTED`) | §7 |
| `src/app/ui/components/meeting/hooks/useMeetingLiveKitRoom.ts` | modified — `screenShareTrack`, `screenShareStatus`, `screenShareSupported`, `changeScreenShareStatus`, `TrackUnpublished` + `LocalTrackUnpublished` sync, `screenSharePendingRef`, stale-room cleanup, camera ↔ screen share mutual exclusion (`audio: false`) | §5.1, §5.3, §5.4 |
| `src/app/ui/components/meeting/MeetingLiveBroadcast.tsx` | modified — `BroadcastVideoAttach` `fit` + absolute fill, `BroadcastLocalScreenPlaceholder`, featured screen share + opaque badge + viewer in-stage expand/collapse (single tree), `BroadcastStatusSwitch` disabled unsupported state, chair switch | §6.1, §6.2, §6.3, §6.4 |
| `src/resources/translations/ar.ts`, `src/resources/translations/en.ts` | modified — 10 mirrored `broadcast.screenShare*` keys | §9 |

Full inventory (incl. governance mirrors): `organization-host-routing.md` §10v.

### Delegated manager + permissioned screen-share follow-up (later change set)

| Path | State | Where described |
|---|---|---|
| `src/app/ui/components/meeting/hooks/useMeetingLiveSession.tsx` | modified — `can.manageMeeting`, `can.manageMeetingDelegate`, `can.manageScreenShare`, `can.releaseScreenShare`, expanded `can.shareScreen` / `can.muteAllMedia`, `actions.setMeetingManager` / `setScreenShareMember` / `releaseScreenShare`, `isLocalScreenShareGrant` | §7; `organization-host-routing.md` §5.3 |
| `src/app/ui/components/meeting/MeetingLiveBroadcast.tsx` | modified — single-active `activeScreenPeer` priority, chair camera relocation to grid rank `-1`, quick top-end tile `screenShareAction` toggle, one-shot non-manager `releaseScreenShare`, chair supremacy (`remoteChairSharing` + `isLocalScreenShareGrant`), chair viewer expand/collapse | §6.1, §6.3, §6.4, §10.12 |
| `src/resources/translations/ar.ts`, `src/resources/translations/en.ts` | modified — `broadcast.grantScreenShareAria`, `revokeScreenShareAria`, `screenShareChairActive` | §9 |

Full cross-repo inventory (backend live map & socket controllers + website shell/attendance/talk/decisions/broadcast): `organization-host-routing.md` §10w.

### Selective camera visibility & room quality tuning follow-up (later change set)

| Path | State | Where described |
|---|---|---|
| `src/app/ui/components/meeting/hooks/useMeetingLiveKitRoom.ts` | modified — `ROOM_OPTIONS` (`adaptiveStream: { pixelDensity: 1, pauseVideoInBackground: false }`, `dynacast: false`, `VideoPresets.h540`, `AudioPresets.speech`), `ROOM_CONNECT_OPTIONS = { autoSubscribe: false }`, `useMeetingLiveSession()` policy read (`can.manageMeeting`, `chairId`, `currentTalkMemberId`), `shouldSubscribePublication` allowlist, `reconcile*` helpers with `Connected` `resync = true`, policy `useEffect` without room reconnect, `ParticipantConnected` / `TrackPublished` listeners, remote-only `!isLocal && !isSubscribed` drop in `readPeer` | §1, §3, §5, §5.3, §5.7, §5.8 (§5.8.1–§5.8.3), §10.7, §10.11, §11 |
| `lib/tsconfig.tsbuildinfo` | generated by `yarn type-check` — incremental TypeScript cache; not behavioral, excluded from narrative | — |

Full cross-repo inventory (website hook + root docs/rules/skills): `organization-host-routing.md` §10x.

### Default speaker, chairperson auto-mic & floor-requests copy alignment follow-up (latest change set)

| Path | State | Where described |
|---|---|---|
| `src/app/ui/components/meeting/hooks/useMeetingLiveKitRoom.ts` | modified — default-enabled `soundStatus` when a `Room` starts connecting (`resetMedia("enabled")`, `"muted"` on `disconnectRoom`), lockstep `soundMutedRef` via `updateSoundStatus` separate from `userMutedSoundRef`, downgrade-only `AudioPlaybackStatusChanged`, `muteAttachedRemoteAudio` on `SignalConnected` (`AudioStreamAcquired`), macrotask `setTimeout(0)` `visibilitychange` (with `roomRef` guard & timer cleanup), `"muted"`, `!canPlayback`, and rejected `startAudio()`, `roomRef.current` + stale-room guard in `changeSoundStatus`, `startAudio()` recovery after live mic publish, `ConnectionState.Connected` guard in `setPublishEnabled` `.catch()`, Chairperson-only one-shot auto-mic on first `Connected && page === "live"` (`useMeetingPage` read-only), per-kind `pendingEnableRef`, `syncPeers` local `micStatus` reconciliation | §1, §3, §5, §5.3–§5.5, §5.7, §10.5, §11 |
| `src/resources/translations/ar.ts`, `src/resources/translations/en.ts` | modified — 9 mirrored `ui.layouts.meetingLayout` keys updated from `"طابور الحديث"` / `"Talk queue"` / `"طلب الحديث"` / `"Request to speak"` to `"طلبات المداخلة"` / `"Floor requests"` / `"طلب مداخلة"` / `"Request the floor"` | §1, §6.4, §9 |
| `lib/tsconfig.tsbuildinfo` | generated by `yarn type-check` — incremental TypeScript cache; not behavioral, excluded from narrative | — |

Full cross-repo inventory (website hook + translations + root docs/invariants/rules/skills): `organization-host-routing.md` §10y.

## 13) Verification

- `yarn type-check` in `website/` and in `backend/` (the only checks that exist for these paths).
- Two browsers on one `STARTED` meeting: each side sees the other's tile; camera off shows the avatar tile, not a blank frame.
- Sound starts enabled on normal entry (after check-in / drawer / start-meeting click) and plays remote audio automatically; on a direct reload without a prior click, a blocked autoplay immediately reverts the switch to muted until one click on Sound (or a verified mic publish while not manually muted) starts audio; any muted state (manual or autoplay-downgraded) stays muted across `AudioStreamAcquired` and iOS `visibilitychange` tab return; a mid-publish network drop clears `pendingEnableRef` without marking camera/mic/screen `"unauthorized"`; `LaneFailed` / idle never show Sound active.
- Chairperson auto-mic: entering `page === "live"` on a `STARTED` meeting automatically enables the Chairperson's mic once (non-chair and Delegated Manager stay muted); reloading onto `MeetingInitPage` keeps the mic off until the Chairperson opens `"live"`; manually muting the mic and experiencing a brief reconnect keeps it muted, while leaving it open preserves it open across reconnect; denying browser permission leaves `micStatus` `unauthorized` without retrying.
- Floor-requests copy: drawer tile, page title/subtitle/empty/aria, broadcast hand button (`طلب مداخلة` / `Request the floor`), and tile queued badge aria all reflect `"طلبات المداخلة"` / `"Floor requests"` in `ar` and `en`.
- Mic on with an OS-muted device: remote shows mic on and hears silence (§10.6) — check the device before the code.
- Manager mute-all cameras / mics: other peers' publications stop; the sender's own media is untouched; the buttons are absent for non-managers (`!can.muteAllMedia`) and disappear when the meeting ends.
- Kill the LiveKit connection: stage shows the failure card, not a spinner. Reject the token (leave `STARTED`): same card.
- Break the socket handshake instead: `MeetingLinkingScreen` FAILED shows the shared error card with the linking copy.
- Hand control (non-chair browser, including delegated manager): absent for the chair; raising flips the label to the cancel copy, shows the hand-with-slash icon, puts a hand badge on that member's tile in every browser, and pulses the managers' `talkQueue` drawer tile. Narrow the window under `SW.max_sm`: the label is replaced by the ahead-count. Granting the floor from the manager `talkQueue` page swaps the badge for the mic disc plus the accent rail and moves the tile first in the grid.
- Screen share (chair, delegated manager, and granted member): switch is visible to chair, active delegated manager, and the single present non-manager granted `screenShareMemberId`; starting screen share turns camera off automatically, shows `BroadcastLocalScreenPlaceholder` to the presenter, relocates the chairperson's camera to grid rank `-1` when a non-chair presents, and renders `objectFit: "contain"` screen video with opaque badge + Expand/Minimize to all remote viewers (including the chairperson viewing a member's screen); cancelling the browser picker leaves camera and one-shot permission untouched; stopping share (in-app or browser native "Stop sharing") resets the switch, auto-releases a non-manager's one-shot grant, exits viewer expanded view, and restores the chairperson to the featured slot; revoking or reassigning stops an active non-manager share immediately; chairperson sharing preempts non-chair shares (`screenShareChairActive`), while a remote delegate grant never preempts an active chairperson share; unsupported browser shows disabled switch with hint while viewers can still watch and expand.
- Selective camera visibility (3+ browsers: Chairperson, Delegated Manager, Regular Member A, Regular Member B):
  - Member A enables camera without floor → Chairperson and Delegated Manager see Member A's video, Member A sees own local preview, Member B sees Member A's avatar (no black frame, no extra badge).
  - Chairperson enables camera → every participant sees Chairperson's video both in the featured slot and when relocated to grid rank `-1` while a non-chair shares screen.
  - Member A raises hand (queued only) → Member B still sees Member A's avatar; once manager grants talk floor (`currentTalkMemberId = A`), Member B immediately sees Member A's video; ending floor or granting floor to Member B immediately drops Member A back to avatar for non-managers without disconnecting the LiveKit room.
  - Delegated Manager enables camera without floor → Chairperson sees video, Delegated Manager sees own local preview, regular members see avatar until Delegated Manager holds the floor; revoking delegation immediately drops non-chair/non-floor cameras back to avatars for the former delegate.
  - Mic audio and active screen share remain audible/visible to everyone across all transitions, and opening internal drawer pages (`MeetingPageOverlay`) or switching browser tabs keeps video flowing (`pauseVideoInBackground: false`).

## 14) Related

- `organization-host-routing.md` §5.3–§5.5, §8, §10m, §10o, §10v–§10y — session, shell, limits, change-set inventories
- `../backend/contracts/livekit-media-plane.md` — helper, join-token HTTP, participant JWT cache
- `../backend/contracts/meeting-participant-domain.md` §3.7 — `livekit_*` columns (never on GQL)
- `../backend/contracts/meeting-realtime-socket.md` — the socket plane the session rides on
- `shared-ui-and-shell.md` — `Empty` / `LaneFailed` chrome
- `docs/invariants/website.md` W59, W60
- `.cursor/rules/website-meeting-livekit-broadcast.mdc`, `.cursor/rules/livekit-media-plane.mdc`, `.cursor/rules/website-meeting-live-session.mdc`
- `.cursor/skills/website-meeting-broadcast/SKILL.md`, `.cursor/skills/meeting-livekit-token/SKILL.md`
