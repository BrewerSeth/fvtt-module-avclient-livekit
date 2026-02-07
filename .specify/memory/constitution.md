<!--
SYNC IMPACT REPORT
==================
Version change: 1.2.0 → 1.3.0 (LiveKit SDK compliance added)
Modified principles: N/A
Added sections:
  - LiveKit SDK Compliance (new section with client SDK requirements)
Removed sections: N/A
Templates requiring updates:
  - .specify/templates/plan-template.md ✅ (compatible - Constitution Check section exists)
  - .specify/templates/spec-template.md ✅ (compatible - no constitution-specific refs)
  - .specify/templates/tasks-template.md ✅ (compatible - no constitution-specific refs)
Follow-up TODOs: None
-->

# LiveKit AVClient Constitution

**References**:

- [FoundryVTT Module Development](https://foundryvtt.com/article/module-development/)
- [FoundryVTT API Documentation](https://foundryvtt.com/api/)
- [LiveKit JavaScript Client SDK](https://docs.livekit.io/client-sdk-js/)

## Core Principles

### I. FoundryVTT Compatibility First

All features MUST maintain compatibility with the latest stable FoundryVTT release and
SHOULD support the previous major version where feasible. Breaking changes to FoundryVTT
integration require explicit justification and migration guidance.

- Module MUST integrate cleanly with FoundryVTT's native A/V settings UI
- Module MUST respect FoundryVTT's permission and role system
- Module MUST NOT interfere with other modules' functionality without explicit user opt-in
- API changes from FoundryVTT or LiveKit SDK MUST be addressed within 30 days of stable release
- Module MUST use the Hooks event framework correctly (`init`, `ready`, and A/V-specific hooks)
- Module MUST declare accurate `compatibility` ranges in module.json (minimum, verified, maximum)
- Module MUST only use FoundryVTT's Public API (`@public`, `@protected` methods)

**Rationale**: Users depend on this module for real-time communication during game sessions.
Compatibility failures directly disrupt gameplay, making this the highest priority.

### II. TypeScript Strictness

All source code MUST be written in TypeScript with strict mode enabled. Type safety
prevents runtime errors that would disrupt active A/V sessions.

- MUST use strict TypeScript configuration (strict: true)
- MUST NOT use `any` type except when interfacing with untyped external APIs (requires comment justification)
- MUST define explicit types for all public APIs and module settings
- SHOULD leverage FoundryVTT type definitions from fvtt-types

**Rationale**: A/V module failures during live sessions are highly disruptive. Static
type checking catches errors before they reach users.

### III. User Privacy and Control

Users MUST have explicit control over their audio/video streams and data. The module
MUST NOT transmit media or metadata without user awareness and consent.

- Audio and video MUST only be transmitted when explicitly enabled by the user
- Connection credentials (API keys, secrets) MUST be handled securely and never logged
- Debug logging MUST be opt-in and MUST NOT include sensitive data by default
- Users MUST be able to individually control their receiving of other users' streams

**Rationale**: Real-time A/V inherently involves sensitive personal data. Users must
trust that their privacy is protected.

### IV. Graceful Degradation

The module MUST handle network issues, server unavailability, and configuration errors
gracefully. Failures in A/V functionality MUST NOT crash FoundryVTT or prevent gameplay.

- Connection failures MUST display user-friendly error messages
- Module MUST implement reconnection logic for transient network issues
- Invalid configuration MUST be caught and reported before attempting connection
- A/V failures MUST be isolated; the game session MUST remain functional

**Rationale**: Network-dependent features will inevitably encounter issues. The module
must fail safely to preserve the core FoundryVTT experience.

## FoundryVTT API Compliance

Per the [FoundryVTT API documentation](https://foundryvtt.com/api/), this module MUST
comply with the following API contracts:

### Public vs Private API

FoundryVTT distinguishes between Public and Private API:

- **`@public`**: Safe to call externally; Foundry provides deprecation periods for changes
- **`@protected`**: May be overridden in subclasses; not for external calls
- **`@private`** / **`@internal`** / **`_underscore`** / **`#private`**: DO NOT USE

This module MUST:

- Only depend on `@public` methods for external calls
- Only override `@protected` methods when subclassing FoundryVTT classes
- NEVER call or override `@private`, `@internal`, `_underscore`, or `#private` methods
- Document any exceptions with justification and version-pinning

**Rationale**: Private API may change without notice even in stable releases. Using only
Public API ensures stability across FoundryVTT updates.

### Audio/Video Client Interface

This module extends `foundry.av.AVClient` to replace the default SimplePeer implementation.
Per the API:

- `foundry.av.AVMaster`: The master A/V controller instance (do not replace)
- `foundry.av.AVClient`: The interface this module implements
- `foundry.av.clients.SimplePeerAVClient`: The default implementation we replace

Required AVClient methods to implement:

- `connect()`: Establish connection to LiveKit server
- `disconnect()`: Cleanly disconnect from LiveKit server
- `getConnectedUsers()`: Return list of connected user IDs
- `getMediaStreamForUser(userId)`: Return MediaStream for a user
- `isVoiceActivated`: Property indicating voice activation mode
- `toggleAudio(enable)`: Enable/disable audio broadcast
- `toggleVideo(enable)`: Enable/disable video broadcast
- `setUserVolume(userId, volume)`: Set playback volume for a user
- `toggleMute(userId, mute)`: Mute/unmute a specific user locally

### Core Dependencies

This module interacts with:

- `foundry.Game`: Access game instance and settings
- `foundry.helpers.Hooks`: Event registration and lifecycle
- `foundry.helpers.ClientSettings`: Module settings registration
- `foundry.helpers.SocketInterface`: Socket communication for breakout rooms
- `foundry.documents.User`: User document for A/V permissions

### Document Access

When accessing FoundryVTT documents:

- Use `game.users` collection for User documents
- Use `game.settings` for module settings
- Respect document permissions via `user.can()` / `user.isGM`

## LiveKit SDK Compliance

Per the [LiveKit JavaScript Client SDK](https://docs.livekit.io/client-sdk-js/), this
module MUST comply with the following SDK contracts:

### Package Dependency

- Dependency: `livekit-client` (npm package)
- Current version: See package.json for pinned version
- MUST track LiveKit SDK updates and test compatibility before upgrading

### Core Classes Used

This module uses the following LiveKit SDK classes:

**Room Management**:

- `Room`: Primary class for managing LiveKit room connections
- `RoomOptions`: Configuration for room behavior (adaptiveStream, dynacast, etc.)
- `RoomEvent`: Event types for room lifecycle (TrackSubscribed, Disconnected, etc.)
- `ConnectionState`: Connection state enumeration

**Participants**:

- `Participant`: Base participant class
- `RemoteParticipant`: Remote user in the room
- `ParticipantEvent`: Participant-specific events

**Tracks**:

- `LocalAudioTrack`, `LocalVideoTrack`, `LocalTrack`: Local media tracks
- `RemoteAudioTrack`, `RemoteVideoTrack`, `RemoteTrack`: Remote media tracks
- `Track`: Track type definitions and sources
- `TrackPublication`, `RemoteTrackPublication`: Track publication metadata

**Track Creation**:

- `createLocalAudioTrack()`: Create local microphone track
- `createLocalVideoTrack()`: Create local camera track
- `createLocalScreenTracks()`: Create screen share tracks

**Configuration**:

- `AudioCaptureOptions`: Audio capture settings
- `VideoCaptureOptions`: Video capture settings
- `VideoPresets43`: Standard video resolution presets
- `AudioPresets`: Standard audio quality presets
- `TrackPublishOptions`: Track publishing configuration

### Room Lifecycle

Module MUST follow LiveKit room lifecycle correctly:

1. **Create Room**: `new Room(options)` with appropriate RoomOptions
2. **Prepare Connection** (optional): `room.prepareConnection(url, token)` for faster connect
3. **Connect**: `await room.connect(url, token)` - MUST await completion
4. **Handle Events**: Register handlers for RoomEvent types before connecting
5. **Disconnect**: `room.disconnect()` - MUST call on cleanup

### Event Handling

Module MUST handle these critical RoomEvent types:

- `RoomEvent.TrackSubscribed`: Remote track available - attach to DOM
- `RoomEvent.TrackUnsubscribed`: Remote track removed - detach from DOM
- `RoomEvent.Disconnected`: Connection lost - handle reconnection or cleanup
- `RoomEvent.ActiveSpeakersChanged`: Speaking indicators update
- `RoomEvent.ConnectionQualityChanged`: Connection quality updates
- `RoomEvent.LocalTrackUnpublished`: Local track ended - update UI
- `RoomEvent.MediaDevicesError`: Device access failed - notify user

### Track Management

**Publishing**:

- Use `room.localParticipant.publishTrack()` for custom tracks
- Use `room.localParticipant.setCameraEnabled()` / `setMicrophoneEnabled()` for defaults
- MUST handle publish failures gracefully

**Subscribing**:

- Tracks auto-subscribe by default
- Use `track.attach()` to get HTMLMediaElement
- Use `track.detach()` on cleanup to prevent memory leaks

**Muting**:

- Use `publication.setMuted()` for local tracks
- Respect `publication.isMuted` for remote tracks

### Audio Playback

Browsers restrict autoplay. Module MUST:

- Listen for `RoomEvent.AudioPlaybackStatusChanged`
- Check `room.canPlaybackAudio` before assuming audio works
- Call `room.startAudio()` in user interaction handler if blocked
- Provide UI indication when user action is required

### Device Management

- Use `Room.getLocalDevices(kind)` to enumerate devices
- Use `room.switchActiveDevice(kind, deviceId)` to change devices
- Handle `MediaDeviceFailure` errors:
  - `PermissionDenied`: User denied access
  - `NotFound`: Device unavailable
  - `DeviceInUse`: Device locked by another process

### Error Handling

Module MUST handle LiveKit error codes:

| Code | Name                   | Action                                  |
| ---- | ---------------------- | --------------------------------------- |
| 1    | ConnectionError        | Retry with backoff or notify user       |
| 10   | UnsupportedServer      | Notify user of server incompatibility   |
| 20   | TrackInvalidError      | Log and skip track                      |
| 21   | DeviceUnsupportedError | Notify user, suggest alternatives       |

### Token Management

- Tokens MUST be generated server-side with appropriate grants
- Token grants MUST include: `room`, `canPublish`, `canSubscribe`
- Tokens SHOULD have reasonable TTL (not too short, not infinite)
- NEVER expose API secrets in client code

### Browser Compatibility

Per LiveKit SDK requirements:

- Chrome: Windows, macOS, Linux, Android
- Firefox: Windows, macOS, Linux, Android
- Safari: macOS, iOS
- Edge (Chromium): Windows, macOS

Use `isBrowserSupported()` to check compatibility before connecting.

## FoundryVTT Module Standards

Per the [official module development documentation](https://foundryvtt.com/article/module-development/),
this module MUST adhere to the following FoundryVTT conventions:

### Module Manifest (module.json)

Required fields MUST be present and accurate:

- `id`: Must match module directory name exactly (lowercase, hyphens only)
- `title`: Human-readable name displayed in Setup menu
- `description`: Feature description (may contain HTML)
- `version`: Semantic version string
- `compatibility`: Object with `minimum`, `verified`, and optionally `maximum` FVTT versions
- `authors`: Array of author objects with name and contact info

Optional fields used by this module:

- `esmodules`: ES6 module entry points (preferred over `scripts`)
- `styles`: CSS stylesheets to include
- `languages`: Localization file definitions
- `socket`: Set to `true` for module socket namespace (`module.avclient-livekit`)
- `url`: Repository URL for user reference
- `manifest`: Stable URL to latest module.json for updates
- `download`: URL to versioned release zip archive
- `relationships`: Dependencies on other modules if any

### Hooks Usage

Module MUST use FoundryVTT's Hooks framework correctly:

- `Hooks.on("init", ...)`: Register settings, configure module before game data loads
- `Hooks.on("ready", ...)`: Access game data, initialize connections after core ready
- A/V specific hooks as documented in FoundryVTT API

### Localization

- All user-facing strings MUST use FoundryVTT's localization system
- Language files MUST be declared in module.json `languages` array
- Default English translations required in `lang/en.json`

## Development Standards

### Code Quality

- ESLint and Prettier configurations MUST be followed for all contributions
- Build MUST complete without errors or warnings before merge
- User-facing text MUST support localization via FoundryVTT's i18n system

### Testing Expectations

- Manual testing against current FoundryVTT stable release required before release
- Regression testing for breakout rooms, audio modes, and connection handling
- Browser compatibility: Latest Chrome, Firefox, and Safari

### Versioning

This module follows semantic versioning aligned with FoundryVTT compatibility:

- **MAJOR**: Breaking changes or new FoundryVTT major version support
- **MINOR**: New features (e.g., breakout rooms, external client)
- **PATCH**: Bug fixes and minor improvements

## Governance

This constitution governs all development decisions for LiveKit AVClient. Amendments
require documentation in this file with version increment.

**Amendment Process**:

1. Propose change with rationale
2. Update constitution with new version
3. Verify dependent templates remain consistent
4. Document change in Sync Impact Report (HTML comment at top of file)

**Compliance Review**: All PRs and code reviews SHOULD verify adherence to these
principles. Constitution violations require explicit justification or constitution
amendment.

**Version**: 1.3.0 | **Ratified**: 2026-02-07 | **Last Amended**: 2026-02-07
