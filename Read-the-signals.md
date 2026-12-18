# Read the signals

Open a ride in **Sessions**. Start in the rows above the analysis tabs. Those rows answer **what happened, and when?** The charts below answer questions about the selected part of the ride, such as how often the fork used its last few millimetres.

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
| **Shift + drag** across the desired seconds | Select an analysis range across the rows. [Compare sections](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain) explains how to keep it. |
| Right-click inside a trace | Open the available **Analysis**, **Sync**, **Terrain** or **Trim** actions. On touch, long-press. |

**Zoom changes what you see. Selecting a range changes what Sufni calculates.** If the numbers below the traces still describe the whole ride, look for the shaded selection. A plain click on the plot can clear it.

## Read the motion sensors

An **IMU** measures acceleration and rotation. These rows depend on which sensors the DAQ recorded.

![Frame and fork vibration with a quieter interval, followed by frame pitch and roll](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/motion.png)

1. **Vibration RMS (g)** summarizes the strength of the shaking over the preceding 0.2 s after removing gravity. A taller trace means more vibration at that sensor. A frame sensor measures what reached the frame.
2. Compare the quieter section around **80 s** with the taller orange trace after **100 s**. Check travel and GPS speed alongside it. A quiet section could be smoother ground, slower riding or a pause. A flat sensor while everything else moves also deserves a check.
3. **Frame pitch/roll (deg)** shows estimated nose-up or nose-down tilt and side-to-side lean. Braking and suspension movement can pitch the bike on level ground. Use the separate **Grade** row for trail steepness.

An **air** label marks estimated airtime. Sufni looks for a short period near full extension followed by fast movement and checks the other end when available. Verify the takeoff and landing against the traces or video. A gap means readings are missing. A gap by itself says nothing about wheel position.

## Check questionable readings

![A later section of MSM with the rear against the travel limits and sharp velocity spikes](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/sensor-check.png)

1. In this later section the rear spends time right at the upper limit.
2. It then crosses much of the available range repeatedly. Compare the movement with the fork and any video.
3. The velocity row shows abrupt spikes at the same times. A large number in a summary is a reason to inspect these seconds before drawing a conclusion about damping.

If **Some readings look wrong** appears, review the sensor and affected times. **Not now** lets you inspect the ride and decide when you reopen it. **Keep** uses those readings and dismisses that finding. **Drop** excludes them and recalculates the session. **You cannot undo Drop in the app.** Missing samples such as a lost GPS fix may only have a notice.

## Change the display or the calculation

![Preferences with per-row smoothing and the processing velocity filter](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/smoothing.png)

1. **Preferences → Signals → Smoothing** changes the drawing on this device. **Off** preserves fine detail, **Light** reduces jitter, and **Strong** softens fast movements. These choices leave analysis unchanged.
2. **Processing → Velocity filter** changes the velocity calculation for the session. The default is **25 ms**. Zero disables the filter. A larger window smooths short peaks and can affect which strokes Sufni detects. Releasing the slider commits the change. Compare runs with the same window.

## Leave yourself a useful record

![Session notes with name, spring values, damper fields and ride description](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/notes.png)

1. Give the run a recognizable **Name**.
2. Enter the front and rear **Spring** settings you actually used. Put units in the notes so you can distinguish air pressure from a coil rate.
3. **HSC / LSC** mean high- and low-speed compression. **HSR / LSR** mean high- and low-speed rebound. Record the adjuster positions you used. Leave unavailable adjusters blank.
4. Add trail conditions, your click-count convention and what you felt. For example, “Run 2, same tire pressures, rebound counted out from closed. Rear felt harsh in the last three braking bumps.” Click **Save** below the notes.

These settings document the run for later comparisons. The bike model and the sensor setup determine the plotted movement.

**Next** · [Find that hit on GPS or video](https://github.com/MoridinBG/Sufni.app/wiki/GPS-and-video) · [Select a section](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain)
