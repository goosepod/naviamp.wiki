## Before you connect

Install Naviamp using the channel for your device. Use the Navidrome address that already works in a browser on the same network or VPN, plus a Navidrome account with access to your music. Check the project’s install instructions for the current store, beta, and standalone options. [Downloads and platform instructions](https://github.com/goosepod/naviamp#get-naviamp)

Using F-Droid or a direct APK in the car? See [how to show Naviamp in Android Auto](Troubleshooting#naviamp-is-missing-from-android-auto).

## Connect to Navidrome

1. Open Naviamp. On an existing installation, open **Settings → Source → Connections → New connection**.
2. Choose **Navidrome** as the provider. Enter the **Server URL**, including `https://` and any reverse-proxy path prefix. For example, use `https://music.example.net/navidrome` if that is where the Navidrome web app opens. Use the server’s base address.
3. Enter your Navidrome credentials. If you manage more than one server, give the connection a recognizable **Connection name** such as **Home music**.
4. Choose **Save and connect**. Let the library load, then open **Library** and select **Albums**.
5. Open an album and select a song. Open the player from the mini-player or playback bar to confirm that the title, audio, and queue appear.

## Find your way around

| Screen | What to do there |
| --- | --- |
| [Home](Home-Screen) | Resume familiar music or start from a mix, collection, or station. |
| [Library and search](Library-and-Search) | Browse by media type, switch library scope, or look up a title. |
| [Now Playing](Now-Playing-and-Queue) | Seek, read lyrics, inspect audio, pick an output, or edit the queue. |
| [Playlists](Playlists-and-Smart-Playlists) | Open saved track lists and make new ones. |
| [Downloads](Downloads-and-Offline-Listening) | Check which music is stored on the device. |
| [Settings](Settings) | Manage servers, playback, personalization, and local data. |

A track or album usually opens when selected. Use the overflow menu, right-click, or touch context gesture where available for actions such as **Play Next**, **Add to Queue**, **Add to Playlist**, and **Download**.

If your server has a private CA, client certificate, or separate LAN and remote addresses, use [Source and sync](Settings-Source-and-Sync). If the first connection fails, start with [Troubleshooting](Troubleshooting#connection-fails).
