# fucci_tools

An ImageJ/Fiji toolset for manually tracking cells that express **Fucci cell-cycle reporters** in time-lapse sequences. You can optionally track a **primary cilium** for each cell at the same time, for example with Arl13b-Cerulean.

You click on a nucleus in each frame. The toolset then:

- measures the mean intensity of every channel in a circular ROI centred on your click
- moves to the next frame and builds a cropped "substack" that follows the cell
- records mitoses and keeps the mother and daughter (`a`/`b`) tracks linked
- optionally measures a cilium that you draw by hand: its length, Feret diameter, straightness, skewness, kurtosis, angle, and distance to the nucleus

Tracks can then be plotted (single tracks, montages, interpolated means with confidence intervals), re-measured, or exported to [MTrackJ](https://imagescience.org/meijering/software/mtrackj/).

## Installation

1. Copy `Fucci_Tools.ijm` into `Fiji.app/macros/toolsets/`.
2. Copy `fucci_tools_profile.txt` into `Fiji.app/macros/`, then edit it to match your data (see [Configuration](#configuration)).
3. Restart Fiji. Click the `>>` (More Tools) button at the right-hand end of the toolbar and choose **Fucci_Tools**.

## Toolbar

| Tool | What it does |
|---|---|
| **Initialize** | Loads `fucci_tools_profile.txt` and opens a dialog for the acquisition parameters (time step, scale, ROI diameter, channel mapping, display channels, crop size, cilia tracking). It sets the LUTs and resets the track counter. Run this first on the open image. |
| **Interactive Measure** | The main tracking tool. Each click on a nucleus measures all channels, adds a row to `<image>_Tracking Table`, updates the `Substack` crop and moves to the next frame. If cilia tracking is on, it switches to a polyline and asks you to trace the cilium. Press OK without drawing to skip. |
| **Add Track** | Finishes the current track and starts a new one. It renames `Substack` to `Track_<n>_Substack` and returns to frame 1. |
| **Add Mitosis** | Records a division at the current frame and position. Tracking continues as daughter `a`, shown with a red overlay, and the rows are marked `Mother? = 0`. |
| **Switch Daughter** | Returns to the mitosis frame and highlights where it happened, so you can track daughter `b` (yellow overlay). |
| **Normalised Intensity Plot** | Plots channel intensities and/or cilia length from a Results table. You choose mothers, daughters or both. The plot types are Single, Montage, Interpolated Mean, Interpolated Cilia Length, and Interpolated Fucci with Cilia Overlay. If no `Results` table is open, it asks you to pick a tracking table. |
| **Reanalyze** | Re-measures channel intensities at the X/Y/Frame positions in an open `Results` table, for example after changing the ROI diameter or on a processed copy of the stack. It writes a new tracking table and saves a copy of the input as `Results.csv` next to the image. |
| **Parse to mdf2** | Converts the open `Results` table into MTrackJ format, with mothers in cluster 1 and daughters in cluster 2. The output goes to the Log window. Save it with an `.mdf` extension. |

## Typical workflow

1. Open a multichannel time-lapse hyperstack.
2. Click **Initialize** and check the parameters.
3. Select **Interactive Measure** and click on a cell in each frame.
   - When the cell divides, click **Add Mitosis** and keep tracking daughter `a`.
   - Click **Switch Daughter** and track daughter `b` from the mitosis frame.
   - Click **Add Track** to start the next cell.
4. Save `<image>_Tracking Table` (*File › Save As…*) as `.csv`.
5. Plot it with **Normalised Intensity Plot**, or export it with **Parse to mdf2**.

To re-measure saved tracks, open the image and the saved table (as the `Results` table), run **Initialize**, then click **Reanalyze**. The tool warns you if the image title doesn't match the table's `Image_ID`.

## Output columns

| Column | Meaning |
|---|---|
| `Image_ID` | Image title |
| `Track` | Track ID: `1` for a mother, `1a`/`1b` for its daughters |
| `Mother?` | `1` for a mother track, `0` for a daughter |
| `Frame`, `X`, `Y` | Clicked position, in pixels |
| `Ch1_Mean` … `Ch5_Mean` | Mean intensity in the nuclear ROI for each stack channel (`0` if the channel is absent) |
| `Cilia_COMX`, `Cilia_COMY` | Centre of mass of the drawn cilium |
| `Distance_to_Cilia_(um)` | Shortest distance from the click to the cilium skeleton |
| `Length`, `Feret`, `Straightness`, `Kurt`, `Skew`, `Angle` | Cilium shape measurements |

## Configuration

`fucci_tools_profile.txt` sets the defaults for the dialogs:

```
pro_time_step = 20             # minutes between frames
pro_scale = 0.42               # µm per pixel
pro_number_channels = 4        # number of channels in the stack
pro_channels = Cyan,Green,Red,Magenta,Grays   # LUT for each role
pro_channel_order = 12304      # stack channel for Cyan,Green,Red,Far-red,Brightfield (0 = absent)
pro_view = 11000               # channels shown while tracking (1 = on)
pro_norm = 11111               # normalise each channel when plotting (1 = yes)
pro_crop = 50                  # substack crop size in px
pro_track = true               # track cilia
pro_track_step = 1             # cilia tracking interval (currently unused, see below)
pro_view2 = 10000              # channels shown while drawing the cilium
pro_diameter = 10              # nuclear ROI diameter in px
```

Each setting is read **by its key name**, so:

- lines can be in any order, and spacing around `=` doesn't matter
- blank lines and anything after a `#` are ignored, so you can add comments (the example above is a valid profile)
- any setting you leave out keeps its built-in default
- an unknown key or a non-numeric value is reported in the Log window and ignored
- Windows line endings are fine

Keep the digit settings (`pro_channel_order`, `pro_view`, `pro_view2`, `pro_norm`) as plain digits. Leading zeros, as in `0101`, are kept.

## Example data

The repository includes a test dataset, which matches the bundled profile:

- `Arl13bCerulean-Fucci2a_Test_Stack.tif`: a 4-channel time-lapse (about 100 MB)
- `Arl13bCerulean-Fucci2a_Example_Results.csv`: tracking results for that stack
- `Arl13bCerulean-Fucci2a_Example_Tracking.mdf`: the same tracks in MTrackJ format

## Known limitations

- The image needs to be a hyperstack with channels and frames. Initialize removes any spatial calibration and uses `pro_scale` instead.
- Up to 5 channels are supported.
- When cilia tracking is on, you are asked for a cilium at **every** click. The `pro_track_step` interval isn't currently applied.

## License

MIT © 2020 Richard Mort. See [LICENSE](LICENSE).
