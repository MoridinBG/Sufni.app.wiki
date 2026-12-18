# Bike geometry

Open **Bikes** and click **+** beside the search box. Give the bike a name that tells you which frame and configuration it describes. If someone sent you a Sufni bike JSON file, use the file import icon beside **+** instead. Check the dimensions before using it.

## Choose a rear suspension model

Start with how you measure the rear. Every bike needs a **head angle** and **fork stroke**, even if you are only recording the rear.

| What you will measure | Choose | What you need beyond the front dimensions |
| --- | --- | --- |
| Fork only, no rear model | **Hardtail** | Nothing else. Leave the shock sensor unused. |
| Linear displacement at the shock, with a known wheel travel curve | **Leverage ratio** | Shock stroke and a table of shock compression versus rear wheel travel. |
| Angle at a rear pivot, or linear shock displacement without a curve | **Linkage** | Shock stroke, a side image, chainstay length, the joint positions and enough links to reproduce the motion. |

You can also leave the rear sensor unused on a fully modelled bike. A rotary shock sensor needs **Linkage** because the application has to work out the angle between parts of the frame.

> Changing rear modes can discard the linkage or imported curve. Use **Export as JSON** on a saved bike before replacing a model you want to keep.

## Understand what each measurement changes

![Nomad linkage editor with the rear model, front geometry, shock stroke, wheels, chainstay and image controls](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/bike.png)

1. **Hardtail / Linkage / Leverage ratio** selects the conversion from shock movement to rear axle movement. The blue button here is **Linkage**.
2. **Head angle (°)** and **Fork stroke (mm)** set the front travel scale. Use the angle to the ground and the usable fork stroke along the fork. Sufni projects that stroke vertically. A 170 mm fork at 64.5° gives about **153 mm** of maximum vertical travel. Seeing 153 mm on that plot makes sense.
3. **Shock stroke (mm)** is the distance the shock can compress. For a shock marked 230 × 65, enter **65**. The first number is eye-to-eye length. A bike with 170 mm of rear wheel travel can use that 65 mm stroke.
4. **Front Wheel** and **Rear Wheel** are optional. Supply both diameters or leave both empty. Use the rim and tire width fields, or enter outside diameter in **Ø mm**. With both axle centres, a valid scale and two head-tube points, Sufni can derive the angle relative to the ground between the tire contact points. Otherwise enter it manually.
5. **Chainstay (mm)** sets the scale of a linkage image. It is the distance from the bottom bracket centre to the rear axle centre. An incorrect length or misplaced centre affects all the measured link lengths.
6. **Open image …** supplies the side view used to build a linkage. A hardtail and a bike with a travel table need no image.

For **Hardtail**, save now. For **Linkage**, continue to [Build a linkage](https://github.com/MoridinBG/Sufni.app/wiki/Build-a-linkage). If you have a table, follow the steps below.

## Import a travel table

The **Leverage ratio** editor takes two columns of cumulative distances in millimetres. If your source only gives a ratio such as 2.8 at each point, get a shock travel versus wheel travel table first. Entering ratios in the wheel column would tell Sufni the axle moved only a few millimetres.

This small example illustrates the file format. Use measurements for your own frame.

```csv
shock_travel_mm,wheel_travel_mm
0,0
10,30
20,58
30,84
40,108
50,130
```

Keep the header. Use commas or semicolons between columns and a **decimal point** in numbers. Include at least two rows. Shock travel starts at zero or above and must increase on every row. Wheel travel must never decrease. Include full extension and full compression so the table covers the sensor's range.

![Leverage ratio editor with a matching 32.56 mm shock stroke, the CSV button, imported limits and derived curve](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/curve.png)

1. Select **Leverage ratio**.
2. Click **Import CSV …** and choose your table. Correct any line errors it reports.
3. Set **Shock stroke** to the last shock distance in your file. It must match within 0.01 mm. The example in the picture uses **32.56 mm**. The separate sample CSV above would require **50 mm**.
4. Check **Points**, **Max shock stroke** and **Max wheel travel**. A truncated file can produce a plausible-looking graph with the wrong travel limit.
5. Read the graph as millimetres of wheel movement per millimetre of shock movement. In the sample CSV the first 10 mm of shock stroke moves the wheel 30 mm, a ratio of 3.0. The next 10 mm moves it 28 mm, a ratio of 2.8. The slope of the travel table is what Sufni plots.

Click **Save**. You should now be able to pick the bike on a setup.

**Next** · [Choose and calibrate the sensors](https://github.com/MoridinBG/Sufni.app/wiki/Sensor-calibration)
