# OneDeck

Turn your phone into a control deck for your Windows PC. Open apps, change volumes, control Discord, OBS and music, and use your phone as a clear mic, all from one page on your phone.

No phone app to install. The phone opens a page in its browser over your own Wi-Fi.

## What it does

- **Deck of keys:** open apps and websites, press shortcuts, type text, control music and the volume of each app. The same deck is on the phone and in the PC window.
- **Discord:** change voice channel, leave, deafen, and start or stop screen share without leaving your game.
- **OBS:** record, pause, go live, save a replay, mute, and switch scenes.
- **Livora:** change your wallpaper.
- **Mic and soundboard (OneJack):** use your phone or any mic, with noise removal and voice clean-up, plus a soundboard for calls and games.
- **Watch together:** play the PC's sound on several headphones at once.
- **PC stats:** CPU, GPU, RAM and network, live on the phone.
- **Emergency task manager:** when an app or the PC is stuck, close programs, restart or power off from the phone.

## Install

1. Download `OneDeck-Setup.exe` from **Releases** and run it. It's for 64-bit Windows 10 and 11.
2. Windows may show "Windows protected your PC", because the setup isn't signed. Choose **More info**, then **Run anyway** if you trust it.
3. Open OneDeck, choose the phone icon, and scan the code with your phone. Both need to be on the same Wi-Fi.
4. The phone's browser warns about the connection once, because the page comes from your own PC and not from a website. Continue past it.

The setup gets the virtual mic (VB-CABLE) from its maker, VB-Audio.

## Connect Discord (once)

1. On the [Discord developer page](https://discord.com/developers/applications), press **New Application** and call it OneDeck.
2. Under **OAuth2**, turn on **Public Client**.
3. Add the redirect `http://localhost` and save.
4. Copy the **Client ID** and paste it into the Discord page in OneDeck.
5. Press **Connect**, then **Authorize** in Discord.

OneDeck never asks for your Discord password.

## Good to know

- This is an early version. Discord and screen share are new, and the screen share command isn't officially documented by Discord, so it may not work on every version.
- The phone can only press keys that were set up on the PC. Only pair phones you trust: a paired phone can also close programs and turn the PC off.
- Settings stay on your PC, in `%APPDATA%\OneJack`.

## License

Copyright © 2026 Shorya099. All rights reserved. OneDeck is free to download and use, but it is not open source. See [LICENSE.txt](LICENSE.txt).

It includes work by other people, under their own licenses. They are listed in `THIRD-PARTY.txt`, which is installed with the app.
