# Suspension analysis

The examples use the **same 60 seconds of MSM**, from 100 to 160 s, with **Descents** selected. The scope reads **402 m**. The fork is on the left and the rear is on the right. [Set the range](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain) before comparing numbers. Hover over bars for exact values.

| Question | Chart | What counts |
| --- | --- | --- |
| Where in its travel did the bike spend time? | **Spring rate** | Travel samples |
| How far or how fast was each movement? | **Strokes** | Individual compressions or rebounds |
| How much time was spent moving quickly? | **Damping → Sample-averaged** | Samples in detected strokes |
| How many events reached those speeds? | **Damping → Stroke-peak average** | One peak per stroke |

## Start with what you felt

“The fork felt harsh through the rocks.” **Did the first hit sting, did each bump feel worse, or did the bars kick back afterward?** Find the sequence on [Travel and Velocity](https://github.com/MoridinBG/Sufni.app/wiki/Read-the-signals#follow-one-hit). How far did the fork compress on each hit? How much did it recover between them?

On a faster run, the same bumps arrive closer together. Change one setting, [repeat the same line](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#compare-runs-on-the-same-trail) at a similar speed and [note how the bike felt](https://github.com/MoridinBG/Sufni.app/wiki/Read-the-signals#leave-yourself-a-useful-record). If your hands felt better and you have a frame sensor, did [frame vibration](https://github.com/MoridinBG/Sufni.app/wiki/Insights-and-bike-response#compare-with-your-usual-response) fall too?

## Spring rate

This tab shows how the suspension used its available travel. It cannot directly measure a spring constant. Compare similar sections and loads before interpreting a change in the distribution.

![Active suspension travel distributions and frequency plots for the selected 402 metres](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/spring.png)

1. **Active suspension** uses samples in detected compression and rebound strokes. Start here to examine the parts where the suspension worked.
2. A horizontal bar shows the percentage of included time spent in a band of axle positions. Zero is at the top. A long bar near the top means the suspension often rode high. A broad distribution covers more of the stroke.
3. The average line on the front reads **48.5 mm (30.3%)**. Percentages use the maximum for that end. In this example the rear averaged **86.5 mm (50.7%)**. It spent the moving strokes deeper in its range.
4. Read the maximum and bottom-out count together. The fork reached **153.2 mm (95.6%)** with **zero** stroke bottom-outs. The rear reached **170.5 mm (100%)** with **four**. Sufni counts entries into the last 3 mm of travel. That is a proximity test. Confirm the motion in the trace before treating it as a physical impact.
5. **Travel frequencies** show how much repeated motion occurs at each frequency. A peak at 2 Hz corresponds to a cycle about every half second. Check the horizontal scale on each plot. A peak can come from repeated trail features or rider movement. Only continuous selected stretches lasting at least two seconds contribute.

**Should I aim for 100% travel?** At 95.6%, the fork had a little travel in reserve. An occasional big landing can use it all. If ordinary hits repeatedly end in a thud, click the rightmost bars in [Deep-travel strokes](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis#strokes) and inspect those moments on **Travel**.

**Air pressure or a volume spacer?** More air pressure generally makes the bike ride higher. If sag and ride height feel right but big hits still bottom out hard, a volume spacer in a compatible air spring adds resistance mainly near the end of travel.

### Switch to Dynamic sag

![The same section in Dynamic sag mode showing the front average and rear bottom-out regions](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/sag.png)

1. **Dynamic sag** includes every selected travel sample, including quiet parts that do not form strokes. It describes ride height during this section. Measure stationary rider sag separately.
2. The front average moves to **47.1 mm (29.4%)**. The bike has not changed. Including the quieter samples changed the average.
3. The rear now shows **two bottom-out regions**. This mode counts continuous runs near full travel. Active suspension counts within individual strokes, so a compression and its following rebound can both include the same deep excursion. Four stroke counts and two regions can describe the same riding.

**Should the percentages match?** They can differ. Here the fork averaged **29.4%** and the rear **50.3%**. When the rear sits lower relative to the front, the head angle slackens. That can feel stable on steep ground but make the front harder to load in flatter turns. Compare those sections separately.

## Strokes

Sufni separates motion where velocity changes sign. A compression must gain at least 5 mm of travel and a rebound must release at least 5 mm. Small oscillations can appear in the time trace without becoming separate strokes.

![Compression and rebound distributions by length and peak speed with counts for deep compressions](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/strokes.png)

1. **Compression stroke length** measures how far the wheel moved during one compression. Moving from 70 to 90 mm counts as a 20 mm stroke.
2. **Compression stroke speed** uses the peak speed during that stroke. The percentage is the share of compression strokes in each bin.
3. **Rebound stroke length** shows how much travel the wheel released before it compressed again. Look back at the timeline to see whether it recovered between successive hits.
4. **Rebound stroke speed** shows peak speed as a positive magnitude. The rebound sign is already implied by the chart title. The speed axis is in **mm/s**. A pulse of −1.5 m/s in the signal row appears around 1,500 mm/s here.
5. **Deep-travel strokes** count compressions that reach at least **75%** of that end's travel. The horizontal axis is the deepest position reached. These bars show **counts**. A small additional movement near full travel can contribute.

Click a histogram bar to highlight matching events on **Travel**. Use **Show analysis selection** on another signal row to see the same spans there. The timeline restores the order of hits that a histogram loses.

**Can a small bump produce a fast stroke?** A sharp rock can move the wheel a short distance very quickly. A smooth landing can use more travel at a lower peak speed. Click a high-speed bar and check how far the wheel moved.

**Why do the last few hits feel worse?** If each compression starts deeper on **Travel**, the suspension may be *packing down*. It hasn’t extended far enough between bumps. Less rebound damping lets it recover faster, but too little can make the bike kick back.

## Damping

**Compression damping** resists the suspension as it compresses. **Rebound damping** slows its return. “High speed” refers to suspension movement, which can be fast even at walking pace. Sufni estimates wheel speed from travel. The plots do not measure damper force.

![Sample-averaged damping chart showing the travel colors, rebound and compression bars and the zone divider](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/damping.png)

1. **Sample-averaged** gives each included sample a vote. Wider bars mean more time at that speed. A long slow movement contributes more samples than a very brief impact.
2. **Travel (%)** is the color key. Cool colors represent positions near extension and warm colors represent deep travel. Read across one bar to see where in the travel that speed occurred.
3. The upper half is **rebound**, with negative velocities. More negative means faster extension.
4. The lower half is **compression**, with positive velocities. The red dashed curve is a normal distribution for reference. It is not a target shape. The zero line separates the directions.
5. **Zone %** shows high- and low-speed rebound (**HSR**, **LSR**) and low- and high-speed compression (**LSC**, **HSC**). Each is a percentage of all included samples for that end. The handles mark the two speed cutoffs.

The initial cutoffs are **200 mm/s**. They are separate for compression and rebound at each end. A speed exactly at the cutoff counts as high speed. Drag a handle to preview a different threshold and release to save it to the bike. This also changes how Balance groups speeds. The physical adjusters and the settings written in Notes stay unchanged.

### When might a damping change help?

**Does the first rock sting your hands?** If the fork starts at its usual height but barely moves over sharp edges, check spring pressure first. Less high-speed compression damping may help the wheel move more freely, at the cost of some support on bigger hits.

**Does the fork dive under braking?** Check how quickly it sinks as you enter a turn. If sag is right, more low-speed compression damping can slow the dive. Too much can make the fork feel firm over smaller bumps.

**Does the bike kick back after a hit?** Compare rebounds from similar depths. If the kick coincides with a rapid return toward extension, more rebound damping can slow it down. Check that the suspension still recovers between closely spaced bumps.

### Count events instead of time

![Stroke-peak average for the same section with the strokes axis and front high-speed compression share](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/peaks.png)

1. **Stroke-peak average** gives each stroke one vote at its peak speed. The color uses that stroke's maximum travel. The peak speed and deepest position can occur at different times.
2. The horizontal axis now reads **Strokes (%)**. The middle often empties because a fast stroke includes slow samples near its ends, but only its fastest sample determines its speed bin.
3. In the front chart **HSC** rises from **14.54%** of the samples to **34.59%** of the strokes. Many strokes crossed the high-speed threshold briefly.

**Does a large HSC share call for more damping?** The percentage alone can’t tell you. Rougher terrain, faster riding or a lower cutoff can all raise it. Check how much travel those hits used and whether you felt the bike run out of support.

### Which end rebounds faster on MSM?

In **Sample-averaged**, the rear spends **49.32%** of its included time in HSR and the fork **17.06%**. Look at the handles in the [first chart](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis#damping). The rear crosses into HSR at a lower speed.

The averages change with the mode. The **95%** labels always use stroke peaks. About one stroke in twenty in that direction is faster. Compare the magnitudes of the two rebound labels. The fork has the higher 95th percentile at **1,883 mm/s**, compared with **1,482 mm/s** at the rear.

If the maximum sits far above the 95th percentile, inspect that individual event. Zoom out if a label lies outside the visible range. See [Insights](https://github.com/MoridinBG/Sufni.app/wiki/Insights-and-bike-response#what-changes-with-the-profile) for reference speeds by riding style.

**Next** · [Relate velocity to position and compare front with rear](https://github.com/MoridinBG/Sufni.app/wiki/Position-and-balance)
