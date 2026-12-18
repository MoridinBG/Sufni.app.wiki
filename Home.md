# Sufni Suspension Telemetry

Sufni is an open-source project for mountain bikers who want to understand how their suspension behaves on the trail. It combines a recorder you can build yourself with a [desktop and mobile app](https://github.com/MoridinBG/Sufni.app). Together they help you connect what you felt on the bike with what the fork and rear suspension did at that moment.

## Why measure suspension movement?

Imagine the fork feels smooth over the first few braking bumps but harsh by the last one. At the bottom of the trail, the rubber ring on the fork shows that you used almost all your travel. Was that on the braking bumps, or on a drop much earlier in the run?

**Suspension telemetry** records how the suspension moves over time. You can see how far the fork compresses on each bump and how quickly it extends again on rebound. If the fork has too little time to extend between hits, it starts each one deeper in its travel. This is called **packing**. It leaves less travel to absorb the last few bumps.

## How Sufni works

A small recorder built around a Raspberry Pi Pico collects readings from sensors on the bike that measure distance or rotation. You can start with just a fork sensor. Adding a rear sensor lets you see how the two ends of the bike work together.

The app uses your bike’s geometry and sensor measurements to calculate how far and how fast each wheel moves relative to the frame. That matters especially at the rear, where a few millimetres of shock movement can translate into much more wheel travel. Sufni accounts for how that relationship changes as the suspension compresses.

You can transfer recordings over Wi-Fi or USB, review a run on your phone at the trailhead and sync it to your computer for a closer look. GPS and video are optional.

## Did a change help?

Suppose you changed the rebound setting and the next run felt smoother. Did the fork extend farther between bumps, or did you enter that section more slowly? Sufni can use GPS to match the same stretch of trail across runs so you can compare both suspension movement and riding speed.

![A recorded descent in Sufni with the ride list, suspension movement, route, analysis and notes marked](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/workspace.png)

1. **Sessions** lists the runs you can [compare on the same trail](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#compare-runs-on-the-same-trail).
2. **Signals** show [how the suspension moved](https://github.com/MoridinBG/Sufni.app/wiki/Read-the-signals) from one impact to the next.
3. **[GPS and video](https://github.com/MoridinBG/Sufni.app/wiki/GPS-and-video)** help you find the braking bumps and check your speed and line.
4. **Analysis** shows [how much travel you used](https://github.com/MoridinBG/Sufni.app/wiki/Suspension-analysis) and [how the front and rear responded](https://github.com/MoridinBG/Sufni.app/wiki/Position-and-balance).
5. In **Notes**, you can save the settings you rode and how the bike felt alongside the recording.

## Where to start

| I want to… | Start here |
| --- | --- |
| Get Sufni running | [Install on macOS or Windows](https://github.com/MoridinBG/Sufni.app/wiki/Install-Sufni) · [Hardware and your first recording](https://github.com/MoridinBG/Sufni.app/wiki/Your-first-recording) |
| Work out which measurements I need | [Bike geometry](https://github.com/MoridinBG/Sufni.app/wiki/Bike-geometry) · [Build a linkage](https://github.com/MoridinBG/Sufni.app/wiki/Build-a-linkage) |
| Connect my recorder and bring in rides | [Sensor calibration](https://github.com/MoridinBG/Sufni.app/wiki/Sensor-calibration) · [Import recordings](https://github.com/MoridinBG/Sufni.app/wiki/Import-recordings) |
| Revisit part of a ride or correct terrain grading | [Save a segment](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#save-and-reopen-a-segment) · [Label roughness and steepness](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#label-roughness-and-steepness) |
| Understand a ride and decide what to try next | [Sections and terrain](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain) · [Insights and bike response](https://github.com/MoridinBG/Sufni.app/wiki/Insights-and-bike-response) |
| Stream readings or move rides between devices | [Live telemetry](https://github.com/MoridinBG/Sufni.app/wiki/Live-telemetry) · [Mobile sync](https://github.com/MoridinBG/Sufni.app/wiki/Mobile-sync) |
