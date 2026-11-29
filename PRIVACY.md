# Nojtch privacy

**Short version:** Nojtch works on your Mac. There's no account, no analytics, no tracking and no ads. A few features fetch things from the internet, listed below, and only send what they need.

## What stays on your Mac

- **Settings**, and cached lyrics and album art.
- **Clipboard History** (if you turn it on): encrypted on your Mac, with the key in your Keychain. Copies that apps mark as private, as most password managers do, are never kept, and neither are copies from the apps on your ignore list.
- **Face Unlock** (experimental, if you set it up): measurements of your face, stored as numbers, together with your login password, in your Mac's Keychain. No photos are ever kept. The camera is only on while you set Face Unlock up, and for the few seconds it's looking for you. If your Mac's screen is locked, it types your password for you, and it checks that the screen is still locked before every key.
- **Your Keychain:** Face Unlock's data and the clipboard key are kept in one item, with a spare copy of the clipboard key in a second. macOS asks you before a new version of Nojtch can read it.
- **Enhanced glass** (optional): when the island opens, Nojtch looks at the area behind it for a moment to draw the glass. That image is never saved or sent anywhere. macOS shows its recording dot while it happens.
- **Equalizer** (if you turn it on): the sound of the app you choose, or of every app if you pick All apps, is processed as it plays. It's never recorded or sent anywhere, and your microphone isn't used.

## What leaves your Mac, and only when you use the feature

| Feature | Sent to | What's sent |
|---|---|---|
| Synced lyrics | [LRCLIB](https://lrclib.net) | The current song's title, artist, album and length |
| Lock-screen weather | [Open-Meteo](https://open-meteo.com) | Your approximate location, rounded to about 1 km |
| Place name with the weather | Apple Maps | The same rounded location |
| Find sharper album art (on with the lock screen's album art, for songs whose cover is small) | Apple's iTunes Search | The song's artist and album, or its title if there's no album |
| Spotify covers (when Nojtch reads Spotify directly) | Spotify's servers | A request for that cover |
| Updates | GitHub (this repository) | A request for the newest version's details, like any download |
| Report a Problem | GitHub (this repository) | Only what you write, plus your Nojtch and macOS versions and whether your Mac is Apple Silicon or Intel (filled in for you to see first). Reports are public. |

Lyrics and sharper album art are looked up as songs play, not only while your Mac is locked. You can turn them off in Settings › Media and Settings › Lock Screen.

These services see your IP address when Nojtch contacts them, like any website you visit. Nojtch adds nothing that identifies you.

## Permissions

Nojtch asks for each macOS permission only when you turn on a feature that needs it (for example Camera for Face Unlock, System Audio Recording for the equalizer, Accessibility for Scroll Direction), and each request explains why. You can turn any of them off in System Settings › Privacy & Security.

## Removing everything

Settings › General › **Uninstall Nojtch** removes the app and everything it saved on your Mac: Face Unlock's data and password, clipboard history, cached files, settings and the permissions you gave it.

Dragging Nojtch to the Trash leaves its settings and its Keychain items behind, so use Uninstall Nojtch instead.

## Questions

Open an issue in this repository, or use N menu › Report a Problem.
