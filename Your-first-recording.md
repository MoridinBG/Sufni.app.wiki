# Your first recording

Your first goal is to see a movement you made on the bike appear at the right time on the right trace. You can do that without GPS, video, a phone or an internet connection to the recorder.

## Get the recorder ready

The **DAQ** is the data acquisition unit on the bike. Its firmware reads the sensors and writes a recording. The app turns those readings into travel and speed using the measurements you give it.

- For the newer hardware, start with [sufni-newgen-fw](https://github.com/MoridinBG/sufni-newgen-fw). Use the firmware and sensor instructions for your board revision.
- For the original project, see the [SST data acquisition unit](https://github.com/sghctoma/sst/wiki/02-Data-Acquisition-Unit). Check which generation you have before following wiring, flashing or recording instructions.

Use the instructions for that board to install its firmware, prepare storage, connect and initialize at least one travel sensor, and enable recording. If you want wireless transfer, configure the board's Wi-Fi too. The app's **Setup** describes how the sensors are mounted. Saving it does not flash the board or establish the sensor's physical zero.

Check the recorder clock before the ride, especially if you plan to match another device's GPS track or camera. On a network DAQ you can use [Live → Device Management → Set Time](https://github.com/MoridinBG/Sufni.app/wiki/Live-telemetry) while disconnected from the stream.

## Make a recognizable test

1. Start a recording using the board's controls. Leave a few seconds of quiet data.
2. Compress and release the fork twice, pause, then move the rear suspension if fitted. Write down the order. The bike may move at both ends.
3. Stop the recording normally and let the DAQ finish writing. Check that you can see an `.SST` file and `BOARDID` on the card, or that the DAQ lists the file over Wi-Fi. Keep the original folder intact.
4. If you want to record directly into the app instead, finish the bike and setup below, then follow [Live telemetry](https://github.com/MoridinBG/Sufni.app/wiki/Live-telemetry).

## Tell Sufni what the numbers mean

A **bike** holds geometry. A **setup** connects the board and its sensors to that bike. A **session** holds one recording and your notes about that run. Changing a damper click for the next run belongs in **Notes**. Changing the sensor arm or its mounting points affects the **setup**.

![Desktop navigation rail with Bikes, Setups, import, GPX, video and the paired device list](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/navigation.png)

1. Open **Bikes** and use **+** beside the search box. [Enter the geometry](https://github.com/MoridinBG/Sufni.app/wiki/Bike-geometry) and save.
2. **Setups** lists the board assignments. For a first setup, let the import page fill in the board ID in the next step.
3. The lower **file with an arrow** opens **Import Sessions**. Choose the DAQ or use **…** to pick the folder. Select **create setup for this DAQ**, choose the bike, [complete the sensor fields](https://github.com/MoridinBG/Sufni.app/wiki/Sensor-calibration) and save. Return to the import tab.
4. The **map** button loads GPX tracks. Skip it for the first check.
5. The **camera** opens a local video. Skip it too.
6. The lower **chain** opens paired devices. The **Live** item higher up is for DAQs.

Choose **Import** on the test file and **process selected**. [Import recordings](https://github.com/MoridinBG/Sufni.app/wiki/Import-recordings) explains what happens to files and how to handle warnings.

## Check the result before a full ride

Open **Sessions** and select the test. On **Travel (mm)** look for the two fork movements, a pause and the rear movement. The travel trace goes down as the suspension compresses. On **Velocity (m/s)** look for a positive pulse followed by a negative one.

| What you see | Check first |
| --- | --- |
| No matching setup | Bring the original `BOARDID` back beside the files or select the board over Wi-Fi. |
| Only one trace | Check the legend, the enabled sensor types and the connected channels. One working end is enough for a single-ended session. |
| A flat line against the top or bottom | Compare the raw reading in Live with the plotted travel. Check the sensor zero, range and mounting geometry. |
| Travel looks plausible but the two ends are swapped | Repeat the known movements and check which DAQ input each sensor uses. |

**Next** · [Read a ride from the time traces](https://github.com/MoridinBG/Sufni.app/wiki/Read-the-signals)
