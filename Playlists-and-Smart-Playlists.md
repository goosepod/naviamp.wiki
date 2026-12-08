Open **Playlists** to find saved track lists from the active server. A regular playlist keeps the tracks you add and the order you set. A smart playlist re-evaluates its rules as the server’s library changes.

<img src="https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/desktop-demo/playlists-wide.jpg" alt="Wide Playlists screen with Downtempo Picks, Night Drive, and Sunday Morning" width="850">

<details>
<summary>Narrow Playlists view</summary>

<img src="https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/desktop-demo/playlists-narrow.jpg" alt="Narrow Playlists screen with the same playlists, play controls, and item menus" width="410">

</details>

## Make and edit a regular playlist

1. Open a song, album, or other supported item’s menu and choose **Add to Playlist**.
2. Pick an existing playlist or create one in the picker. For example, create **Sunday Morning** and add two albums.
3. Open **Playlists → Sunday Morning**. Use its menu to rename or edit it. Reorder or remove tracks where editing is available.
4. Play from the top, select a track, or shuffle the playlist.

You can also save the current queue from [Now Playing](Now-Playing-and-Queue) or save the result of a [mix](Mixes-and-Discovery). Playlist edits require write access. A playlist visible to you can belong to another user.

## Build a Navidrome smart playlist

1. In **Playlists**, open the creation menu and choose the smart-playlist option when available.
2. Give it a name and add a rule. For example, make **Jazz Favorites** with a genre rule of Jazz and a rating threshold of four stars.
3. Rule and sort fields are searchable and grouped, and values use star ratings, choices, units, and date presets. Group rules to require all or any of them. Add a sort order, such as highest rating first, and an optional result limit.
4. Preview supported rules against the synced library, adjust the rules if needed, and save. You can also import a Navidrome smart-playlist JSON definition where offered.

To start from an existing smart playlist, use its menu to duplicate it with its rules, sort, limit, and refresh settings. The editor asks before discarding unsaved changes.

Smart-playlist authoring uses Navidrome’s native API. If only the regular playlist option appears, check the connection type and server permissions. A local preview reflects the library data Naviamp has synced.
