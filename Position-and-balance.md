# Position and balance

Use **Position/velocity** to ask where in the stroke the suspension moved quickly. Use **Balance** to compare how peak speed changes with movement at the two ends. These examples keep the [same 402 m selection](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain) as the [travel and damping charts](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis).

## Position/velocity

![Stroke traces in wheel position and velocity coordinates with both suspension ends visible](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/traces.png)

1. **Traces** draws each detected stroke as a path. Use **Front**, **Rear** or **Both** when both ends have data. This tab appears when position and velocity data are available.
2. Read **wheel position** from left to right as a percentage of available travel. Above zero, positive compression velocity carries the wheel toward deeper travel. Follow a compression from left to right.
3. Below zero, a rebound moves back toward extension. Follow it from right to left. At the turnaround the speed approaches zero. Unlike the travel trace, the horizontal axis here has no time units.
4. Blue paths are front and green paths are rear. Compare the dense part of the paths with isolated excursions. A few faint paths above the main group can represent rare impacts.

For example, a point at **60% and +2,000 mm/s** means the wheel was 60% into its travel and compressing at 2 m/s. It does not tell you how far that stroke started from extension or which second it happened in.

**How did a short stroke reach 90% travel?** Follow the compression path back to its left edge. A stroke from **20% to 90%** used 70% of full travel. One from **70% to 90%** used just 20%. Check [Travel](https://github.com/MoridinBG/Sufni.app/wiki/Read-the-signals#follow-one-hit) for an earlier hit that left little time to recover.

![Position and velocity heatmap with a dense mid-travel region and independent percentage scales](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/heatmap.png)

1. Switch to **Heatmap** to group samples into cells of position and velocity.
2. The bright band here is near the middle of the travel and close to zero speed. More samples were recorded in those cells. One long stroke can contribute many samples.
3. Use **Front %** to read the blue scale.
4. Use **Rear %** to read the warm scale. The scales have different maxima. Switch to one side to judge its distribution without overlap.

**Does a bright patch near zero speed mean the suspension got stuck?** Every stroke slows as it changes direction. Use **Strokes** to count deep compressions, then check **Travel**. If the wheel stayed deep through several hits, look for [incomplete recovery between bumps](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis#strokes).

## Balance

![Compression and rebound balance, showing Zenith and Both, front and rear stroke points, trend lines and the two percentage labels](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/balance.png)

1. The first selector defines the horizontal coordinate of every dot. The example uses **Zenith**.
2. The second filters strokes by peak speed. **Both** includes low and high speeds. **Low speed** is below the bike's cutoff for that end and direction. **High speed** includes the cutoff and everything above it.
3. **Compression balance** is on the left. Each dot represents one stroke at one end. The vertical axis is peak speed in mm/s. The blue and green dots are independent sets of strokes. Two adjacent dots need not come from the same bump.
4. **Rebound balance** is on the right. Speed is shown as a positive magnitude. In this selection the blue line rises faster than the green line. As strokes reach deeper travel, the fitted front rebound speed increases more sharply than the rear.
5. **Δ** compares the slopes of the front and rear lines. **MSD** summarizes their signed separation. Use the points to see how much evidence supports those lines.

**Can the lines match and the bike still feel harsh?** Yes. Both ends could be using very little travel on rough ground, or both could be slow to recover. Check [travel use](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis#spring-rate) and [recovery between hits](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis#strokes) at each end before trying to bring the lines closer together.

### Which horizontal axis should I use?

| Mode | Position of a dot | A compression that starts at 20%, peaks in speed at 45% and ends at 70% |
| --- | --- | --- |
| **Zenith** | Deepest position reached during the stroke | 70% |
| **Travel** | Distance between the start and end positions | 50% |
| **Speed** | Position where speed was greatest in magnitude | 45% |

**Speed** shows the points without fitting trend lines. It helps distinguish strokes that reach the same depth but develop their speed at different positions.

### Read the two percentages

In **Zenith** and **Travel**, Sufni fits a straight line to each end. **Δ** is the front slope minus the rear slope, divided by the greater absolute slope, expressed as a percentage. A positive value means the front slope is greater. **MSD** is the mean front-minus-rear difference between the fitted speeds at the two sets of ordered stroke positions, scaled to the highest peak speed shown. The calculation pairs the ordered predictions up to the shorter list.

The screenshot has a **+48.5% rebound slope difference** but **+6.0% MSD**. The trends diverge toward deeper positions even though their average separation is smaller. This does not mean the fork rebounded 48.5% faster at every point. Check where both colors have plenty of strokes. Switch from **Zenith** to **Travel** to see whether the gap persists for strokes of similar length.

**Why check the rear after changing the fork?** Holding the front higher under braking can change how much weight each wheel carries. Compare both ends through the same corners on your next run. Did the fork dive less? Did the rear still follow the bumps?

### If the chart is empty

![Insights on a front-only recording explaining missing rear strokes and unavailable balance](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/missing-rear.png)

1. This ride has useful fork data but no usable rear strokes in the selection. Check the rear setup and trace before looking for a balance rule.
2. Each direction needs enough qualifying strokes at both ends, at least two per side, and coverage of the selected interval. A gap of two seconds or more can prevent a comparison. Try **Both**, widen a short selection or choose a continuous section with both sensors working.

**Next** · [Understand Insights and Bike response](https://github.com/MoridinBG/Sufni.app/wiki/Insights-and-bike-response)
