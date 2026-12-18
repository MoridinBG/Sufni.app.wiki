# Sections and terrain

A whole ride mixes stops, climbs, jumps and braking bumps. Pick a stretch that answers one question. For example, “Does the rear recover between the repeated hits on this descent?” Make the same selection when comparing two settings.

## Select a time range

![The visible window spans 90 to 170 seconds while the shaded analysis range runs from 100 to 160 seconds](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/selection.png)

1. Hold **Shift** and press the left mouse button at the start of the section, here **100 s**.
2. Drag to **160 s** and release. Alternatively, right-click at the first time and choose **Analysis → Start here**. Right-click at the second time and choose **Analysis > End here**. On a touch screen, long-press for the menu.
3. Check that the **shaded region** crosses the signal rows. The window shows 80 seconds, while the selection covers 60. Right-click and choose **Zoom selection** to frame the selected interval. **Analysis → Clear** returns to the full time range. While placing the second boundary, **Analysis > Cancel** abandons the first.
4. To keep it, right-click and choose **Analysis → Save current selection**, then give it a unique name for this recording. Use **Segments → Saved Segments** to recall, rename or delete it later.

A range must last at least 0.1 s. Use a longer stretch with several similar events for comparisons. Sufni assigns a stroke to a selection by the time the stroke starts. Moving a boundary across that start can change a count even if most of the movement stays visible.

## Trim or split a session

**Trimming and splitting are non-destructive.** Sufni keeps the original recording intact. A trim saves a new start or end for the current session. When you reopen it, the plots and analysis cover the part you kept.

Right-click a signal where you want to make the cut and open **Trim**. On a touch screen, long-press. Sufni uses the point you clicked, even if a range is shaded.

| Command | What happens if you click at 100 s on the MSM ride above |
| --- | --- |
| **Trim from beginning** | The session starts at the clicked point. The clock restarts at **0 s**, so the original **160 s** mark now reads **60 s**. |
| **Trim until end** | The session keeps the first 100 seconds and ends at the clicked point. |
| **Split here** | The current session becomes **MSM (1)**, covering the first 100 seconds. Sufni creates **MSM (2)** for the rest. Both use the same recording. |

**Trim → Undo trim** restores the previous start and end times. If you trim both ends, you can undo only the second cut. After **Split here**, you can’t undo the split or any trim you made before it.

To revisit the shaded **100–160 s** section while keeping the full ride in the same session, choose **Analysis → Save current selection**.

## Narrow the range by terrain

The terrain controls appear when Sufni has enough track and sensor data. The example below shows the whole ride to give the selected minute some context.

![The MSM terrain strip with its source, scope, grade and roughness lanes, class legend, roughness and grade plots](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/terrain.png)

1. **Terrain · Frame** identifies the main source of this classification. Frame vibration includes the effect of the suspension. A fork or rear axle sensor gives a different view of trail input.
2. The **scope** dropdown controls which parts count. **Descents** includes moving non-climb sections, **Climbs** includes climb sections, and **All** includes both. With a terrain profile, stopped time is excluded even in **All**. The default is **Descents** when grade is available, otherwise **All**.
3. Read the upper grade lane and lower roughness lane at the same time. A steep stretch can be smooth. A flat stretch can be rough.
4. Use the class legend to narrow the scope, for example to rough sections of the descent. The analysis uses the times that meet both the terrain filter and your selected time range. Check the distance beside the scope. Choose **Default scope** in the dropdown to reset the filter.
5. **Roughness (g at 7 m/s)** estimates vibration at a common speed to reduce the effect of riding faster. Its shaded classes reflect the usual levels for this setup. **Very rough** on one setup need not mean the same measured acceleration on another.
6. **Grade (° downhill)** is positive on descents. The trace shows short windows and the colored bands group similar windows. The separate **Pedal bob** row shows rear movement at the pedalling rhythm when Sufni detects it.

The usual roughness scale for a sensor needs at least **three rides and 5 km** of contributing data for the setup, unless anchored by labels. Grade needs frame motion data, elevation at the ends and at least **800 m** of moving distance. A short test can have useful suspension traces without either classification.

To teach the app about a stretch you know, select it and use **Terrain → Label roughness** or **Label steepness**. Review labels under **Segments** or on the saved setup. A roughness label affects that stretch and can help establish the setup's scale. Labels are optional.

## Compare runs on the same trail

1. Open a ride with GPS and select a distinct part of the track. Include enough of the approach and exit to tell similar corners apart. The selection needs at least two track points.
2. Click **Match** at the upper left of the signals. Sufni looks for the same path in other sessions. Check the map and the matched time before trusting a comparison. Use **Previous matches** or **Next matches** when there are more results.
3. Use **Compare analysis** on a matched row to compare travel, velocity and the recorded settings. The other run is aligned to the current run's progress along the track, so the same corner can line up even if you reached it sooner. Use the reported times for speed comparisons. To finish, choose **Clear comparison** on the analysis banner.
4. Compare the entries into the section as well. If the second run is substantially faster, a harder hit may be due to speed. A trail average needs at least three runs.

A matched run takes over the analysis scope. Changing the time selection clears the matches. If you have connected your own Strava API app, **Segments → Strava Segments** also offers efforts from the overlapping activity.

**Next** · [Read Spring rate, Strokes and Damping for this minute](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis)
