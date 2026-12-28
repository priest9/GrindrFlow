# GrindFlow

A customized build forked from [ReGrind](https://github.com/codexrunnerregrind/regrind), itself a fork of [Open Grind](https://git.opengrind.org/open-grind/open-grind), an unofficial, free and ad-free Grindr client. Not affiliated with Grindr, ReGrind, or Open Grind.

Current target application version: **`1.0.3`** (Public and DEV channels share version name `1.0.3`; DEV identification lives inside Developer Settings → Update Center, never on the launcher icon). Default artwork is the flat black/yellow three-wave GrindFlow logo (`contrib/logo/grindflow-default.svg`).

This fork started because I wanted to try the app on my iPhone. The original builds for Android and desktop, so I got it running on iOS, then kept going and filled in the things I missed while using it every day.

I build this for myself and sideload it onto my own phone..


<img src="./contrib/screenshots/browse-grid.webp" alt="Browse grid" width="220">
<img src="./contrib/screenshots/right-now.webp" alt="Right Now" width="220">
<img src="./contrib/screenshots/inbox.webp" alt="Inbox" width="220">

> Every screenshot here is from demo mode (`OPEN_GRIND_DEMO=1`), so it's all mock data.

## Install on iOS

- **Install [SideStore](https://sidestore.io)** — follow its [setup guide](https://docs.sidestore.io/docs/installation/install).
- **Add this source** in SideStore, under Sources → **+**:

    ```
    https://raw.githubusercontent.com/codexrunnerregrind/regrind/main/ci/altstore/source.json
    ```

- **Install GrindFlow** from the source (upstream ReGrind history retained until a dedicated GrindFlow release host is configured).

Needs iOS 15 or later. Apps installed this way stop working after 7 days — turn on LocalDevVPN, then open SideStore and hit refresh.

## Install on Android

- **Download the APK** (`GrindFlow.apk` for stable or `GrindFlow-DEV.apk` for DEV; versioned immutable filenames for published releases) once a GrindFlow release host is configured. Upstream ReGrind reference: [latest release](https://github.com/codexrunnerregrind/regrind/releases/latest).
- **Open it** on your phone and allow installing from your browser or file manager when Android asks.

Needs Android 9 or later. Compatibility-critical package IDs remain `org.regrind` (stable) and `org.regrind.dev` (debug/DEV) so existing app data and sessions upgrade in place without losing state. Updates are strictly separated by compile-time channel (`You > Advanced > Update` for stable, `You > Developer Settings > Update Center` for DEV).

## Install on macOS

- **Download the zip** from the [latest release](https://github.com/codexrunnerregrind/regrind/releases/latest) — `regrind-v<version>-macos.zip` — and unzip it.
- **Move GrindFlow.app** to your Applications folder.
- **Allow it to open**, either:
    - in Terminal, run `xattr -dr com.apple.quarantine /Applications/GrindFlow.app`, or
    - open GrindFlow once, click **Done**, then go to System Settings → Privacy & Security and click **Open Anyway**.

## What's different

Some of this is mine, some comes from pull requests that haven't landed in the original project yet.

### Interface

- General redesign with a minimalist look
- Redesigned settings
- Appearance of the app: pick your own theme, colors, etc
- Set your current location, or pick one on the map
- Save the places you teleport to and jump straight back to them
- Swipe between tabs
- Swipe between profiles
- Haptics feedback
- A small bubble that shows up when someone views your profile
- Tap 7 times on app version to enter / leave Demo mode

<img src="./contrib/screenshots/profile-activity.webp" alt="Profile with recent tap and chat" width="220">
<img src="./contrib/screenshots/settings.webp" alt="Settings" width="220">
<img src="./contrib/screenshots/appearance.webp" alt="Appearance" width="220">

### Albums

- View albums shared with you
- Create and edit your own albums
- Add photos from your library to an album, or to your profile
- Share or unshare an album from the chat composer

<img src="./contrib/screenshots/albums-inbox.webp" alt="Albums inbox" width="220">
<img src="./contrib/screenshots/album-edit.webp" alt="Edit album" width="220">
<img src="./contrib/screenshots/album-share-expiry.webp" alt="Share with expiry" width="220">

### Chat

- Voice messages: record and send them, play the ones you get
- Support for video messages and locations
- Support for video calls
- Reply to messages, photos, videos, locations
- Share your location or pick a location
- Download media (photos / videos), or hold the download button to save a whole set at once
- Received photos gallery. All the photos from a conversation in one place, reachable from the chat top bar.

<img src="./contrib/screenshots/chat.webp" alt="Chat" width="220">
<img src="./contrib/screenshots/chat-theme.webp" alt="Chat with custom colors" width="220">
<img src="./contrib/screenshots/media-viewer.webp" alt="Media viewer" width="220">

### Accounts

- Sign several accounts in and switch between them from the account card at the top of Settings
- Each account keeps its own device identity, session, location, filters and online setting
- Only the account you're using is online. The others hold their sign-in but stay disconnected, so nobody sees them online until you switch back — which also means only the account in use notifies you.

<img src="./contrib/screenshots/accounts.webp" alt="Account switcher" width="220">
<img src="./contrib/screenshots/favorite-notes.webp" alt="Favorites with notes" width="220">

## Building

Same as the original project, see [BUILDING.md](./BUILDING.md) and [CONTRIBUTING.md](./CONTRIBUTING.md). For iOS you'll also need Xcode and your own signing identity.

## Credit

All foundational work belongs to [original Open Grind](https://git.opengrind.org/open-grind/open-grind) and the [ReGrind fork](https://github.com/codexrunnerregrind/regrind). Thanks to everyone who builds and maintains them.

## License

[MIT](./LICENSE), same as the original project. Logo, icons and other artwork: [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/), see [ARTWORK.md](./ARTWORK.md).
