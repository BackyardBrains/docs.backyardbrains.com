---
id: spectrum
slug: /spectrum
title: Explore Spectrum
sidebar_position: 9
---

# Explore Spectrum

**Spectrum** shows the selected channel's waveform above a spectrogram. Time runs horizontally; frequency runs vertically. Color shows the strength of frequency content.

1. Open a recording or connect a SpikerBox.
2. Select the channel you want to examine and choose **Spectrum**.
3. Play the recording or watch the live signal. Compare waveform changes with the frequency pattern below.
4. Pause to inspect a section. Use the file position slider or drag the paused data to move through the recording.
5. Drag the horizontal divider to give the trace or spectrogram more room.

![EEG waveform above a spectrogram with frequency labels and a playback bar.](./images/05-spectrum.png)

*The EEG example from BYB's alpha-wave recordings. The waveform and spectrogram show the same selected channel.*

## Measure frequency content

Pause, turn on **Measure**, and drag to choose an interval. Adjust its top grips as needed. Spectrum reports average power in **Theta (4–8 Hz)**, **Alpha (8–13 Hz)**, and **Beta (13–30 Hz)** for every channel that is turned on. The table uses squared-voltage units such as **µV²**; the interval length appears under the bracket at the top. The spectrogram follows the selected channel, while the measurement table includes all enabled channels. Tap the readout tile to copy the results.

Move another section under the same measurement window to compare equal durations. Keep the channel, filter settings, and display scale consistent.

A persistent band can come from the biological signal, mains interference, or the recording setup. An alpha-band pattern alone does not establish whether someone's eyes were open or closed; use recorded event marks and experimental notes. Color alone is not a calibrated measurement. The power readout also depends on source calibration; this example WAV lacks calibration, so its displayed physical units are illustrative.
