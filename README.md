# Discord Plus for Winamp

Discord Plus brings Discord Rich Presence to Winamp. Friends can see your current track, artist, cover art, and playback progress on your Discord profile. Pause or stop the music and the activity disappears.

[**Download Here**](https://github.com/Soup-o-Stat/discord-plus-winamp-plugin/releases)

![screenshot1](screenshots/full_preview.png)

## Installation

Tested with **Winamp 5.9.2 (32-bit)** on Windows. You'll need the **Discord desktop app**. The application ID is built in.

1. Open the latest release and download the plug-in under **Assets**. If it's a ZIP, extract it first.
2. In Winamp, press `Ctrl+P` and select **Plug-ins** to find your plug-in folder. The usual path is `C:\Program Files (x86)\Winamp\Plugins`.
3. Close Winamp and copy `gen_discord_plus.dll` directly into that folder. **Keep the `gen_` prefix** so Winamp can load the plug-in.
4. Open Discord, start Winamp, and play a track. Check your Discord profile to see what's playing.

<details>
<summary>Where to find the plug-in folder in Winamp</summary>

![screenshot2](screenshots/where_is_your_folder.png)

</details>

## Settings

Press `Ctrl+P` in Winamp, go to **Plug-ins → General Purpose**, and double-click **Discord Plus**.

You can turn sharing on or off, add “Listening to” before the track title, and choose where to look for cover art. **Status** shows whether Discord confirmed the activity and which service found the cover.

<p>
  <img src="screenshots/settings.png" width="60%" alt="Discord Plus settings showing a confirmed activity and cover art from Bandcamp">
  <img src="screenshots/profile.png" width="37%" alt="Discord profile showing Endless Misery (Instrumental) by Ridiculon with album art and a progress bar">
</p>

By default, the plug-in searches **Deezer → iTunes → Bandcamp** in that order. It sends the artist and album title to each service it checks. If the album tag is missing, it uses the track title instead. Your music files and local artwork stay on your PC.
