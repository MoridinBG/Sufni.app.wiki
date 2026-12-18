# Sensor calibration

A setup answers two questions. Which bike was this board attached to, and how much movement does each sensor count represent? A valid setup needs a name, a board ID, a saved bike and at least one fully configured sensor.

## Start with the actual board

![Import Sessions with the folder picker and create setup for this DAQ](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/board.png)

1. Open **Import Sessions** with the file-and-arrow button near the bottom left. Select the network DAQ or mounted drive. For a copied folder, use **…** and choose the directory containing both `BOARDID` and the `.SST` files.
2. If the board has no setup, click **create setup for this DAQ**. This fills the board ID for you when the source provides it. Name the setup, choose your saved bike and complete the appropriate fields below.

You can also use **Setups → +** if you know the board's Sufni ID. **Board ID** expects a GUID, the long identifier with hyphens shown in **Live**. The card's `BOARDID` file contains a 16-character serial that Sufni converts. Keep the file intact. Pasting that short serial into the GUID field will fail validation.

One board can be assigned to only one setup at a time. If the editor says the board is in use, open **Setups** and check its existing assignment. Use a distinct bike and setup when the hardware or calibration is different. Preserve the calibration used for earlier rides if you plan to recalculate them.

## Choose the sensor types

| What is mounted | Fork sensor | Shock sensor |
| --- | --- | --- |
| Linear sensor along the fork | **LinearFork** | — |
| Rotary encoder with fork arms | **RotationalFork** | — |
| Linear sensor along the shock on a Linkage bike | — | **LinearShock** |
| Linear sensor along the shock on a Leverage ratio bike | — | **LinearShockStroke** |
| Rotary encoder at a linkage pivot | — | **RotationalShock** |

Choose independently for each end. Leave an unmeasured side at **-- not in use --**. A hardtail has no rear measurement. If the shock choice you need is missing, check **Rear suspension** under the bike field.

## Linear sensors

![Example linear setup with the fork type and the sensor length and resolution at both ends](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/linear.png)

1. Choose **LinearFork** for the front sensor in this example.
2. **Sensor length** is the full measuring range in millimetres. This 200 mm sensor can measure a fork with less than 200 mm of usable stroke.
3. **Resolution** is the number of bits for the recorded reading. Here 12 bits give 4,096 levels, from 0 to 4,095. Use the resolution of the recorded signal.
4. The **shock sensor length** here is 75 mm. Use the range of the rear sensor even if the shock itself has 65 mm of stroke. Choose the linear shock type offered by your bike model.
5. Enter the rear **Resolution** independently. Match the board and sensor configuration.

For a 200 mm, 12-bit sensor, 2,048 counts represent approximately 100 mm of sensor movement. At the fork, Sufni multiplies that by the sine of the head angle to get vertical travel. At the shock, it looks up the corresponding rear wheel travel in the linkage solution or travel table. A sensor mounted at a different motion ratio needs a conversion that represents that mounting.

## Rotary sensors

![Nomad rotary setup with the example board, bike, fork dimensions, encoder centre and adjacent points](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/rotary.png)

1. Check the **Board ID** against the recorder. The picture uses a sample ID.
2. Confirm **Bike** and **Rear suspension**. This example uses a linkage model called **Nomad 6 Low New**.
3. For **RotationalFork**, enter **Maximum length** and **Arm length** in millimetres. Sufni models two equal arms. Maximum length is the extended separation spanned by the arms. Arm length is the pivot-to-pivot length of one arm. The example uses 255 mm and 142 mm. The maximum separation cannot exceed twice one arm's length. The encoder angle changes that separation, which gives fork stroke before the head-angle correction.
4. For **RotationalShock**, **Sensor position** is the centre of rotation. Here it is **Upper Link Frame**.
5. **Adjacent 1** and **Adjacent 2** define the rays on either side of the measured angle. Here they point to **Upper Link Seat Stay** on the moving part and **Sensor Mount** on the frame. Pick three different joints. If both adjacent points follow the same rigid part relative to the pivot, the angle cannot describe the shock movement.

Sufni simulates the change in angle through the stroke, converts the rotary reading to shock compression and then to wheel travel. A rotary measurement uses 4,096 counts per turn. The setup cannot correct an incorrectly initialized encoder or a loose mount.

## Save and verify

Click **Save** at the bottom. Return to the import tab. With the board recognized, you should see **process selected**.

**Roughness Labels** and **Steepness Labels** appear on a saved setup. Both are optional. After recording a ride, you can [label terrain you know](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#label-roughness-and-steepness) and [review the labels and sensor distances here](https://github.com/MoridinBG/Sufni.app/wiki/Sections-and-terrain#review-or-correct-labels).

Use [a short recording](https://github.com/MoridinBG/Sufni.app/wiki/Your-first-recording#make-a-recognizable-test) or [Live](https://github.com/MoridinBG/Sufni.app/wiki/Live-telemetry) to check extension, direction and scale. Compare a known fork movement with the projected vertical travel. A rear reading should follow wheel movement through the linkage. Repeated flat sections at exactly zero or maximum deserve a check because Sufni clamps travel to the bike's limits.

**After a correction**, opening an affected ride can prompt you to **Recompute** that session or **Recompute all**. Start with one recording and verify the result. You can also hover over a session in **Sessions** and use **Recalculate**. These actions apply the current geometry and calibration to the stored recording. The original source is required to regenerate the plots.

**Next** · [Import recordings from disk or over Wi-Fi](https://github.com/MoridinBG/Sufni.app/wiki/Import-recordings)
