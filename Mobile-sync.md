# Mobile sync

Use a phone to review a ride away from the computer, then bring it back into the desktop library. The **Mac or Windows computer hosts the library sync service**. A phone pairs with one computer and initiates sync. You can use desktop Sufni without pairing anything.

## Pair once

Start with Sufni installed on both devices. Use compatible app builds. Put the phone and computer on the same trusted local network and keep the desktop app open. Allow local network access when prompted.

1. On the phone, open the compact layout's drawer and choose **pair**. In the workspace layout, use the **Pair** chain button.
2. Wait for **Locating servers** to find the computer. If several computers run Sufni, verify which one shows your request before entering a PIN.

![Two successive phone pairing screens showing a display name, the request button with an example address and six PIN boxes](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/pairing.png)

1. Enter a **display name** that you will recognize on the desktop, such as “Trail phone”.
2. Tap **send pairing request to** the displayed address. The example uses a demonstration address. Sufni discovers yours automatically.
3. On the computer, look for **Pairing request from** your phone's name. Enter the six-digit PIN on the phone within **30 seconds**. Completing the PIN submits it and starts the first sync. If the code expires, request another one.

On the computer, open the lower **chain** icon to check the paired device list. The DAQ's **Live** page and the phone pairing screen are separate connections.

## A ride day

1. **Before leaving**, use **synchronize** on the phone. Check that the right bike and setup are available there.
2. **At the trail**, connect the phone to the DAQ's network and import the recording. Review the signals and save notes while the run is fresh. The computer can stay at home.
3. **Back at the computer**, put both devices on the same network again. Open desktop Sufni, then choose **synchronize** on the phone. In Workspace the button is labelled **Synchronize**.
4. Wait for **Sync successful**. Check the session date, name and notes on the computer and open the ride. Each device processes the recording locally, so the session row can arrive before all plots are ready.

## What travels with the session?

| Shared between devices | Stays local |
| --- | --- |
| Boards, bikes, linkage or travel curves, setups and calibrations | Pairing credentials and device preferences |
| Recording sources, session names and notes, tuning fields, trims, splits, sensor decisions and velocity filter settings | Display smoothing and selected map layer |
| GPS tracks and offsets, saved segments, terrain labels and custom map layers | Camera files, video links and video alignment |

For old sessions with no original recording, Sufni can transfer the existing processed data. They cannot be recalculated from missing readings. To see the same video on another supported device, [open a local copy there](https://github.com/MoridinBG/Sufni.app/wiki/GPS-and-video#link-and-play-a-video). Android does not offer session video playback.

Sync works in both directions, including deletions. If both devices edit the same record while apart, the winning revision replaces the other. Sync before editing that ride on the second device. Keep separate copies of original recordings you want to archive.

## If sync stalls

- **Locating servers** persists. Check that desktop Sufni is running, both devices can reach each other and local discovery is allowed. A guest network may isolate clients. The desktop advertises `_sstsync._tcp` and uses TCP port **5575**.
- **The PIN expired.** Start another request and use the fresh PIN from the intended desktop.
- **Sync incomplete** or a ride with missing data. Restore the connection and run **synchronize** again. Completed transfers stay in place. The next sync checks which recordings are still missing.
- **Incompatible versions.** Update both devices to compatible builds and retry.
- **Changing computers.** Choose **unpair** on the phone, then pair with the new desktop. If you unpaired while offline, check the old desktop's paired devices list and remove the old entry there.

**Return to** [the Sufni guide](https://github.com/MoridinBG/Sufni.app/wiki/Home)
