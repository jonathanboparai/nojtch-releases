# Nojtch privacy

**Short version:** Nojtch works on your Mac. There's no account, no analytics, no tracking and no ads. A few features fetch things from the internet, listed below, and only send what they need.

## What stays on your Mac

- **Settings**, and cached lyrics, album art and site icons.
- **Clipboard** (if you turn it on): encrypted on your Mac, with the key in a private file in Nojtch's folder (readable only by you, not backed up). Copies that apps mark as private, as most password managers do, are never kept, and neither are copies from the apps on your ignore list.
- **Calendar and Reminders:** read to show them, and to add or tick off a reminder. Nothing leaves your Mac.
- **Shelf, Copy Text, converting and removing backgrounds:** done on your Mac.
- **Sharper glass** (optional) and **Copy Text:** they look at part of your screen for a moment. The picture is never saved or sent.
- **Mirror:** the camera is on only while Mirror is open. Nothing is recorded.
- **Claude Code** (if you connect it): Nojtch adds hooks to Claude's settings file and talks to them only on your Mac.

## What leaves your Mac, and only when you use the feature

| Feature | Sent to | What's sent |
|---|---|---|
| Synced lyrics | [LRCLIB](https://lrclib.net) | The current song's title, artist, album and length |
| Lock-screen weather | [Open-Meteo](https://open-meteo.com) | Your approximate location, rounded to about 1 km |
| Place name with the weather | Apple Maps | The same rounded location |
| Sharper album art (lock screen, for songs whose cover is small) | Apple's iTunes Search | The song's artist and album, or its title if there's no album |
| Link cards in the clipboard | The site you copied a link to | A request for that site's icon |
| Spotify covers (when Nojtch reads Spotify directly) | Spotify's servers | A request for that cover |
| AirDrop from the Shelf | The device you pick | The files you chose |
| Updates | GitHub | A request for the newest version's details, like any download |
| Report a Problem | GitHub | Only what you write, plus your Nojtch and macOS versions and your Mac's chip type (shown to you first). Reports are public. |

These services see your IP address when Nojtch contacts them, like any website you visit. Nojtch adds nothing that identifies you.

## Permissions

Nojtch asks for each macOS permission only when you turn on a feature that needs it, and each request explains why. You can turn any of them off in System Settings › Privacy & Security.

## Removing everything

Settings › General › **Uninstall Nojtch** removes the app and everything it saved on your Mac. Dragging Nojtch to the Trash leaves its settings and files behind, so use Uninstall Nojtch instead.

## Questions

Open an issue in the nojtch-releases repository, or use N menu › Report a Problem.
