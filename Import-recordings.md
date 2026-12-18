# Import recordings

Open **Sessions** and click the **file with an arrow** beside the search box. You can also use the same icon near the bottom of the desktop navigation rail. Both open **Import Sessions**.

## Pick the source

| Where the files are | How to get the listing |
| --- | --- |
| Hard drive or copied card | Click **…** and select the folder containing the files. Sufni looks in that folder only. |
| Mounted DAQ or card reader | Put the board into its storage mode or mount the card. Leave the import tab open and pick the drive when it appears. Automatic detection looks for `BOARDID` at the root. |
| Wi-Fi DAQ | Put the recorder and computer on the same local network. Pick the entry beginning `gosst://` in the source list. This downloads stored rides. You can leave the live stream disconnected. |

**For a hard-drive import, use a writable working copy.** Copy the original `BOARDID` and the `.SST` files together, keeping each board's files in its own folder. Opening the folder can create an `uploaded` subfolder. A successful import moves local files into it. If you want an untouched archive, keep it separate.

```text
Ride files/
    BOARDID
    40148.SST
    40149.SST
    40150.SST
```

Sufni reads the board identity, looks up the setup and uses that calibration for the batch. If you see **create setup for this DAQ**, [make or check the assignment](https://github.com/MoridinBG/Sufni.app/wiki/Sensor-calibration) and return here. A folder of loose recordings may list correctly but lack the board identity needed to process them. Retrieve the matching `BOARDID` from the original card or import directly from the network DAQ.

## Choose what happens to each file

![Import Sessions with the source, action selector, editable name, incomplete warning and process selected button](https://raw.githubusercontent.com/wiki/MoridinBG/Sufni.app/images/import.png)

1. Check the source at the top. Use its dropdown to change devices or **…** to browse the disk.
2. Open the choice at the **left** of a file. **Ignore** leaves it alone. **Import** adds a session. **Trash** moves the file to the source's trash when the batch runs. Leave uncertain files on **Ignore**.
3. Expand the row with the chevron at the **right** to change its name and description. A trail name, run number and change from the previous run are more useful later than a file number.
4. Check any warning. Hover over the label for the reason. **Incomplete** means the recording ended early. You can import the usable part. **Malformed** means Sufni cannot import this file. Keep the original while you investigate.
5. Review the choices, then click **process selected** once. Leave the drive or network available until the result appears. Closing the tab does not cancel a running batch.

For local trash, the source must have a `trash` directory. Both lower- and upper-case card folder names work. Network trash and upload acknowledgements happen on the DAQ itself.

## Verify the import

Sufni checks each session for questionable sensor readings during import. A file can import successfully even if a sensor stopped responding partway through the ride.

Go to **Sessions** and open the ride. If Sufni found a problem, the **Some readings look wrong** dialog shows which sensor and times to check. If you’re unsure, choose **Not now** and [inspect the flagged readings on the plots](https://github.com/MoridinBG/Sufni.app/wiki/Read-the-signals#check-questionable-readings) before deciding what to exclude.

Sessions are listed by recording date in local time. If a local file lacks a readable start time or the DAQ clock was zero, its last write time supplies the date. A copied file can therefore appear under an unexpected day and miss a GPS track or video.

| Symptom | What to do |
| --- | --- |
| **No DAQ found** | For disk, click **…**. For Wi-Fi, check the network and [find the board in Live](https://github.com/MoridinBG/Sufni.app/wiki/Live-telemetry). |
| The source is busy | Save and close any live capture, then disconnect its preview. Release the board on another phone or computer too. |
| The file is still listed after success | Check **Sessions** first. Sufni saves the ride before moving the file or telling the DAQ it was uploaded. If that last step failed, retry the same file. An identical stored recording is recognized and the acknowledgement is retried. |
| A copied file is missing from the list | Choose the folder directly containing it, check the `.SST` extension and read access, and look inside `uploaded`. |
| The import fails during processing | Verify that at least one recorded travel channel has a matching calibration and valid readings. A GPS or IMU stream alone cannot supply suspension travel. |

**Next** · [Read the traces and record the settings you rode](https://github.com/MoridinBG/Sufni.app/wiki/Read-the-signals)
