# Nojtch privacy

**Short version:** Nojtch works on your Mac. There's no account, no analytics, no tracking and no ads. A few features fetch things from the internet, listed below, and only send what they need.

## What stays on your Mac

- **Settings**, and cached lyrics and album art.
- **Clipboard History** (if you turn it on): encrypted on your Mac, with the key in your Keychain. Copies from password managers are never kept.
- **Face Unlock** (experimental, if you set it up): your face is stored as numbers that can't be turned back into a picture, together with your login password, in your Mac's Keychain. No photos are ever kept. The camera is only on for the few seconds Face Unlock is looking for you.
- **Enhanced glass** (optional): when the island opens, Nojtch looks at the area behind it for a moment to draw the glass. That image is never saved or sent anywhere. macOS shows its recording dot while it happens.
- **Equalizer** (if you turn it on): the app's sound is processed as it plays. It's never recorded or sent anywhere.

## What leaves your Mac, and only when you use the feature

| Feature | Sent to | What's sent |
|---|---|---|
| Synced lyrics | [LRCLIB](https://lrclib.net) | The current song's title, artist, album and length |
| Lock-screen weather | [Open-Meteo](https://open-meteo.com) | Your approximate location, rounded to about 1 km |
| Sharper album art (lock screen) | Apple's iTunes Search | The song's artist and album |
| Updates | GitHub (this repository) | A request for the newest version's details, like any download |
| Report a Problem | GitHub (this repository) | Only what you write, plus your Nojtch and macOS versions (filled in for you to see first) |

These services see your IP address when Nojtch contacts them, like any website you visit. Nojtch adds nothing that identifies you.

## Permissions

Nojtch asks for each macOS permission only when you turn on a feature that needs it (for example Camera for Face Unlock, Screen Recording for Enhanced glass, Accessibility for Scroll Direction), and each request explains why. You can turn any of them off in System Settings › Privacy & Security.

## Removing everything

Settings › General › **Uninstall Nojtch** removes the app and everything it saved on your Mac: Face Unlock's data and password, clipboard history, cached files, settings and the permissions you gave it.

## Questions

Open an issue in this repository, or use N menu › Report a Problem.
