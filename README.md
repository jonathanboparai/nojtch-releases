# Nojtch

A Dynamic Island for your Mac's notch, plus lock screen widgets and handy tools.

This page is where you download Nojtch. The source code is private.

## Download

**[Download the newest Nojtch](../../releases/latest)**, then click the **.dmg** file under **Assets**.

Works on Macs with **macOS 26 (Tahoe) or newer**, with an Apple chip or Intel.

## Install it (first time only, about 2 minutes)

1. Open the file you downloaded, **Nojtch-x.y.z.dmg**.
2. Drag the **Nojtch** icon onto the **Applications** folder.
3. Open **Nojtch** from your **Applications** folder.
4. A message says **"Nojtch" Not Opened**. That's normal. Click **Done**.
5. Open **System Settings**, click **Privacy & Security**, and scroll to the bottom.
6. Next to **"Nojtch" was blocked**, click **Open Anyway**. Type your Mac password if asked, then click **Open Anyway** again.
7. Look for the **N** at the top of your screen. That's Nojtch. Move your pointer to the top middle of the screen to open it.

**Why the warning?** Nojtch isn't from the App Store, and Apple hasn't reviewed it yet. You only do steps 4 to 6 once.

## Already have Nojtch?

You don't need to download anything. Nojtch updates itself. To check now, click the **N** at the top of your screen, then **Settings › Updates › Check for Updates**.

## Need help?

Click the **N** at the top of your screen, then **Report a Problem…**. You can also [tell us here](../../issues/new).

**Privacy:** what Nojtch keeps on your Mac, and the little it sends: [PRIVACY.md](PRIVACY.md).

## Remove Nojtch

Click the **N** › **Settings › General › Uninstall Nojtch…**. It removes Nojtch and everything it saved.

## For advanced users

Instead of steps 4 to 6, you can run this in Terminal after step 2:

```sh
xattr -dr com.apple.quarantine /Applications/Nojtch.app && open /Applications/Nojtch.app
```

Copyright © 2026. All rights reserved.
