---
id: channels-and-settings
slug: /channels-and-settings
title: Channels and settings
sidebar_position: 6
---

# Channels and settings

## Choose channels

Open **SpikerBox → Channels**. Use each channel's checkbox to show or hide it, its name field to rename it, and its color dot to change its color. At least one channel must remain enabled.

For a new recording, enable the channels you need **before Record**. The enabled channels at the start determine what is recorded; setup controls are unavailable during recording. In an opened recording, hiding a channel does not erase its recorded samples.

## Choose a signal type

From the waveform, tap a channel's colored handle, then tap the small signal-type label that appears beside it. Choose from the types offered for your source, such as **Muscle**, **Heart**, **Brain**, **Eye**, **Neuron**, and **Plant**. **Custom** opens the Signal type card for filter settings. Brain is EEG, Heart is EKG, Eye is EOG, and Muscle is EMG. A source with fewer than two quick choices does not open a chooser.

The latest test build shows these choices as picture tiles. The public 4.1.5 app has an earlier chooser layout; the sequence of taps is the same. The small label and chooser disappear when left alone.

![The channel-type chooser open beside the EEG trace.](./images/10-channel-types.png)

*Choose the type that matches the experiment. Changing the label does not turn one kind of biological recording into another.*

You can also open **SpikerBox → Channels** and press the channel's **Signal** type. This opens its **Signal type** card. Presets apply their filter settings; **Custom** lets you set low and high cut-off frequencies. Close the card to return to the channel list.

Filters reduce frequencies outside the chosen range. Start with the preparation in your [device's guide](/#choose-your-device). Record filter choices that matter to your experiment. Changing the display scale only magnifies the view; it does not repair noisy electrode contact.

## Select a channel for analysis

Select the intended channel by its handle before setting a threshold or adding a spike train. Spectrum shows the selected channel's frequency content. Check the channel and units before comparing results.

## App settings

Open **SpikerBox → Settings** for Channel Width, Dark Mode, electrical-noise filtering, Support & FAQ, Bug Report, and the app version. The notch choices are **Off**, **50 Hz**, and **60 Hz**. Choose the mains frequency appropriate to your recording environment, or Off when no notch is needed. Use the displayed version when reporting a problem.

Use **SpikerBox → Events** to manage event labels, separately from the Events analysis workspace.
