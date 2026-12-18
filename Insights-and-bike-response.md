# Insights and bike response

These tabs answer different questions. **Insights** checks this ride against rules and a riding profile. **Bike response** compares it with your other riding on the same bike. A recurring trait can trigger a suggestion in Insights while looking perfectly ordinary for you in Bike response.

## Read Insights in order

![Insights on the MSM selection showing the range, Trail profile, next step, travel difference and fork speeds](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/insights.png)

1. **Check the context.** The header says **Selected range 100.0–160.0s**. It also names the travel, velocity and balance modes. The scope above it is **Descents · 402 m**. Change one choice at a time so you can explain any change in the result.
2. **Pick the riding profile.** This example uses **Trail**. The profile supplies reference speeds for the type of riding. It does not change the recorded movement.
3. **Try this next** presents one experiment. The app prioritizes the severity of a finding, then its place in the tuning sequence, the confidence and the priority of the adjustment. Check the underlying events before acting on it.
4. **Sag & travel use** compares the average and maximum travel percentages. On this run the front averaged **30.3%** and the rear **50.7%**. The app shows a difference of **20.5 percentage points** using unrounded values. The rear was deeper in its range.
5. The **Fork** and **Rear** cards show the 95th-percentile compression and rebound speeds and the maximum travel. **Balance** then checks how the trends differ. If an earlier card needs attention, the app may flag later findings for a second look after that change.

Read any data quality notes first. The app flags selections shorter than 15 seconds and sides with fewer than eight compression and rebound strokes combined. A stationary test can tell you whether the sensors work. It gives little evidence about repeated impacts.

### What changes with the profile?

These are the app's reference bands for the **95th percentile of peak wheel speeds**, in **mm/s**. Rebound is shown as a magnitude. Use the profile that describes the section you rode.

| Profile | Riding context | Compression | Rebound |
| --- | --- | ---: | ---: |
| Weekend | Recreational pace on mixed ground | 1,600–3,000 | 1,200–1,800 |
| Trail | General trail riding | 2,200–4,000 | 1,500–2,200 |
| Enduro | Faster rough descents | 3,000–5,500 | 1,800–2,500 |
| DH | Downhill race pace | 4,500–7,000 | 2,200–3,000 |

For example, the fork's compression figure here is about **3,571 mm/s**. It falls inside the Trail and Enduro bands and below the DH band. The reading is unchanged. The app's speed rules also consider travel use and whether the suspension is recovering. A value just above a band need not produce a warning.

### Why did this ride get a suggestion?

- **Travel.** The rules flag peak travel below 60% and look for repeated entries into the last 3 mm. Three entries trigger a check and six increase its priority. The 85% reference shown for hard terrain is context for that kind of section.
- **Ride height.** A difference of at least 15 percentage points between the two average positions prompts a check. Verify geometry and the chosen travel mode first.
- **Recovery.** Deep average travel combined with slow rebound can indicate packing, where the suspension has yet to extend before the next hit. Look for a sequence of compressions starting deeper and deeper in the time trace.
- **Balance.** The rules examine the magnitude of the fitted slope difference, starting at 10% for compression and 20% for rebound. Use [the Balance chart](https://github.com/MoridinBG/Sufni.app/wiki/Position-and-balance#balance) to see whether both ends have data across the same range of positions.

On MSM the card refers to **four rear bottom-outs**. [Switching the travel mode](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis#switch-to-dynamic-sag) shows two continuous regions. Inspect those two parts of the recording and verify the scale. The displayed suggestion assumes hardware that supports that adjustment. Check your component specifications and record the actual settings in Notes before comparing another run.

## Compare with your usual response

![Bike response for the same minute, with the comparison rides, response bars, low confidence and ground and comfort figures](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/response.png)

1. **Bike response against your usual** says which rides and sensors contribute. Here the comparison uses **14 other rides** and **24.4 km** of descent data. Sufni estimates how this bike usually responds at a similar speed on similar ground. The ride under review stays out of that estimate.
2. The middle of each bar represents the prediction. A positive percentage means more activity or a faster response than predicted. The shaded band shows normal variation between rides. The shock's fastest rebounds here are **4% slower** than predicted, within its usual spread. **Unavailable** on the fork means there is no usable estimate for that measure.
3. **Low confidence** appears for a short class sample. Here **Very rough** covers 290 m. A response row needs at least 150 m, and below 300 m it carries this warning.
4. **Ground & comfort** shows how much distance the ride spent in each roughness class. Of these 402 m, 290 m fell into **Very rough**. That gives the conditions behind the travel numbers.
5. **Absorbed** shows the measured fork and shock activity in mm/s and frame vibration in g for each class. Compare similar ground and speed. A frame-mounted sensor measures what made it through to the frame.

A new library may have a terrain report before it has a comparison. Each response measure needs at least five compatible **other rides on that bike**, 1,000 useful moving windows and enough variation in speed and vibration. Coverage can differ by sensor. Climbing has its own measures, including pedalling time and bob when enough pedalled climbing is available.

## Turn the finding into a comparison

Save a named section, record what you changed in **Notes** and repeat the same line. Use [Match](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#compare-runs-on-the-same-trail) to compare similar passes. Check the trace where you felt the issue, then check whether the corresponding chart changed. A better result is a repeatable improvement in that section that agrees with what you felt.

**Continue** · [Live telemetry](https://github.com/MoridinBG/Sufni.app/wiki/Live-telemetry) · [Mobile sync](https://github.com/MoridinBG/Sufni.app/wiki/Mobile-sync)
