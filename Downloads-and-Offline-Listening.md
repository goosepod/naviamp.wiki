Download music before a flight or a trip with unreliable service. **Downloads** shows the music saved on the current device and the progress of pending work. Prefetched audio is managed separately in **Audio Cache**.

<img src="https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/desktop-demo/downloads-wide.jpg" alt="Wide Downloads window showing six saved files, storage usage, and the Sunday Morning playlist download" width="850">

<details>
<summary>Narrow Downloads view</summary>

<img src="https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/desktop-demo/downloads-narrow.jpg" alt="Narrow Downloads window showing a completed six-track download and the saved tracks" width="410">

</details>

## Save music for a trip

1. While connected to Navidrome, open an album, track, or playlist that offers **Download**.
2. Choose **Download**, then open **Downloads** and let it finish. Verify the music is listed as saved before you leave.
3. If you want to test the trip setup, enable **Offline Mode** or disconnect from the network and play a downloaded track. Open the offline dashboard if the app cannot reach your server.
4. Use the Downloads menu to remove copies from the device when you need space. The source music remains on the server.

Downloaded playlists can be browsed and played offline. They keep their order and show how many tracks are available, such as "18 of 20 tracks available offline", and **Play** and **Shuffle** use only the downloaded tracks. Playlists downloaded before Naviamp 2.13 appear offline after you download them again.

With no network, or with **Offline Mode** on, Naviamp opens offline right away and reconnects by itself when the network returns. In Offline Mode, tracks that are not downloaded are skipped with a notice.

If a playlist has changed on the server, verify the specific tracks you plan to take. Availability depends on what has finished downloading to this device.

## Open the offline dashboard

On **Downloads**, expand **Offline dashboard** to check saved tracks, storage usage, and pending actions. The demo playlist **Sunday Morning** has six saved tracks.

<img src="https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/desktop-demo/offline-dashboard-wide.jpg" alt="Wide Downloads screen with the offline dashboard expanded, showing six downloaded tracks, playback cache, and pending actions" width="850">

<details>
<summary>Narrow offline dashboard</summary>

<img src="https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/desktop-demo/offline-dashboard-narrow.jpg" alt="Narrow offline dashboard showing offline readiness and storage usage above the saved track list" width="410">

</details>

## Keep a collection downloaded

Use **Keep downloaded** when you want Naviamp to maintain offline copies for a supported collection. On an artist page you may be offered **Favorite albums only** or **All albums by this artist**. Review the proposed track count and estimated storage before confirming. When you choose **Stop keeping downloaded**, the app can keep existing files or remove unneeded copies.

## Choose storage and quality

- **Saved Files** controls the requested quality of new downloads. **Maximum** favors original quality, while transcoding requires server support. Use the quality prompt if you also want to replace existing saved copies.
- **Downloaded Track Playback** chooses whether Naviamp tries the downloaded file or the server first.
- **Offline Mode** limits search to downloaded tracks.
- **Download Storage Budget** limits the space for saved files. If a download will not fit, Naviamp offers **Download what fits**, **Free up space**, **Change limit**, or **Cancel**. **Storage** chooses a location on hosts that support alternatives.
- When a server turns off downloads but allows streaming, you can still save tracks for offline listening.
- **Allow downloads on mobile data**, where available, controls whether downloads can use cellular data.

See [Storage and diagnostics](Settings-Storage-and-Diagnostics) for the distinction between downloads and prefetch storage.
