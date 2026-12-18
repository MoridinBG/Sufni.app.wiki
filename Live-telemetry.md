# Live telemetry

Open **Live** to check a DAQ over the network, see sensor readings and capture a session directly in Sufni. If the ride is already on the card, go to [Import recordings](https://github.com/MoridinBG/Sufni.app/wiki/Import-recordings). A live stream occupies the same DAQ connection used for file browsing and management.

## Find the DAQ

Put the computer and DAQ on the same local network and enable the board's network service. Select the **online** row. The app recognizes both V2 and V3 devices. The picture uses a simulated V3 connection and an example board ID.

![Live device view with a known online board, disconnected preview, requested rates, Connect and Device Management](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/live.png)

1. **Live** lists the board, its address and any known setup and bike. **Online** means discovery can see the DAQ.
2. **Connection** reports whether the app is streaming. An online board can still show **Disconnected**, as it does here.
3. In **Requested Rates**, enter the samples per second you want. The defaults request **200 Hz travel**, **200 Hz IMU** and **0 Hz GPS**. Zero leaves a stream out. Request a supported GPS rate if you want position in the capture.
4. Click **Connect** for a preview. Check **Accepted Session** for the rates the board granted. They can differ from the request. **Start Session** becomes available when the stream is connected and Sufni can load the board's setup and bike.
5. **Device Management** is available while the board connection is free. If you need to set the clock or change the device configuration, do that before connecting the preview.

**Known board shown offline?** Select its offline row to open **Connect by IP address**. Enter the board's current IP address, choose the protocol that matches the firmware and click **Connect**. Sufni checks the board identity on port 1557. If it succeeds, open the online row. For a first connection without a known board, use local discovery or create the setup from the card.

## Check the live values

Move one sensor at a time. **Travel** should change smoothly and return toward its previous value. With calibration, the display gives millimetres and a percentage of the available travel. A raw number alone means Sufni has no usable conversion for that channel. **inactive** means the device did not activate it. A dash means there is no reading to show yet.

Check the IMU locations and readings if fitted. For GPS, wait for a fix before expecting a route. If a sensor is missing, verify the granted rates and the enabled sensors on the DAQ. For a count that changes but a distance that stays at a limit, review [the calibration](https://github.com/MoridinBG/Sufni.app/wiki/Sensor-calibration).

## Save a live capture

1. Click **Start Session**. The live session opens in its own tab and starts collecting incoming data. A preview by itself does not add a recorded ride.
2. Make the test movements or record the run. Check the capture timer and the live plots.
3. Enter a recognizable name and any settings and click **Save** before closing the live tab.

![The live session at capture start with its timer, accepted rates, editable name and Save button](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/capture.png)

1. **Capture** is the duration held in memory. The picture shows the start, before usable data arrived.
2. The listed rates belong to the accepted stream. They explain which traces can appear.
3. **Notes** gives this capture its name and settings. The live view uses the calibration present when the tab opened. Saving uses the current bike and setup, so finish calibration before recording.
4. **Save** needs at least five travel samples on one end. A successful save normally opens the recorded session and clears the capture buffer for the next one. **Reset** clears the current capture without saving it.

**Save before disconnecting.** A live capture lives in memory until you save it. After saving, close the live session tab, return to the DAQ tab and click **Disconnect**. If the stream is still locked, check for an open capture tab. If saving reports an error, check the message and the Sessions list before resetting.

## Set the clock and manage the recorder

| Control | Effect |
| --- | --- |
| **Set Time** | Sets the DAQ clock from the computer. Do this before recording with a camera or a separate GPS device. |
| **Edit CONFIG** | Reads the device settings. **Save** sends the edited configuration to the DAQ. |
| **Replace Config** | Stages a file named exactly `CONFIG`. Verify the device and file, then use **Upload CONFIG** to write it. V3 checks the file against the board's supported settings. |
| **Read Storage** | On V3, reads space and trash information and gives access to available logs. |
| **Empty Trash** | On V3, deletes every file in the DAQ trash. Check that you have the recordings you need before using it. |

**Next** · [Bring a phone into the workflow](https://github.com/MoridinBG/Sufni.app/wiki/Mobile-sync)
