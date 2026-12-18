# Sections and terrain

A whole ride mixes stops, climbs, jumps and braking bumps. Pick a stretch that answers one question. For example, “Does the rear recover between the repeated hits on this descent?” Make the same selection when comparing two settings.

[Save a segment](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#save-and-reopen-a-segment) to find the same part of a recording again. [Label roughness and steepness](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#label-roughness-and-steepness) to tell Sufni how to classify the ground. You can do either or both on the same stretch.

## Select a time range

![The visible window spans 90 to 170 seconds while the shaded analysis range runs from 100 to 160 seconds](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/selection.png)

1. Hold **Shift** and press the left mouse button at the start of the section, here **100 s**.
2. Drag to **160 s** and release. Alternatively, right-click at the first time and choose **Analysis → Start here**. Right-click at the second time and choose **Analysis > End here**. On a touch screen, long-press for the menu.
3. Check that the **shaded region** crosses the signal rows. The window shows 80 seconds, while the selection covers 60. Right-click and choose **Zoom selection** to frame the selected interval. **Analysis → Clear** returns to the full time range. While placing the second boundary, **Analysis > Cancel** abandons the first.
4. **Segments** at the top right opens the saved ranges and terrain labels for this ride.

A range must last at least 0.1 s. Use a longer stretch with several similar events for comparisons. Sufni assigns a stroke to a selection by the time the stroke starts. Moving a boundary across that start can change a count even if most of the movement stays visible.

## Save and reopen a segment

Suppose you want to revisit the same minute after changing your rebound settings. In this example, the ride is **Pine descent** and the section is **Rock garden**, from **100 to 160 s**.

Select the minute, then **right-click inside the shaded range** on **Travel** and choose **Analysis → Save current selection**. On touch, long-press inside the shading. Clicking outside it hides the save command.

![Save segment dialog with Rock garden entered and the Save button marked](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/save-segment.png)

1. Keep the suggested name or type a name you’ll recognize. Each name must be unique within that recording.
2. Choose **Save**. Sufni remembers the start and end times. The full ride stays intact. Saving works without GPS or a Strava connection.

Open the ride again and choose **Segments** above the plots.

![Segments panel showing the selected Rock garden segment, Rename and Delete controls and terrain labels for a shorter stretch](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/saved-segments.png)

1. Click **Rock garden** under **Saved Segments** to restore the shaded minute. The blue bar marks the current selection. Click the selected row again to clear the range and keep the segment.
2. Use the **pencil** to rename it. To change the boundaries, select the new range and save it under a new name.
3. Use the **trash can** and confirm to delete the saved segment. The ride and its terrain labels stay intact.
4. **Roughness Labels** and **Steepness Labels** also work as shortcuts. Here either label selects just **112–132 s** inside the longer segment.

**Why do the charts cover less than a minute?** A segment remembers times. Your [terrain filter](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#narrow-the-range-by-terrain) still determines which parts count. To find the same trail on another recording, recall the segment and use [Match](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#compare-runs-on-the-same-trail).

**Missing after a trim or split?** A session shows only segments and labels that fit entirely inside it. A trim that cuts through the segment hides it. Restoring the range with **Undo trim** brings it back.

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

## Label roughness and steepness

Use labels when you know the trail well enough to correct Sufni’s grading. Pick a stretch with consistent ground. If a smooth approach leads into rocks, select just the rocks. You can label a selection without saving a segment first.

In the **Pine descent** example, select **112–132 s**. Right-click or long-press **inside the shading** on **Travel**. Choose **Terrain → Label roughness** or **Terrain → Label steepness**. The two dialogs are shown side by side below.

![Label roughness with Rough selected and Label steepness with Steep descent selected, each with a Label button](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/terrain-labels.png)

1. **Label roughness** describes the surface. For flat or downhill ground, choose **Smooth**, **Calm**, **Medium**, **Rough** or **Very rough**. Uphill, use **Smooth climb** or **Technical climb**.
2. **Label steepness** describes the slope. A smooth trail can still be a **Steep descent**. If Sufni has mistaken a climb for a descent, correct steepness first so the climb roughness classes apply.
3. Choose **Label**. Repeat for the other property if needed. Roughness and steepness can overlap. Two labels of the same kind cannot overlap.

**No Terrain menu?** Check that the selection is complete and the ride’s terrain strip has loaded. A saved segment needs only the recording. Terrain classification also needs a matching track with moving data. If Sufni says the recording source is missing, [sync the ride](https://github.com/MoridinBG/Sufni.app/wiki/Mobile-sync) and try again.

### What changes on the plots?

![Terrain strip from 90 to 165 seconds, with a steepness and a roughness label from 112 to 132 seconds and more rough terrain beyond the labels](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/labelled-terrain.png)

1. The **Steepness labels** lane shows your choice above **Grade**. Sufni uses **Steep descent** for this stretch. The measured slope in degrees and the grade bands on other hills stay unchanged.
2. The **Roughness labels** lane shows the part you marked **Rough**. The **Roughness** lane below shows the classes Sufni uses for analysis.
3. At **140 s**, the label has ended but the ground still reads **Rough**. Sufni classified that part automatically. Select **Rough** in the legend to include both stretches. Add **Steep descent** to isolate the part that meets both conditions.

### How roughness labels change the scale

One short label can correct the selected stretch. With enough labelled distance, Sufni uses your examples to grade **other rides on the same setup** too. If you call a section **Rough** that Sufni rated **Medium**, similar vibration levels elsewhere may now count as **Rough**.

- **Flat and downhill ground.** Each sensor needs **100 m** of usable labelled ground in total. Two stretches of 60 m and 40 m can qualify together. Sufni then sets that sensor’s scale from your examples. Each stretch gets one vote, regardless of length.
- **Climbs.** The frame sensor needs **100 m of Smooth climb and 100 m of Technical climb** to set the dividing line between them.
- **Distance.** Stops, gaps and readings that exceed the sensor’s range can leave you with fewer usable metres than the selection covers. Check the totals on the saved setup.

Once your examples set the scale, adding unlabelled rides leaves it in place. If deleting a label takes you below the threshold, Sufni falls back to the usual ride data when there’s enough of it.

### Review or correct labels

Open **Segments** for the current ride, or open the saved setup under **Setups** to see labels across its rides. Scroll to **Roughness Labels** and **Steepness Labels**.

![Saved setup showing 120 metres of frame labels, two Reads as comparisons and controls to open the ride, change a class or delete a label](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/setup-labels.png)

1. **Frame** shows that Sufni now compares terrain with **120 m** you labelled. Before reaching the threshold, this area shows your progress for each sensor.
2. **Reads as Medium** means the stretch would read **Medium** if Sufni left this label out of the scale. Your **Rough** label still applies.
3. **Reads as Descent (7°)** shows the measured average. **Steep descent** starts at **10°**, so the reading is 3° below that band. Yellow flags a difference of more than **2°** outside a grade band or more than **one class step** outside a roughness class. Check the selection before changing the label.
4. **Open ride** takes you to the recording. Choose the label under **Segments** to inspect its exact range.
5. Use the **pencil** to change the class or the **trash can** to delete the label. To move a boundary, delete the old label and label the corrected selection. Changes take effect independently of the setup’s **Save** button.

## Compare runs on the same trail

1. Open a ride with GPS and select a distinct part of the track. Include enough of the approach and exit to tell similar corners apart. The selection needs at least two track points.
2. Click **Match** at the upper left of the signals. Sufni looks for the same path in other sessions. Check the map and the matched time before trusting a comparison. Use **Previous matches** or **Next matches** when there are more results.
3. Use **Compare analysis** on a matched row to compare travel, velocity and the recorded settings. The other run is aligned to the current run's progress along the track, so the same corner can line up even if you reached it sooner. Use the reported times for speed comparisons. To finish, choose **Clear comparison** on the analysis banner.
4. Compare the entries into the section as well. If the second run is substantially faster, a harder hit may be due to speed. A trail average needs at least three runs.

A matched run takes over the analysis scope. Changing the time selection clears the matches. If you have connected your own Strava API app, **Segments → Strava Segments** also offers efforts from the overlapping activity.

**Next** · [Read Spring rate, Strokes and Damping for this minute](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis)
