## Connection fails

1. Open the server URL in a browser on the same device and network. For a server behind a VPN, make sure the VPN is active.
2. Verify the scheme, port, and any path prefix. Confirm that the address opens Navidrome and that the same account can sign in.
3. For a private CA or client identity, check the certificate files under [Source → Connections](Settings-Source-and-Sync#advanced-connection-options).
4. If playback fails only away from home, check whether the address works from that network. Test each configured fallback address on the network where it is intended to work.

## A library item or section is missing

- Verify the current server and [selected music libraries](Library-and-Search#switch-or-combine-music-libraries). Check whether Navidrome can see the item.
- If **Offline Mode** is enabled, search is restricted to downloaded tracks.
- If the server shows newly scanned music and Naviamp does not, use **Refresh library** in [Debugging](Settings-Storage-and-Diagnostics#debugging).
- For a missing Home section, check visibility and whether the account has the needed favorites, play history, stations, or similarity data. [Home section guide](Home-Screen)
- For a missing edit button, confirm write permissions. For missing Sonic Mix or smart-playlist authoring, confirm the server’s capabilities and Navidrome connection type.

## Playback or downloads fail

| Symptom | Check |
| --- | --- |
| Playback is silent | Check player and system volume, the selected output device, and whether playback is targeting a remote device. |
| Only transcoded audio fails | Try **Maximum** to see whether the issue is isolated to the chosen server codec or bitrate. |
| A downloaded album won’t play offline | Confirm the download completed on this device and that its storage location is still accessible. |
| A live station won’t start | Test the provider’s direct stream URL and distinguish it from the station homepage. |
| Lyrics or live metadata are missing | The provider or stream may supply limited data. Check the lyrics source order or station Stream Details. |
| Tracks don’t overlap | Check **Crossfade** and whether **Strict** sample-rate matching is enabled. |

## Report a problem

Include the Naviamp version from **Settings → About**, OS and device, Navidrome version, the exact screen and action, and what you expected. Mention whether the same file, stream, or action works in Navidrome’s web interface. Remove passwords, tokens, private addresses, and certificate details from logs or screenshots before sharing. [Naviamp Issues](https://github.com/goosepod/naviamp/issues)
