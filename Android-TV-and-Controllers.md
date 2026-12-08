## Browse on Android TV

Use the remote’s **Up**, **Down**, **Left**, and **Right** buttons to move focus. Look for the raised or highlighted control. On an album or artist card, the focused artwork grows slightly and gains a blue halo. Press **Select** to open the highlighted item. Press **Back** to close a menu or return to the previous screen.

1. On **Home**, press **Down** to enter the music rows. Use **Left** and **Right** to move within a row and **Up** or **Down** to move between rows.
2. To browse by type, return to the navigation bar and choose **Library**. Choose a category such as **Artists**, **Albums**, or **Songs**, then press **Down** to enter the results. Select an album to see its tracks and start playback.
3. Once music is playing, use the navigation bar to [open Now Playing and the queue](#now-playing-and-the-queue-on-android-tv).
4. Open the gear icon for **Settings**. **Sources** manages accounts, **Home** lets you hide or reorder TV rows, and **Devices** [connects your other devices](#connect-your-devices).

On Home, the blue ring around **June Meridian** shows which artist is in focus after pressing **Down**, then **Right**.

![Android TV Home with the June Meridian artist card highlighted by the remote](https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/android-tv/tv-home-focus.jpg)

In **Library → Artists**, the focus ring is on **Hollow Atlas**. Press **Select** here to open that artist.

![Android TV Library Artists view with the Hollow Atlas portrait outlined in blue](https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/android-tv/tv-library-focus.jpg)

## Now Playing and the queue on Android TV

### Open Now Playing

Start an album or playlist to give the queue some upcoming tracks. From a browsing screen, press **Up** until focus reaches the top navigation bar. Move **Left** or **Right** to **Now Playing**, then press **Select** to open the player. If playback already opened the player, go straight to **Queue**.

![Android TV navigation with Now Playing highlighted and a preview of the current track below](https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/android-tv/tv-now-playing-navigation.jpg)

### Open and use the queue

If the player controls have faded, press a direction to bring them back. From **Play/Pause**, press **Right** until **Queue** is highlighted, then press **Select**. Look for the list with a right-pointing arrow between **Lyrics** and the heart.

![Android TV Now Playing with the Queue button highlighted in the bottom row](https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/android-tv/tv-now-playing-queue-button.jpg)

The queue opens beside the player. Use **Up** or **Down** to highlight a track and press **Select** to play it. On an upcoming track, **Right** opens its actions. To reorder it, press **Left**, move it with **Up** or **Down**, then press **Select** or **Right** to place it. Press **Back** to cancel a move or close the queue. From the player, press **Back** again to return to the navigation bar.

![Android TV Now Playing with the queue open and an upcoming track highlighted](https://raw.githubusercontent.com/wiki/goosepod/naviamp/images/android-tv/tv-now-playing-queue.jpg)

## Connect your devices

Naviamp Connect (beta) links Naviamp on Android, Android TV, and desktop so you can play on, or continue on, another of your devices. Update every device to Naviamp 2.13 or later; earlier versions use a different pairing flow and cannot connect. Connect is not included on iPhone, iPad, or Apple TV.

### Show a code on the device you want to add

On the TV or other device you want to add, open **Settings → Devices → Let another device connect**. Naviamp shows a six-digit code and a QR code, and makes a new code from time to time. Showing the code is what allows a connection, so share it only with your own devices. There is no separate approval prompt.

### Enter the code on your other device

On the device you already use, open **Settings → Devices → Connect a device**. Choose the device under **Nearby** and type the code in **Code**. On Android you can choose **Scan QR code** and point the camera at the QR code instead. The camera is used only while you scan.

### Sign the device in

When the devices connect, Naviamp shows that the device is connected. Choose **Sign it in with my accounts and settings** to send your saved accounts, including passwords, API keys and Aurral companions, to the other device. Turn on **Include my settings** to send your settings too. This works in either direction, and the accounts travel directly between your devices over the encrypted local connection. Choose **Play on** followed by the device's name to start playback there, or **Done**.

### Use your devices

**Settings → Devices → Your devices** lists the devices you have connected, with whether each is **Available**, **Playing**, **Paused**, or **Offline**. You can rename a device on this device, or choose **Forget**; forgetting removes the device on both sides when both can be reached.

In Now Playing, the **Play on** picker lists your devices next to Cast receivers. Choose a device to play there, or choose **Continue on** followed by its name to move the queue and position to it. Select this device again to bring playback back.

### If a device does not appear

Check that both devices run Naviamp 2.13 or later, are on the same network, and can reach each other. Allow local network access where the system asks for it. Connect uses TCP port 42430 by default, so allow it through firewalls. If the code expired, use the new code shown on the other device.

To connect by address, for example over Tailscale, choose **Can't connect?** on the device showing the code to see its address and port. On your other device, choose **Can't find it?**, enter them in **Address and port**, and choose **Connect at an address**. A device reached only by address shows no live status, and **Forget** on it is local only. See [Connect over Tailscale or another private network](https://github.com/goosepod/naviamp/blob/main/docs/connect-manual-tailnet.md).
