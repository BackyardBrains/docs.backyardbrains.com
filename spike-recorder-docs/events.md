---
id: events
slug: /events
title: Events and averages
sidebar_position: 8
---

# Events and averages

Event marks identify moments such as a stimulus, a movement, or the start of a trial. They provide reference times for comparing the signal before and after something happened.

## Add a mark

With a device connected or a file open, press a number key from **1–9** to place that event. For live data, the mark goes on the newest sample. With a file, it goes at the current play position whether playing or paused. For precise placement, pause and move to the time you want to label.

For named events, open **SpikerBox → Events**. Use **New event** to add a label, and edit the names and colors to fit your experiment. The on-screen event controls let you place marks without a keyboard. Use Signal for this workflow; the on-screen event button also appears in live Spectrum. Number keys work across the workspaces.

![An event marker on a saved EEG recording, with the Save disk visible.](./images/06-event-and-save.png)

*This event was added while preparing the example. The Save disk indicates unsaved changes.*

## Keep your marks

During recording, marks within the recorded interval are included when you Stop and save. For an opened file, press **Save** and complete the save step. A visible marker alone does not prove it was written to the file. Closing with × or switching sources discards unsaved marks without asking.

## Compare waveforms in Events

1. Add event marks at the moments you want to compare, or open a recording that contains them.
2. Select **Events** at the bottom.
3. Press an event entry to show or hide its average. On a narrow phone screen, use the information button to open the list.
4. Compare the waveforms around the event time. Use the **SD** control to show or hide standard deviation, which describes variation among the contributing waveforms.
5. Use **Copy** in the events list to copy the graph as a picture. Adjust time and amplitude to inspect the response; use Measure for an interval within the average.

![Events workspace showing an average aligned to an event added to the EEG example.](./images/07-events-analysis.png)

*An illustration of event alignment, not evidence of a repeatable response. A useful experimental average needs repeated, consistently timed trials.*

Events lists averages around **event marks only**; spike trains selected in Spike do not appear here. Only entries with contributing waveforms are listed. If you see “No events yet,” add marks. “Not enough signal around these events for an average” means the marks lack surrounding samples; choose times farther from the recording’s edges. Check that the intended channel is enabled and its event entry is selected. To select neuronal spikes by amplitude, use [Spike](./detect.md).
