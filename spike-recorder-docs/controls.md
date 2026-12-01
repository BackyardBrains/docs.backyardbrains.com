---
id: controls
slug: /controls
title: Know the screen
sidebar_position: 3
---

# Know the screen

Most of the screen is the waveform: time runs horizontally and signal amplitude runs vertically. The controls stay around its edges so you can change views without losing your place.

![An EEG recording open in Signal, with the selected green channel, amplitude and time scales, and a full-width playback bar.](./images/02-review-recording.png)

*One channel of the EEG example. The other two channels are hidden for this view, not deleted.*

## Main controls

| Control | What it does |
| --- | --- |
| **SpikerBox**, upper left | Opens Settings and, once a device is connected or a file is open, Channels and Events. Connect is available outside the native iOS app; it reads Device when connected. |
| **Measure**, tape-measure icon | Turns measurement on or off. The button turns blue while active. Draw an interval, then adjust its top grips. |
| **File**, folder at upper right | Opens the system file chooser on desktop/web or the recordings list on mobile. |
| **Record / Stop**, upper right | Starts recording a connected device; Stop finishes it and starts saving. The button stays in the same place. |
| **Save**, disk beside File | Appears when an opened recording has unsaved changes. |
| **Play / Pause**, in the playback bar | Plays or pauses an open file. The playback bar is absent on Events. |
| **Pause / GO LIVE**, coral button left of File | Pauses the live trace; GO LIVE returns to the newest signal. Hidden on Events and during recording. |
| **Position slider** | Moves through an opened recording. The bar shows current time and total duration. |
| **Close recording**, × at the right of the playback bar | Closes the file immediately and discards unsaved edits without a prompt. The previously connected board reconnects if available. |
| **Channel handle**, colored grip at the left of a trace | Selects or moves a channel. Tap it, then its signal-type label, to change signal type. |
| **Amplitude and time controls**, + / − | Change the visible signal height and time span. Read the units when comparing signals. |

While recording, Measure, File, Save, and Pause are hidden, and the SpikerBox menu is unavailable. You can still switch workspaces.

The paperclip beside a file’s playback bar opens experiment photos when the recording contains them.

With a paused trace, drag sideways to inspect another time. Drag a channel vertically to reposition it. On touch screens, pinch horizontally to change the time scale or vertically to change amplitude. The scale controls are also available without gestures.

## Four workspaces

| Tab | Use it for |
| --- | --- |
| **Signal** | Viewing a trace, marking events, and measuring intervals. |
| **Spike** | Viewing threshold-aligned waveforms and selecting spike trains with amplitude bands. |
| **Events** | Comparing averages aligned to marked events. |
| **Spectrum** | Viewing a spectrogram and measuring frequency-band content. |

**SpikerBox → Events** edits event labels. The **Events tab** displays analysis. The **Spike** tab was called **Detect** in earlier versions.

## On a smaller screen

The controls rearrange to fit. Close an open panel to return to the trace.

![The EEG recording in a tablet-sized web viewport, with the same workspace tabs and playback controls.](./images/08-tablet-web.png)

*Tablet-sized web view; native file and permission windows may differ.*
