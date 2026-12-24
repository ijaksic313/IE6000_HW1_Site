# Batch engraving program: xTool F1 Ultra and conveyor

Engraves one design on a batch of aluminum business cards using xTool Studio's
"Same design - batch processing" mode. The F1 Ultra has a closed SDK, so there
is no code to run. The program is the xTool Studio job described here.

## Files

- `ahoy-matey.png`: the artwork engraved on each card

The xTool Studio project file is not included. Use the settings below to rebuild it.

## What you need

- xTool F1 Ultra with the Auto Streamline conveyor
- A computer with xTool Studio, connected to the engraver by USB or Wi-Fi
- 0.2 mm aluminum business cards
- Authorized lab personnel present

## Settings

| Setting | Value |
|---|---|
| Processing mode | Same design - batch processing |
| Material | 1/64" (0.2 mm) Black Metal Business Card |
| Laser type | Fiber IR |
| Dot duration | 150 us |
| Power | 80% |
| DPI | 400 |
| Pass | 1 |
| Bitmap mode | Jarvis |
| Engraving mode | Bi-directional |
| Frequency | 30 kHz |
| Artwork size | 34.89 x 34.89 mm |
| Artwork position | X 86.93, Y 89.21 (adjust to fit your sample card) |

## How to run it

1. Complete the pre-operation checklist in the Operate section of the website.
2. Connect to the engraver in xTool Studio and open a new project.
3. Place one sample card in the engraving area and lower the shield.
4. Set the processing mode and material, then click "Refresh background".
5. Import `ahoy-matey.png`, resize it, place it on the card, and enter the laser settings.
6. Click "Next" and wait for xTool Studio to find the card.
7. Fit the box around the whole card. Turn on "Same-direction Processing" if every card must face the same way.
8. Load the other cards on the right-hand infeed part of the conveyor. They must not touch or overlap.
9. Click "Process", check the preview, and click "Start".
10. Press the green xTool button on the HMI.
11. Stay with the machine, within reach of the emergency stop, until the batch is done.

The job stops by itself after 5 snapshots in a row with no card. You can also pause and end it sooner.

## If something goes wrong

- **A card was skipped:** it was only partly in the camera view. Put it back on the infeed.
- **The engraving is faint:** check the laser calibration before changing the settings.
- **"Invert Color Recommended" appears:** this can be ignored for these cards.
- **Anything unsafe:** press the emergency stop and follow Abnormal Conditions in the Operate section.
