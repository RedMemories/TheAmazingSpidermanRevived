# The Amazing Spider-Man Revived

[![Title screen](screenshots/title-screen.png)](screenshots/title-screen.png)

> Spider-Man is a trademark of Marvel. The Amazing Spider-Man mobile game is by Gameloft. This is a non-commercial fan project, not affiliated with Marvel, Sony or Gameloft. The game was pulled from the stores years ago. This repo is my private archive, please don't share the release files.

## What I did

I didn't remake the game and I didn't touch the gameplay. The original engine runs inside a new 64-bit app that translates its old code on the fly, so the city, the missions and the story are exactly the ones from 2012.

Once it was running, I gave it the treatment it deserves on a modern phone:

- full screen on today's tall displays, edge to edge, with the HUD no longer cut off on the right
- native resolution with 4x anti-aliasing, so edges are clean instead of jagged
- 32-bit color instead of the original 16-bit
- the highest graphics profile: the game didn't recognize modern GPUs and fell back to its low-end phone settings, now it always uses the full one, with higher resolution textures, bloom, lens flares, depth of field, longer draw distance and more cars and people in the streets
- sharper textures, especially roads and buildings seen at an angle
- the iOS look: warm sunny lighting and the richer, warmer colors of the iPhone version (a red and blue suit that really pops), plus the iOS menus, HUD, fonts and city map, which have smoother colors and sharper text than the Android ones
- no more shimmering on Spider-Man's suit
- touch buttons with the same proportions on every phone, also on 720p screens where they used to be huge
- a steady 60 fps

[![Rooftop](screenshots/rooftop.png)](screenshots/rooftop.png)

[![Street fight](screenshots/street-fight.png)](screenshots/street-fight.png)

I also cleaned up everything that was left over from Gameloft's online stuff. The game is now fully offline, with no ads and no tracking, and it doesn't ask for any permission. The buttons that sent you to services that don't exist anymore (Gameloft LIVE, More Games, cloud saves, Twitter and Facebook sharing) are gone, and so are the buttons to buy in-game money with real money. The old downloader and the Google Play license check, which can't work anymore, are gone too: the game data is packed inside the APK, so there's nothing to download separately.

You can also play with a controller. Connect a gamepad (Bluetooth or USB) or use the built-in controls of an Android handheld (AYN Odin, Retroid...) and the game switches to the controls it originally had for the Xperia Play, menus included: D-pad or left stick to move, A to jump and confirm, right stick to turn the camera. You can connect it even while you're playing. Without a controller nothing changes, the touch controls work as before.

[![Oscorp](screenshots/oscorp.png)](screenshots/oscorp.png)

[![Takedown](screenshots/takedown.png)](screenshots/takedown.png)

[![Cinematic](screenshots/cinematic.png)](screenshots/cinematic.png)

## Install

1. Download `SpiderManRevived.apk` from **Releases**
2. Install it
3. Open it. The first launch takes a little while to unpack the game, after that it starts right away

No PC, no extra downloads, no account.

If Android says the package is invalid or the game files can't be prepared, the download probably stopped halfway: the APK is about 730 MB, so download it again (a download manager that can resume helps on slow connections). Each release lists the SHA-256 of its files, so you can check that yours is complete.

## Settings

If the game is slow or your phone gets hot, long-press the app icon and tap **Settings**. You can:

- turn off anti-aliasing (the heaviest option on mid-range phones, try this first)
- lower the resolution to 75% or 50%
- cap the frame rate at 30 fps
- turn off the post-processing effects (bloom, color grading, motion blur)
- switch between the iOS colors and the original Android ones
- reduce the traffic and the people in the streets, which is lighter on the CPU
- play in 16:9 with black bars at the sides instead of full screen
- cheats: unlimited Spiders, unlimited Skill Points and god mode (off by default)

Saving restarts the game, your progress is kept.

## Updating and saves

To update, install the new APK over the old one: don't uninstall first, uninstalling deletes your saves. If you already have 1.6 or newer installed, you can download the small `SpiderManRevived-update.apk` (about 20 MB) instead of the full one: it reuses the game files that are already on your phone. From 1.8 on, if you do uninstall, Android asks whether to keep the app data: say yes to keep your progress.

Photos you take with the in-game camera go to your gallery, in Pictures/Spider-Man.

Saves from other versions of the game (the original Gameloft app or other repacks) can't be imported: Android keeps every app's saves in a private folder that other apps can't read without root.

## Requirements

- 64-bit Android phone with Android 10 or newer
- about 2.5 GB of free space

I play it on a Galaxy S26 Ultra with Android 16. I haven't tried it on phones without a Snapdragon chip yet (MediaTek Dimensity, Exynos, Google Tensor): if you play on one of them, let me know how it runs.

## Credits

Revived by **RedMemories**

Thanks to the [dynarmic](https://github.com/azahar-emu/dynarmic) project, which makes running the old engine possible.

Original game by Gameloft.

## 🎮 What should I revive next?

Request a game or vote for the next one on **[redmemories.it](https://www.redmemories.it)**: the most voted games are the first ones I look at.

☕ Support my work

If you enjoy my projects and would like to support my work, you can send a tip in **USDC on the Polygon network**. Every project I create is and will always remain free, but any support is greatly appreciated and helps me keep working on new projects and improvements.

```
0x0e1C11ccA29E9D2AAa9384eE0d5464f4d079E61D
```

⚠️ Send only **USDC on Polygon** to this address: other tokens or networks could be lost.

Thank you for your support! ❤️
