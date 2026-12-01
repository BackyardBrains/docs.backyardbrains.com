---
id: detect
slug: /detect
title: Detect spikes
sidebar_position: 7
---

# Select and inspect spikes

Open **Spike** at the bottom of the app. This workspace was called **Detect** in earlier versions. Use a neuron recording or a connected signal and select the intended channel.

## Inspect threshold crossings

Move the threshold handle at the right of the plot to a level that separates the waveforms of interest from smaller fluctuations. The view aligns completed waveform windows to threshold crossings.

The **Average** control (stacked-waveform icon) selects an average of the last 30 completed windows; turn it off to inspect one completed window at a time. If nothing appears, play the recording and check the threshold, channel, and amplitude scale.

## Select a spike train

1. Press **Add spikes** (the spike icon with a +) in the top controls.
2. In the spike editor, move the two threshold handles to bracket the amplitudes you want. The editor shows the running trace and marks detected spikes.
3. Adjust its time and amplitude scales to inspect the selection. Press the color dot beside the name to choose a color.
4. Press **Done** at the upper right to apply the selection. **Esc** or the system **Back** action also applies the changes. Tapping outside does not close the editor; to abandon a new selection, use its trash button.
5. Press the colored train button, **Spike 1** or **Spike 2**, to reopen that train's editor. The app supports up to two selected spike trains.

![Neuron recording in the spike editor, with two amplitude boundaries, detected-spike marks, color dot, red trash button, and Done.](./images/04-detect.png)

*Real neuron rate-coding data. An amplitude band is a selection rule, not proof that all selected waveforms came from one neuron.*

## Change or remove a selection

The red **trash** button beside Done removes the train, or discards a new selection. For an existing train, **Undo** is available briefly after deletion.

If two bands on the same channel overlap, the band you finish editing takes priority: the other band is shortened or removed if fully covered. Check both selections after an edit. A removal caused by overlap also offers Undo.

Selected spike trains appear with their colors in the recording. Use Measure to inspect the signal and available spike-frequency readouts over an interval. Use the **Save** disk on an opened recording to keep the selections.

Noise and movement artifacts can cross thresholds too. Compare the selected waveforms with the original signal and your experimental notes before interpreting them.
