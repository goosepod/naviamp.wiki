## Downloads

**Path** · Settings → Downloads

<img src="https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/desktop-demo/settings-downloads.jpg" alt="Downloads settings with Saved Files, Downloaded Track Playback, Offline Mode, budget, and location" width="850">

| Setting | What it changes |
| --- | --- |
| **Saved Files** | Requested format and bitrate of newly saved copies. If prompted, choose whether to replace existing downloads. |
| **Downloaded Track Playback** | **Prefer downloads** plays the saved file first. **Prefer server** streams first and falls back to a saved copy if streaming fails. |
| **Allow downloads on mobile data** | Controls cellular downloads where supported. |
| **Offline Mode** | Limits searches to downloaded tracks while enabled. |
| **Download Storage Budget** | Sets the maximum space assigned to saved music. A download that will not fit offers **Download what fits**, **Free up space**, **Change limit**, or **Cancel**. |
| **Download location** | Selects where saved files live on hosts with configurable download locations. **Storage** shows current usage. |

Use the [Downloads walkthrough](Downloads-and-Offline-Listening#save-music-for-a-trip) to verify a complete offline setup.

## Audio Cache

**Path** · Settings → Audio Cache

<img src="https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/desktop-demo/settings-audio-cache.jpg" alt="Audio Cache settings with prefetch, depth, budget, and cache location" width="850">

| Setting | What it changes |
| --- | --- |
| **Enable audio prefetch** | Temporarily caches upcoming tracks to help smooth playback. |
| **Prefetch on Wi-Fi/Ethernet** and **Prefetch on mobile data** | Set how many tracks ahead Naviamp caches on each kind of network. The defaults are 2 on Wi-Fi or Ethernet and 1 on mobile data. Mobile data also covers other metered networks and unknown network types; Android and iPhone follow the system's metered or Low Data Mode state. Your earlier single depth carries over to both. |
| **Audio Cache Budget** | Limits the space available for prefetched audio. |
| **Cache location** | Selects where prefetched audio is stored when the host offers alternatives. **Storage** shows current usage. |

Use Downloads for music you intend to keep offline. The prefetch cache can be replaced as the queue changes.

## Debugging

**Path** · Settings → Debugging

| Tool | When to use it |
| --- | --- |
| **Debug logging** | Records more detail for troubleshooting a repeatable problem (Naviamp 2.12.2 and later keep warnings and errors even when it is off). Turn it on before reproducing the problem, then share the report. |
| **Debug log** | Naviamp 2.12.2 and later: shows the last unexpected close. **Preview report** shows exactly what would be sent; **Copy**, **Share** (Android and iOS) or **Save** (desktop) send it; **Clear log** deletes the report and the log from this device. Reports never include server addresses, usernames, passwords, or other credentials, but they do include music titles. |
| **Stats for Nerds** | Inspect runtime, connection, or playback details where the diagnostics panel is available. |
| **Refresh library** | Ask the app to update its library view after a change on the server. |
| **Clear Cache** | Remove temporary images, provider responses, prefetched audio, waveforms, and lyrics. |
| **Clear Library Index** | Remove the local browse index for the active server. Re-sync the library to rebuild it. |
| **Reset Database** | Removes local saved servers, downloads, caches, library data, playback history, and settings stored in the app database. Export the settings you need and plan to reconnect and download again before using it. |

If Naviamp closes unexpectedly, version 2.12.2 and later show **Naviamp closed unexpectedly.** the next time it opens. Choose **View report** to review the crash report and share it with a [GitHub issue](https://github.com/goosepod/naviamp/issues/new/choose). Nothing is sent automatically.

For a bug report, start with the app version from **About**, your platform, server version, and steps to reproduce. [Troubleshooting](Troubleshooting#report-a-problem)
