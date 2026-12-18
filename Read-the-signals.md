# Read the signals

Sufni checks sensor readings during import. When you open a ride in **Sessions**, you may see a dialog titled **Some readings look wrong**. If it appears, [review the sensor warnings](https://github.com/MoridinBG/Sufni.app/wiki/Read-the-signals#check-questionable-readings) before interpreting the plots.

Start in the rows above the analysis tabs. Those rows answer **what happened, and when?** The charts below answer questions about the selected part of the ride, such as how often the fork used its last few millimetres.

The recording contains sensor counts. The traces show individual signals in useful units after calibration and processing. Even with display smoothing off, travel is converted to wheel movement and velocity is calculated from it. Use [Live](https://github.com/MoridinBG/Sufni.app/wiki/Live-telemetry) to check the latest readings. Live shows raw travel counts when it has no usable calibration.

## Follow one hit

This is six seconds of the **MSM** descent. Read straight down the rows at the same time. The blue line is the front and the green line is the rear. The two ends use their own travel limits.

![Six seconds of travel and suspension velocity, with the fork compression near 142.4 seconds marked](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/time-traces.png)

1. **Travel (mm)** starts at zero at the **top**. Moving down the chart means more compression. The horizontal axis is seconds since the start of this session.
2. Just after **142 s**, the fork extends almost to zero. The blue trace rises toward the top.
3. By about **142.4 s** the front has used roughly **120 mm**. The trace turns back upward as the fork rebounds. That trough is the deepest position in this movement.
4. **Velocity (m/s)** tells you how fast the suspension moves. Positive is compression, negative is rebound. The steep sides of a travel movement produce the speed peaks. Near the turnaround the speed passes through zero. The green pulse near 142.5 s belongs to the rear.
5. Click a source in the **legend** to isolate the other one. Click again to restore it. At least one stays visible. This changes the display and keeps the axis scale, so you can compare timing.

A point at 100 mm can be a short movement from 90 to 100 mm or a long movement from 10 to 100 mm. The ending position is identical. The [stroke length chart](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis#strokes) distinguishes them.

## Move around the recording

| Action | Result |
| --- | --- |
| Move the pointer across a row | See the linked cursor and values at that instant. Follow it into the map or synced video. |
| Scroll the wheel over the plot | Zoom time around the pointer. Hold **Alt** for finer zoom. Drag to pan. |
| Scroll over the margin, or use **Ctrl + wheel** in the signal rows | Scroll through the rows without changing the time scale. |
| Double-click a plot | Enlarge it while keeping the current view. |
| **Shift + drag** across the desired seconds | Select an analysis range across the rows. [Save it as a segment](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#save-and-reopen-a-segment) to return to it later. |
| Right-click inside a trace | Open the available **Analysis**, **Sync**, **Terrain** or **Trim** actions. On touch, long-press. |
| Right-click inside a shaded range | Choose **Analysis → Save current selection** or open **Terrain** to [label roughness and steepness](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#label-roughness-and-steepness). |

**Zoom changes what you see. Selecting a range changes what Sufni calculates.** If the numbers below the traces still describe the whole ride, look for the shaded selection. A plain click on the plot can clear it.

Use **Trim** to save a new start or end for the session. The original recording stays intact. [See which part each command keeps and what you can undo](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#trim-or-split-a-session).

## Read the motion sensors

An **IMU** measures acceleration and rotation. These rows depend on which sensors the DAQ recorded.

![Frame and fork vibration with a quieter interval, followed by frame pitch and roll](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/motion.png)

1. **Vibration RMS (g)** summarizes the strength of the shaking over the preceding 0.2 s after removing gravity. A taller trace means more vibration at that sensor. A frame sensor measures what reached the frame.
2. Compare the quieter section around **80 s** with the taller orange trace after **100 s**. Check travel and GPS speed alongside it. A quiet section could be smoother ground, slower riding or a pause. A flat sensor while everything else moves also deserves a check.
3. **Frame pitch/roll (deg)** shows estimated nose-up or nose-down tilt and side-to-side lean. Braking and suspension movement can pitch the bike on level ground. Use the separate **Grade** row for trail steepness.

An **air** label marks estimated airtime. Sufni looks for a short period near full extension followed by fast movement and checks the other end when available. Verify the takeoff and landing against the traces or video. A gap means readings are missing. A gap by itself says nothing about wheel position.

## Check questionable readings

During import, Sufni checks each session for signs of a sensor problem. For example, a travel sensor might report values outside its calibrated range or stay frozen while the other end of the bike moves.

When you open a flagged session, the **Some readings look wrong** dialog lists the affected sensors, what Sufni detected and when it happened. Here’s what Sufni found on the **MSM** descent.

![Some readings look wrong on the MSM ride, showing shock travel and fork IMU warnings and the Not now, Keep and Drop controls](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/sensor-findings.png)

1. **Shock travel** went out of range for a total of **2 min 44 s** across several intervals between **2:50** and **5:50**. It also froze for four seconds at **3:19**. Hover over the description to see the individual intervals.
2. **Fork IMU** read zero for the whole ride. This warning concerns the motion sensor. The fork travel sensor still recorded movement.
3. **Not now** lets you inspect the plots with the readings still included. Close and reopen the session to decide later.
4. **Keep** includes the readings in that row in the analysis. Sufni won’t ask about them again.
5. **Drop** excludes that sensor’s readings for all the intervals listed in the row and recalculates the session. **You cannot undo Drop in the app.**

Missing data, such as a lost GPS fix, appears as a notice without **Drop** or **Keep**. There are no readings to exclude during that gap.

### What the plots look like before you drop readings

The first shock warning starts at **2:50** in the dialog. That’s **170 s** on the plots. Here are the next few seconds with the questionable readings still included.

![Rear travel stuck at zero and then jumping across the travel range, with corresponding spikes in velocity](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/sensor-check.png)

1. From about **173 to 175 s**, the green rear **Travel** trace stays at **0 mm** along the top of the plot while the blue fork trace keeps moving.
2. Around **175 s**, the rear trace begins jumping between full extension and nearly full compression.
3. **Velocity** shows sharp spikes at the same times. Sufni calculates speed from changes in travel, so a sudden jump in the sensor reading can look like an exceptionally fast stroke.

Compare the flagged times with the other sensors and any video. If those jumps came from the sensor, leaving them in can distort the stroke counts and damping charts. After **Drop**, the affected travel trace has gaps where Sufni excluded the readings.

## Change the display or the calculation

In **Preferences**, choose **Smoothing** to make a trace easier to read. **Velocity filter** changes the numbers Sufni uses for analysis.

![Preferences with per-row smoothing and the processing velocity filter](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/smoothing.png)

1. **Signals → Smoothing** is visual only. **Off**, **Light** and **Strong** control how much detail you see in each row on this device. A peak may look smaller with **Strong**, but its value in the analysis stays the same.
2. **Processing → Velocity filter** sets how much time around each travel reading Sufni uses to estimate suspension velocity. Releasing the slider saves the setting for this session and recalculates the analysis. The original recording stays intact.

### How the velocity filter works

Suspension velocity is how quickly travel changes. Even a tiny change in position can look like a high speed if it happens between two closely spaced samples. The filter fits a smooth curve through nearby travel readings and uses its slope to estimate velocity at each instant.

- **0 ms (No filter)** uses the change between neighboring readings directly. Small fluctuations in the sensor signal are more apparent.
- **25 ms** is the default. Sufni converts the time window to an odd number of samples so the reading being evaluated sits in the middle. At this ride’s recording rate of 240 Hz, that gives seven samples.
- **A wider window** reduces rapid fluctuations but can also soften real, short impacts. Closely spaced movements may merge into a single stroke.

Sufni uses changes in the sign of velocity to find where compression ends and rebound begins. Changing the filter can therefore change the number of strokes, their peak speeds, the damping percentages and the suggestions in **Insights**.

### Same ride, different results

Here’s the same **100–160 s** section of MSM recalculated with four filter settings. **Comp 95th** in [Insights](https://github.com/MoridinBG/Sufni.app/wiki/Insights-and-bike-response) is the speed at or below which 95% of the fork’s compression peaks fall.

| Velocity filter | Fork compressions detected | Fork Comp 95th |
| --- | ---: | ---: |
| No filter | 448 | 3,681 mm/s |
| 25 ms | 448 | 3,571 mm/s |
| 50 ms | 431 | 3,233 mm/s |
| 100 ms | 361 | 2,149 mm/s |

The fork made the same movements in every row. At 50 ms, Sufni counted 17 fewer compressions than at 25 ms. **Use the same velocity filter when comparing runs** so a processing change doesn’t look like a change in suspension behavior.

## Leave yourself a useful record

![Session notes with name, spring values, damper fields and ride description](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/notes.png)

1. Give the run a recognizable **Name**.
2. Enter the front and rear **Spring** settings you actually used. Put units in the notes so you can distinguish air pressure from a coil rate.
3. **HSC / LSC** mean high- and low-speed compression. **HSR / LSR** mean high- and low-speed rebound. Record the adjuster positions you used. Leave unavailable adjusters blank.
4. Add trail conditions, your click-count convention and what you felt. For example, “Run 2, same tire pressures, rebound counted out from closed. Rear felt harsh in the last three braking bumps.” Click **Save** below the notes.

These settings document the run for later comparisons. The bike model and the sensor setup determine the plotted movement.

**Next** · [Find that hit on GPS or video](https://github.com/MoridinBG/Sufni.app/wiki/GPS-and-video) · [Select a section](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain)
