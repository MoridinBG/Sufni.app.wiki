# GPS and video

Use GPS to find a place and video to find a moment. Both work best when the clocks on the DAQ, GPS recorder and camera agreed before the ride. **Import the suspension recording first.** Sufni uses overlapping recording times to associate files with sessions.

## Find the right button

The desktop has two similar map icons with different jobs. These are the controls beside the session search box and at the bottom of the navigation rail.

![Two groups of desktop controls with GPX import, automatic GPS alignment and Open video marked](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/gps-buttons.png)

1. The **lower map** imports GPX files.
2. The **map beside the Sessions search box** aligns the GPS of the sessions currently shown. It can change multiple rides.
3. The **video camera** opens a local clip.

## Add a GPS track

A DAQ recording that contains usable GPS fixes can already show a map. To use a watch, cycling computer or phone track, export a **GPX 1.1 track with timestamped points**. A route without recorded times cannot tell Sufni where you were at 142 seconds.

1. Click the lower map button and choose the GPX file. Check the import message. An identical track is skipped.
2. Open the session again. Sufni uses the track with the **longest time overlap** with the aligned session. One ride-long file can cover several sessions. A fuller track can replace the one you were seeing.
3. Hover over the time traces or zoom into a section to follow it on the map. A missing map calls for a clock and overlap check before you try alignment.

![The MSM track alone on a plain background, showing the finish, path and layer and coloring selectors](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/map.png)

1. The red dot marks the end. The start marker is green.
2. The line traces the recorded route. This picture omits background tiles to make the path easier to see.
3. The first selector chooses the map layer. Your available layers can differ.
4. Where terrain is available, change **Plain** to **Roughness** or **Grade** to see how the trail changes along the route.

![GPS speed in kilometres per hour and elevation in metres with an isolated speed peak and descent marked](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/gps.png)

1. **GPS speed (km/h)** measures movement along the trail. Compare it with **Velocity (m/s)**, which measures suspension movement. Rough ground can move the fork quickly even at a low riding speed.
2. An isolated speed spike near 270 s warrants a check against nearby fixes, the map and the video. A single GPS sample may be a poor timing reference.
3. **Elevation (m)** shows the height profile over the ride. Use a sustained descent or a distinctive turn to find the right part of a long recording.

## Align the GPS clock

If Sufni finds a reliable difference between GPS turns and the frame gyroscope, **GPS time offset** offers **Apply** or **Not now**. Check the result at several corners. For a batch, first limit the **Sessions** list by date or search. Click **Align GPS of the shown sessions**, review the count and confirm. Rides without a reliable match are reported separately.

For manual alignment, find a sharp turn or stop that you can identify independently in GPS and the bike signals.

1. Right-click a signal plot at the time the event appears in the GPS data. Choose **Sync → Mark GPS event**.
2. Find the same event in the telemetry. Right-click at its time and choose **Sync > Mark telemetry event**. While waiting for the second mark, Sufni shows the follow-up actions directly. **Sync > Cancel** abandons the first mark.
3. Check another location. Sufni shifts the GPS clock for the ride. The change syncs to your other devices and leaves video timing alone.

## Link and play a video

1. Put the original local **MP4**, **M4V** or **MOV** file where you plan to keep it. The file needs a readable recording time and duration in its movie header.
2. Click the **camera** and choose the file. Check how many sessions Sufni linked. A clip that covers several sessions can appear in all of them. A session can also have several clips.
3. Open the matching session. Hover over the picture to reveal **Play/Pause** and the chain-shaped **Sync with telemetry** button. Enable sync, pause and move the pointer over a signal plot to find a specific frame.
4. To play along the timeline, keep the pointer over a plot with its cursor visible and press **Space**. The playing clip drives the cursor and the view follows it. Press **Space** there again to stop. If a text box has focus, move focus out of it first.

## Correct a camera offset

Pick something visible and brief, such as the deepest fork compression on a distinctive landing. Use the **same phase** of the movement in both sources. First tire contact and deepest compression can be several frames apart.

![Example of two time references on one fork trace, with a hypothetical video event at 142.1 seconds and the matching trough at 142.4 seconds](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/alignment.png)

1. Suppose the paused video shows that compression when the plot cursor reads **142.1 s**. Right-click the **signal plot** at that time and choose **Sync → Mark video event**. This first time is illustrative.
2. The blue travel trough is near **142.4 s**. Right-click there and choose **Sync > Mark telemetry event**. Sufni adds the first time minus the second time to this clip's offset, here **−0.3 s**.

Scrub across the movement again. Check a second event near the end. If the error grows through the file, the two clocks may be drifting. Two marks apply a constant shift. Finish or cancel one alignment before starting another.

| What went wrong | Check |
| --- | --- |
| No matching session | Check the actual recording date, clock and movie metadata. An exported edit may carry the export time. An offset can only be adjusted after a match. |
| Sufni asks you to sync | A matching session's original recording is missing on this device. Complete sync, then open the video again. |
| A dim video icon or no picture | Restore the file at the linked location, or open the file from its new location. Sufni stores a local link. Video files, links and camera offsets stay on this device. |
| The wrong clip is showing | Move the cursor into the intended clip. Sufni chooses the nearest available clip, preferring the most recently added in a tie. Reopening the same file at the same path keeps its alignment. |

**Next** · [Select and compare a section](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain)
