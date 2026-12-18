# Build a linkage

Use this route if the rear sensor measures an angle, or if you need to derive a wheel travel curve from the frame. If you have a linear shock sensor and a measured curve, [importing a travel table](https://github.com/MoridinBG/Sufni.app/wiki/Bike-geometry#import-a-travel-table) takes fewer measurements.

The editor needs to know which points stay fixed, which points move and which distances remain constant as the shock compresses. Work from a square side view at full extension. A side-on drawing with known dimensions is useful. A picture taken at an angle changes the apparent lengths.

## 1. Scale the image

In **Bikes**, open the bike and select **Linkage**. Enter the head angle, fork stroke and shock stroke. Fill in **Chainstay (mm)** and use **Open image …**. See [the geometry controls](https://github.com/MoridinBG/Sufni.app/wiki/Bike-geometry#understand-what-each-measurement-changes) for help with these fields.

Drag each cross onto the centre of the corresponding part. Here’s the Nomad before adding the suspension links. The optional wheel outlines show a 29-inch front and a 27.5-inch rear in this example.

![Nomad in the linkage editor with the bottom bracket, rear axle, front axle and both shock mounts marked](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/linkage-scale.png)

1. **Bottom bracket** goes at the centre of the crank spindle. Look just below the lower suspension pivot.
2. **Rear wheel** goes at the centre of the rear axle. Sufni uses the distance from **1 to 2** in the original image to set the scale. Here, **442.87 mm** divided by about **2,048 pixels** gives **0.216 mm per pixel**. If the crosses coincide, Sufni has no scale.
3. **Front wheel** goes at the front axle. This example uses a manually entered head angle. For automatic calculation, also place both **HeadTube** points along the steering axis and enter both wheel diameters.
4. **Shock eye 1** sits on the main frame here. Place it at the mounting bolt centre and set its type to **Fixed** (orange).
5. **Shock eye 2** moves with the lower link, so it’s **Floating** (pink). Sufni already connects the two eyes with the blue shock link. On a frame where both mounts move, set both eyes to **Floating**.

## 2. Reproduce the moving parts

Zoom in on a pivot. Double-click empty space on the canvas to add a joint. Give it a unique, descriptive name and choose its type. Right-click a joint to edit its name or type where allowed. Turn on **Draw overlay** to fade the picture behind the crosses.

| Type | Put it on |
| --- | --- |
| **Fixed** | A pivot or sensor reference that stays on the main frame |
| **Floating** | A pivot carried by a moving link |
| **RearWheel** | The rear axle whose movement you want to calculate |
| **BottomBracket** | The fixed point used as the other end of the chainstay measurement |
| **FrontWheel** and **HeadTube** | The front axle and steering axis used for the front geometry |

### Build the lower link

The Nomad’s lower link is one rigid part with three bolt centres. It can rotate, but the distances between the centres stay constant. Use **Add new link** once for each side of the triangle. The lengths below are checks for this example. Use the points on your own frame.

![Close-up of the lower link with its fixed pivot, floating chainstay pivot and moving shock eye, plus a crossing with no joint](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/linkage-rocker.png)

1. **Lower Link Frame** is the fixed pivot. Its centre stays on the main frame as the link turns.
2. **Lower Link Chain Stay** is a floating pivot. Connect **1 to 2**. The editor calculates **72.14 mm** here.
3. Reuse **Shock eye 2** as the third corner. Connect **1 to 3** (**74.94 mm**) and **2 to 3** (**105.95 mm**). With only two sides the lower link could fold at the pivot. The third side holds its shape.
4. **These blue lines cross without a pivot.** Leave the crossing alone. Add a joint only where the parts actually pivot together.

### Check the points and links

Scroll down the right panel to match the names on the drawing with the rows below.

![Points and links on the Nomad, the existing shock link, Add new link and the descending leverage curve](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/linkage.png)

1. In **Points**, check each shock eye and pivot against the picture. A pivot bolted to the main frame can turn while its centre stays fixed.
2. In **Links**, **Point A** and **Point B** are the ends of one fixed distance. **L (mm)** lets you compare the calculated length with the real part.
3. The row between the **shock eyes** is the distance Sufni shortens during the simulation. Keep that row as the shock. A second rigid link between the eyes would prevent compression.
4. Click **Add new link** for each additional distance, then choose its endpoints. A rigid bar with two joints needs one link. Continue along the path from the frame to the rear axle.
5. Inspect **Leverage ratio**. In the example the wheel moves a little over 3 mm per millimetre of shock motion early in the stroke and about 2.2 mm near the end. Your frame may follow a different curve.

## 3. Check what Sufni calculated

Sufni moves the shock from extended to compressed in small steps and solves the position of the moving joints at each step. The rear axle path on the image and the leverage curve are two ways to check the same model.

![Completed Nomad linkage with the upper link, rear triangle, cyan rear axle path and fixed sensor reference marked](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/linkage-path.png)

1. The short **upper link** connects **Upper Link Frame** (fixed) to **Upper Link Seat Stay** (floating).
2. The **rear triangle** connects the rear axle to **Upper Link Seat Stay** and **Lower Link Chain Stay**. The blue line between those two pivots closes the triangle.
3. Follow the **cyan curve** up from the rear axle. This is the path the axle takes as the shock compresses. If it barely moves or the leverage curve jumps, check the shock stroke, the joint types and all three sides of each rigid triangle.
4. **Sensor Mount** is a fixed reference for the rotary sensor. In the [rotary setup](https://github.com/MoridinBG/Sufni.app/wiki/Sensor-calibration#rotary-sensors), this bike uses **Upper Link Frame** as the centre, with **Upper Link Seat Stay** and **Sensor Mount** as the two adjacent points.

**Check the scale against a real measurement.** The shock row above reads **229.22 mm** between the eyes at full extension. Compare that with the extended shock length on the bike. If several lengths are off by the same proportion, revisit the chainstay measurement and the two centres that set the scale.

Click **Save** after the model produces a plausible result. Sufni needs the image, chainstay scale, shock stroke and a linkage it can solve.

**Next** · [Select the matching joints in the setup](https://github.com/MoridinBG/Sufni.app/wiki/Sensor-calibration#rotary-sensors)
