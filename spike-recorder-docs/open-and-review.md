---
id: open-and-review
slug: /open-and-review
title: Open and review
sidebar_position: 5
---

# Open and review a recording

You do not need a connected SpikerBox to explore a saved recording.

1. Press **File**, the folder at the upper right.
2. Select a recording in the desktop/browser chooser or tap a recording in the mobile list.
3. Use **Play/Pause** in the playback bar.
4. Move the **position slider** to the part of the experiment you want to inspect. You can also drag a paused trace sideways.
5. Adjust time and amplitude with the + / − controls or touch gestures.

Opening a file switches away from the live device. Canceling the chooser leaves the current source in place. Save edits before closing the recording or switching sources; unsaved edits are discarded without a prompt.

![A saved EEG recording paused in Signal, with position slider and Play button.](./images/02-review-recording.png)

## Measure an interval

1. Pause near the section of interest and press **Measure**. The button turns blue.
2. Drag across the plot to draw an interval.
3. Read its duration at the bracket across the top and the signal measurements below it. **RMS** (root mean square) describes amplitude over the interval; it is not a single peak's height. When selected spike trains are present, their **Count** and **Frequency** report spikes in the interval and their rate in Hz. This is not the signal’s dominant frequency; use Spectrum for frequency content.
4. Drag either grip at the ends of the top bracket to adjust that edge.
5. Drag the paused trace sideways to move another trial under the same window. The window stays on the screen and the measurements update for the data beneath it.
6. Tap or click the **measurement readout tile** to copy the measurements. Press **Measure** again to clear the window and turn the tool off. Turn it on again and drag to draw a new interval.

![EEG interval measurement with a blue Measure button, two boundary lines, top bracket grips, duration, and RMS readout.](./images/03-measure.png)

*The grips adjust the interval without redrawing it. Tapping elsewhere on the trace does not clear the measurement.*

Read the displayed units; calibration depends on the source. The example WAV lacks calibration, so its displayed microvolt value is not a verified physical measurement. Measure also works in Spike, Events, and Spectrum, with results appropriate to each workspace. Events has no playback bar or file-scrubbing gesture.

## Continue the analysis

- [Select spikes](./detect.md) by amplitude.
- Add [event marks](./events.md) for stimuli or moments in the experiment.
- Explore [Spectrum](./spectrum.md) for frequency content.

Changing the view does not make a new recording. Use the **Save** disk when it appears to preserve edits.
