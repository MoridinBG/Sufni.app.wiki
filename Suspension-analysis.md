# Suspension analysis

The examples use the **same 60 seconds of MSM**, from 100 to 160 s, with **Descents** selected. The scope reads **402 m**. The fork is on the left and the rear is on the right. [Set the range](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain) before comparing numbers. Hover over bars for exact values.

| Question | Chart | What counts |
| --- | --- | --- |
| Where in its travel did the bike spend time? | **Spring rate** | Travel samples |
| How far or how fast was each movement? | **Strokes** | Individual compressions or rebounds |
| How much time was spent moving quickly? | **Damping → Sample-averaged** | Samples in detected strokes |
| How many events reached those speeds? | **Damping → Stroke-peak average** | One peak per stroke |

## Spring rate

This tab shows how the suspension used its available travel. It cannot directly measure a spring constant. Compare similar sections and loads before interpreting a change in the distribution.

![Active suspension travel distributions and frequency plots for the selected 402 metres](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/spring.png)

1. **Active suspension** uses samples in detected compression and rebound strokes. Start here to examine the parts where the suspension worked.
2. A horizontal bar shows the percentage of included time spent in a band of axle positions. Zero is at the top. A long bar near the top means the suspension often rode high. A broad distribution covers more of the stroke.
3. The average line on the front reads **48.5 mm (30.3%)**. Percentages use the maximum for that end. In this example the rear averaged **86.5 mm (50.7%)**. It spent the moving strokes deeper in its range.
4. Read the maximum and bottom-out count together. The fork reached **153.2 mm (95.6%)** with **zero** stroke bottom-outs. The rear reached **170.5 mm (100%)** with **four**. Sufni counts entries into the last 3 mm of travel. That is a proximity test. Confirm the motion in the trace before treating it as a physical impact.
5. **Travel frequencies** show how much repeated motion occurs at each frequency. A peak at 2 Hz corresponds to a cycle about every half second. Check the horizontal scale on each plot. A peak can come from repeated trail features or rider movement. Only continuous selected stretches lasting at least two seconds contribute.

### Switch to Dynamic sag

![The same section in Dynamic sag mode showing the front average and rear bottom-out regions](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/sag.png)

1. **Dynamic sag** includes every selected travel sample, including quiet parts that do not form strokes. It describes ride height during this section. Measure stationary rider sag separately.
2. The front average moves to **47.1 mm (29.4%)**. The bike has not changed. Including the quieter samples changed the average.
3. The rear now shows **two bottom-out regions**. This mode counts continuous runs near full travel. Active suspension counts within individual strokes, so a compression and its following rebound can both include the same deep excursion. Four stroke counts and two regions can describe the same riding.

## Strokes

Sufni separates motion where velocity changes sign. A compression must gain at least 5 mm of travel and a rebound must release at least 5 mm. Small oscillations can appear in the time trace without becoming separate strokes.

![Compression and rebound distributions by length and peak speed with counts for deep compressions](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/strokes.png)

1. **Compression stroke length** measures how far the wheel moved during one compression. Moving from 70 to 90 mm counts as a 20 mm stroke.
2. **Compression stroke speed** uses the peak speed during that stroke. The percentage is the share of compression strokes in each bin. A brief sharp hit can be fast but short.
3. **Rebound stroke length** shows how much travel the wheel released before it compressed again. Look back at the timeline to see whether it recovered between successive hits.
4. **Rebound stroke speed** shows peak speed as a positive magnitude. The rebound sign is already implied by the chart title. The speed axis is in **mm/s**. A pulse of −1.5 m/s in the signal row appears around 1,500 mm/s here.
5. **Deep-travel strokes** count compressions that reach at least **75%** of that end's travel. The horizontal axis is the deepest position reached. These bars show **counts**. A small additional movement near full travel can contribute.

Click a stroke histogram bar to highlight matching events on **Travel**. Use **Show analysis selection** on another signal row to see the same spans there. Look for clusters of events and inspect what happened before and after each one. The order of hits disappears in a histogram.

## Damping

“High speed” here refers to **suspension movement**. Fast riding and fast wheel movement are separate quantities. The app estimates wheel speed from travel. The plots do not measure damper force.

![Sample-averaged damping chart showing the travel colors, rebound and compression bars and the zone divider](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/damping.png)

1. **Sample-averaged** gives each included sample a vote. Wider bars mean more time at that speed. A long slow movement contributes more samples than a very brief impact.
2. **Travel (%)** is the color key. Cool colors represent positions near extension and warm colors represent deep travel. Read across one bar to see where in the travel that speed occurred.
3. The upper half is **rebound**, with negative velocities. More negative means faster extension.
4. The lower half is **compression**, with positive velocities. The red dashed curve is a normal distribution for reference. It is not a target shape. The zero line separates the directions.
5. The **Zone %** column divides rebound and compression into low- and high-speed portions. Read **HSR**, **LSR**, **LSC** and **HSC** as percentages of the total included samples for that end. The handles mark the two speed cutoffs.

The initial cutoffs are **200 mm/s**. They are separate for compression and rebound at each end. A speed exactly at the cutoff counts as high speed. Drag a handle to preview a different threshold and release to save it to the bike. This also changes how Balance groups speeds. The physical adjusters and the settings written in Notes stay unchanged.

### Count events instead of time

![Stroke-peak average for the same section with the strokes axis and front high-speed compression share](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/peaks.png)

1. **Stroke-peak average** gives each stroke one vote at its peak speed. The color uses that stroke's maximum travel. The peak speed and deepest position can occur at different times.
2. The horizontal axis now reads **Strokes (%)**. The middle often empties because a fast stroke includes slow samples near its ends, but only its fastest sample determines its speed bin.
3. In the front chart **HSC** rises from **14.54%** of the samples to **34.59%** of the strokes. Many strokes crossed the high-speed threshold briefly. Neither measurement contradicts the other.

The labelled averages follow the mode. **95%** refers to the 95th percentile of the stroke peaks in each direction. About one stroke in twenty is faster in magnitude. A maximum far beyond the 95th percentile warrants a look at the individual event. Zoom out if a label lies outside the visible velocity range.

**Next** · [Relate velocity to position and compare front with rear](https://github.com/MoridinBG/Sufni.app/wiki/Position-and-balance)
