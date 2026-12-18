# Build a linkage

Use this route if the rear sensor measures an angle, or if you need to derive a wheel travel curve from the frame. If you have a linear shock sensor and a measured curve, [importing a travel table](https://github.com/MoridinBG/Sufni.app/wiki/Bike-geometry#import-a-travel-table) takes fewer measurements.

The editor needs to know which points stay fixed, which points move and which distances remain constant as the shock compresses. Work from a square side view at full extension. A side-on drawing with known dimensions is useful. A picture taken at an angle changes the apparent lengths.

## 1. Scale the image

In **Bikes**, open the bike and select **Linkage**. Enter the head angle, fork stroke and shock stroke. Fill in **Chainstay (mm)** and use **Open image …**. Scroll the right panel to reach the lower controls.

- Place the **Bottom bracket** and **Rear wheel** crosses on their actual centres. The known chainstay length divided by their separation in pixels gives millimetres per pixel. If both crosses are together there is no scale.
- Place the front axle and the two head-tube points on the steering axis if using the automatic head angle. Check both wheel diameters. A mixed wheel bike needs its actual front and rear sizes.
- Place **Shock eye 1** and **Shock eye 2** at the mounting bolt centres. The editor already connects these with a special link. Set a frame-mounted eye to **Fixed** and an eye on a moving link to **Floating**. If both mounts move, represent both as moving points.

## 2. Reproduce the moving parts

Drag the existing points onto the drawing. Double-click empty space on the canvas to add a joint. Give it a unique, descriptive name and choose its type. Right-click a joint to edit its name or type where allowed. You can also use the **Points** grid to inspect coordinates. Zoom in to place the crosses precisely.

| Type | Put it on |
| --- | --- |
| **Fixed** | A pivot or sensor reference that stays on the main frame |
| **Floating** | A pivot carried by a moving link |
| **RearWheel** | The rear axle whose movement you want to calculate |
| **BottomBracket** | The fixed point used as the other end of the chainstay measurement |
| **FrontWheel** and **HeadTube** | The front axle and steering axis used for the front geometry |

![Points and links on the Nomad, the existing shock link, Add new link and the descending leverage curve](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/linkage.png)

1. In **Points**, check each shock eye and pivot against the picture. A pivot bolted to the main frame can turn while its centre stays fixed.
2. In **Links**, **Point A** and **Point B** are the ends of one fixed distance. **L (mm)** lets you compare the calculated length with the real part.
3. The row between the **shock eyes** is the distance Sufni shortens during the simulation. Keep that row as the shock. A second rigid link between the eyes would prevent compression.
4. Click **Add new link** for each additional distance, then choose its endpoints. Two joints on a rigid bar need one link. For three joints on a rigid rocker, connect the three pairs to make a triangle. Two sides alone would let the angle change. Continue along the path from the frame to the rear axle.
5. Inspect **Leverage ratio**. In the example the wheel moves a little over 3 mm per millimetre of shock motion early in the stroke and about 2.2 mm near the end. Your frame may follow a different curve.

## 3. Check what Sufni calculated

Sufni moves the shock from extended to compressed in small steps and solves the position of the moving joints at each step. The rear axle path on the image and the leverage curve are two ways to check the same model.

- **Check scale first.** Compare a known mounting distance, such as the extended shock eye-to-eye length, with **L (mm)**. If several lengths are off by the same proportion, revisit the chainstay and the two centres.
- **Check motion next.** If the axle barely moves or the curve jumps sharply, look for a moving joint marked fixed, an unconnected pivot, a missing side of a triangle or crossed endpoints. Check the stroke against the shock specification.
- **Check the sensor reference.** For a rotary rear sensor, identify its pivot and a point on each of the two parts whose relative angle it measures. Give those three points names you can recognize in the setup. A reference fixed to the frame can be a separate fixed point, as **Sensor Mount** is in the example.

Click **Save** after the model produces a plausible result. A linkage needs the image, chainstay scale, shock stroke and a solvable model. Saving confirms the model can be calculated. A measurement against the real frame is still the best check on its dimensions.

**Next** · [Select the matching joints in the setup](https://github.com/MoridinBG/Sufni.app/wiki/Sensor-calibration#rotary-sensors)
