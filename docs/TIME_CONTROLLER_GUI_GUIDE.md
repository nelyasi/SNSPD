# ID Quantique Time Controller (ID1000) — GUI study guide

A tour of every part of the Time Controller GUI, captured on 9 December 2026 with the ID1000 at
`169.254.222.110` (device `ID1000-2526010T020`, Time Controller 1.12.2, application 1.14.8.0).

Every control in the GUI just sends **SCPI commands** to the device. Where the command is known (seen in
the SCPI Console, the `Examples/` folder or the notebooks), it is given next to the control as `CODE`.
Learning the GUI and learning SCPI is therefore the same thing. The notebooks in this repo do exactly
what you would do by hand in the GUI.

**Suggested order for studying:** 1 → 2 → 3 → 4 → 7 (the measurement path), then 5–6 (saving),
8–10 (generators and outputs), 12 (SCPI Console), and finally the menus and dialogs 13–15.

---

## The big picture

```
SNSPD pulse ─► input (Start, 1–4) ─► discriminator ─► delay ─► combiners ─► histograms / counters / timestamps
               threshold, edge,       (fires when     DELA1-4   TSCO1-24     HIST1-4, COUNter, RAW1-4
               coupling, enable       the threshold   STAR:DELA
                                      is crossed)
generators GEN1-8, RECord ─► outputs OUTP1-4 (front-panel pulses) and acquisition timing
```

The window has three tabs: **Time-to-digital converter** (measuring), **Delay / pattern generator**
(making pulses) and **SCPI Console** (the command log).

---

## 1 · Time-to-digital converter tab, overview

![Overview](gui/01_tdc_overview.png)

* **Left column:** what is measured (channels, histogram settings, acquisition, saving).
* **Right column:** the result: the start-stop histogram (or the Counters tab) and the cursors.
* **Bottom right:** **Recalibrate** re-runs the timing calibration (`DEVIce:SAMPling:RECAlibrate`, needed when the
  input status reports error 1, see `Examples/Python/Inputs_status`). The **green dot** means connected; click it to
  open the connection Settings (section 14).
* **Title bar:** the device or IP you are connected to.

## 2 · Channels configuration

![Channels configuration](gui/02_channels_configuration.png)

One row per input: **Start** and **Input 1–4**. A greyed-out row is a disabled channel.

| Control | Meaning | SCPI |
|---|---|---|
| Toggle | Enable or disable the input | `STARt:ENABle ON`, `INPUt1:ENABle OFF` |
| Threshold (mV) | Discriminator level: an event is time-tagged when the pulse crosses it. Too low counts electronic noise; too high misses pulses. `dark_counts.ipynb` finds the best value (middle of the plateau). | `STARt:THREshold 0.15V` (the GUI shows mV, SCPI uses V) |
| Edge ⎍ / ⎎ | Trigger on the rising (left) or falling (right) edge. Use rising for positive pulses. | `STARt:EDGE RISing` / `FALLing` |
| Shaper | Switches the input pulse shaper on or off. In SCPI this is probably the `SELEct` setting (`UNSHAPED` in the default config). | `INPUt1:SELEct UNSHAPED` (probably) |
| Delay ⓘ + unit | Fixed delay added to this channel (ps … ms), to line up cables of different length. The HBT notebook uses it to put τ = 0 in the middle of the histogram. | `STARt:DELAy 0`, `DELA1:VALUe 0` |
| Frequency (Hz) | Live count rate of the input, averaged over the counter integration time (1000 ms in your setup). With the cap on this is your **dark-count rate** (~10 Hz on Start). | `STARt:COUNter?`, `STARt:COUNter:INTEgrationtime 1000` |

Coupling (AC/DC) is not shown in this panel; set it with `STARt:COUPling DC`.

## 3 · Histogram settings

![Histogram settings](gui/03_histogram_settings.png)

| Control | Meaning | SCPI |
|---|---|---|
| Min | Start of the histogram axis (0 ps). | `HIST1:MIN 0` |
| Max | End of the axis = bin count × bin width (here 10 000 × 100 ps = 1000 ns). | — |
| Bin count | Number of bins (up to 16 384). | `HIST1:BCOUnt 10000` |
| Bin width | Width of one bin. The smallest possible value is 100 ps in *High Speed* mode and 1 ps in *High Resolution* (section 14). | `HIST1:BWID 100` |
| Refresh time | How often the plot is redrawn (0.1 s, 0.5 s, 1 s, or only at the end of the acquisition). Display only. | — |

## 4 · Start-stop histogram, plot and cursors

![Histogram plot and cursors](gui/04_histogram_plot_and_cursors.png)

**Histograms 1–4** (tick to show). Each one records the time from an event on its **Start channel** to the
following event on its **Stop channel**. This is the time-difference histogram behind any coincidence
or HBT measurement (`Start → Input 1` is your g⁽²⁾ setup).

| Control | Meaning | SCPI |
|---|---|---|
| Start channel / Stop channel | Which inputs give the reference (start) and the stop of each histogram. | `HIST1:REF:LINK STAR`, `HIST1:STOP:LINK TSCO5` (TSCO5 = Input 1 after its delay) |
| Autocorrelation mode | Start and stop are the same channel: the delay between successive events on one detector. `dark_counts.ipynb` uses it for the afterpulsing check. | `HIST1:REF:LINK STAR` + `HIST1:STOP:LINK STAR` |
| Plot tools (right edge) | ✋ pan, 🔍 zoom, ⤢ fit to data, ⚙ plot options. The unit box under them sets the x-axis unit. | — |

**Cursors A–E** integrate the counts between *Min* and *Max* of the chosen histogram. This is the GUI
version of the "signal window" (|τ| ≤ 1 ns) and "background window" in `hbt_g2.ipynb`:
g⁽²⁾(0) ≈ counts per bin in a window at τ = 0 ÷ counts per bin in a window far away.
The **Center** button moves a cursor to the middle of the view; *Display* shows it on the plot.
Scroll the table right for the second *Count* column.

## 5 · Acquisition and saving

![Acquisition and saving](gui/05_acquisition_and_saving.png)

| Control | Meaning | SCPI |
|---|---|---|
| Run / Stop / Clear | Start and stop the acquisition, empty the histograms. | `REC:PLAY`, `REC:STOP`, `HIST1:FLUSh` |
| Progress | Elapsed fraction of the acquisition time. | `REC:STAGe?` |
| Acquisition time | Length of one acquisition. The **RECord** generator opens this time window. | `REC:DURation 1000000000000` (ps = 1 s) |
| Before acquisition: Clear | Empty the histograms before each run. | — |
| After acquisition: Beep / Stop | Beep at the end; stop after one run (unticked = repeat). | — |
| Saving options | Folder (`Documents\ID1000-…` by default); **Histogram** tab: save on/off, file name, overwrite or append. | — |

## 6 · Saving timestamps

![Saving timestamps](gui/06_saving_timestamps.png)

Instead of a histogram you can store **every single time tag** (offline analysis, e.g. g⁽²⁾ with any bin
width afterwards). *Include start index* adds the number of the start event; *Format* is Text or a binary format.
In Python this goes through the DataLinkTarget service (`Examples/Python/Timestamp_acquisition`).

## 7 · Counters tab

![Counters tab](gui/07_counters_tab.png)

Live count rates, the quickest way to see what is happening.

| Control | Meaning |
|---|---|
| Displayed counters | Single channels (Start, 1–4) and **coincidences** between inputs: `1/2` = events on 1 and 2 within the coincidence window, up to `1/2/3/4`. |
| Integration window | Averaging time of each reading (here 100 ms). |
| Coincidence window | Maximum time difference for two events to count as coincident (here 10 ns). Accidental coincidences ≈ R₁·R₂·window. |
| Counters history | Length of the time plot (10 s). |
| Counters rounding | Number format of the big read-out. |

The big coloured numbers are the latest readings; the plot below shows them over the last *history* seconds.

## 8 · Delay / pattern generator tab: generators

![Generators](gui/08_delay_pattern_generators.png)

The ID1000 can also **make pulses**: four generators (`GEN1`–`GEN4`), each with a trigger and a pulse pattern.

| Control | Meaning | SCPI |
|---|---|---|
| Trigger: Internal + Period | Free-running: one trigger every period (here 1 µs = 1 MHz). | `GEN1:TRIG:ARM:MODE`, `GEN1:PPER` |
| Trigger: External | Triggered by an input (*Source*) on the chosen *Edge* above *Threshold*. Use it to delay or reshape a detector pulse, or to gate on a laser sync. The *Frequency* shows that input's rate. | `GEN1:LINK DELA1` |
| Type | **Clock** (continuous), **Single pulse** (one per trigger) or **Multiple pulse** (a train). | `GEN1:PNUM 1` / `INF` |
| Delay, Pulse width | Delay after the trigger and length of the pulse. | `GEN1:TRIG:DELA`, `GEN1:PWID` |

![Pattern types](gui/11_pattern_type_options.png)

## 9–10 · Outputs 1–4

![Outputs](gui/09_generator_outputs.png)
![Outputs 3 and 4](gui/10_outputs_3_4.png)

Front-panel outputs. Each output sends a signal (usually a generator) out of the box.

| Control | Meaning | SCPI |
|---|---|---|
| Enable | Output on or off. **Outputs 1 and 2 are on in these screenshots**: check that this is intended if nothing is connected to them. | `OUTP1:ENAB ON` |
| Source | What is sent out (Generator 1–4, …). | `OUTP1:LINK TSCO1` |
| Voltage | Logic level: **NIM** (fast negative) or TTL. Match it to the instrument it drives. | `OUTP1:MODE NIM` |
| Delay ⓘ | Extra delay on the output. | `OUTP1:DELAy 0` |
| Shaping: Enable, Pulse width | Re-shape the output pulse to a fixed width. | `OUTP1:PULSe ON`, `OUTP1:PULSE:WIDTH` |

`Examples/SCPI/tc_as_delay_generator_for_input1.txt` and `tc_as_trigged_pulse_train_generator.txt` show complete
generator set-ups.

## 12 · SCPI Console

![SCPI Console](gui/12_scpi_console.png)

**The best learning tool in the GUI.** Every command the GUI sends is logged here with the device's answer
(`Value set to …`). Change something in the GUI, then look here to see the SCPI command for it.

* Type a command in the box and press **Send**. A command ending in `?` is a query, e.g. `STARt:COUNter?` or
  `DEVIce:RESolution?`.
* The folder button loads and runs a script of commands, such as the `.txt` files in `Examples/SCPI/`.
* The block shown here (`HIST4:STOP:LINK TSCO8`, `RAW4:REF:LINK STAR`, `REC:DURation …`,
  `DEVIce:RESolution LOWRES`, `DEVIce:SYNC INT`) is the GUI loading its configuration at connect.
  `DEVIce:RESolution:BWIDth? LOWRES → 100` and `… HIRES → 1` are the smallest bin widths (ps) of the two modes.

## 13 · File menu

![File menu](gui/13_file_menu.png)

* **New window:** a second GUI window.
* **Settings…:** the connection dialog (section 14).
* **Save settings / Load settings:** store or restore the whole GUI configuration in a file, e.g. one file per experiment.
* **Load last settings / Load default settings:** go back to the previous session or to the factory defaults
  (`Examples/SCPI/default_config.txt` shows what the defaults are).

## 14 · Settings dialog (connection)

![Settings dialog](gui/14_settings_dialog.png)

| Control | Meaning | SCPI |
|---|---|---|
| Device, Device IP, Connect | Choose the Time Controller and connect over the network (SCPI over ZeroMQ, port 5555). The green dot means connected. | — |
| Sync: Internal / External | Internal clock, or lock to an external reference clock (e.g. to share a time base with another instrument). | `DEVIce:SYNC INT` |
| Resolution mode | **High Speed** (`LOWRES`, 100 ps minimum bin, higher rates) or **High Resolution** (`HIRES`, 1 ps minimum bin, lowest jitter; check the input status for errors at high rates). | `DEVIce:RESolution LOWRES` |
| Safe delays: Coerce to safe delays | Rounds delays to values the hardware can apply safely. | — |

## 15 · About

![About](gui/15_about.png)

Software versions, and the device's own web page: **http://169.254.222.110:8080** (status and information on
the connected device).

---

## GUI and notebooks together

* The GUI and the notebooks talk to the same device. Both can be connected at the same time.
* The notebooks send `DEVIce:CONF:LOAD HISTO`, which replaces the configuration. The GUI may then still
  show old values until you reconnect it (green dot → **Connect**).
* `dark_counts.ipynb` → section 2 (threshold, frequency) and section 4 (autocorrelation).
  `hbt_g2.ipynb` → sections 2 (delay), 3 (bin width), 4 (start-stop histogram, cursors as windows) and 5 (RECord time).

## Quick SCPI reference (used in this repo)

| Block | What it is |
|---|---|
| `STARt`, `INPUt1`–`INPUt4` | Inputs: `ENABle`, `THREshold`, `EDGE`, `COUPling`, `COUNter?`, `COUNter:INTEgrationtime` |
| `DELA1`–`DELA8`, `STARt:DELAy` | Delays on the input paths |
| `TSCO1`–`TSCO24` | Combiners: route, gate or combine signals (`TSCO5`–`TSCO8` = Inputs 1–4 after their delays) |
| `HIST1`–`HIST4` | Histograms: `REF:LINK`, `STOP:LINK`, `MIN`, `BWID`, `BCOUnt`, `FLUSh`, `DATA?` |
| `REC` | RECord generator: acquisition window (`DURation`, `PLAY`, `STOP`, `STAGe?`) |
| `GEN1`–`GEN8` | Pulse generators |
| `OUTP1`–`OUTP4` | Front-panel outputs |
| `RAW1`–`RAW4` | Raw timestamp streams |
| `DEVIce` | `RESolution`, `SYNC`, `CONF:LOAD`, `SAMPling:RECAlibrate` |
