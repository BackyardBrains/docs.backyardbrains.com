I approve all four pages. I found no material bugs, and the earlier review's corrections hold up against the source at commit `9fd029c`.

| Page | Verdict | Material bugs |
|---|---|---|
| index.md | **APPROVE** | none |
| controls.md | **APPROVE** | none |
| channels-and-settings.md | **APPROVE** | none |
| open-and-review.md | **APPROVE** | none |

## What I checked
Source paths are relative to `SpikeRecorder-docs/`.

- **Record with nothing connected:** shows "No SpikerBox / Connect a SpikerBox to record" (`apps/spikerecorder/lib/main.dart:4033-4038`).
- **While recording:** Measure, File, Save and Pause are hidden. The SpikerBox button is still drawn but does nothing (`shell_top_bar.dart:400-443, 574-576`). The menu isn't built (`workspace_shell.dart:1039`). The tabs still switch (`workspace_shell.dart:38-40`).
- **Red border:** `recording_frame.dart` draws it and the app actually uses it (`main.dart:494`, `workspace_shell.dart:744`).
- **SpikerBox menu:**
  - Channels and Events appear only when a device is connected or a file is open.
  - The row reads "Device" once a board is connected.
  - Channels does nothing during recording (`workspace_shell.dart:1044-1078`).
- **Pause / GO LIVE:** shown only for a live source, and not on Events or while recording (`workspace_shell.dart:1373-1376`). When Save is shown it sits to the left of Pause, so "left of File" is right.
- **Playback bar:** absent on Events. The paperclip appears next to it only when the recording has photos (`main.dart:5809, 5834-5866`).
- **Close ×:** closes at once, drops unsaved changes and reconnects the previous board (`main.dart:3453-3472`). The app has no warning dialog for switching sources either, so "discarded without a prompt" is accurate.
- **Save button:** follows the change-tracking rules (`main.dart:2175-2206`). It shows in the review screenshot because Event 1 was added during capture. Hiding channels doesn't count as a change, which fits "hidden, not deleted".
- **Canceling the file chooser** leaves the source unchanged (`main.dart:4230`).
- **Measure readout:** in the active wiring, Signal uses `ClassroomSignalReadout` (`signal_workspace.dart:915, 1824-1828`). Each channel line shows RMS only. Count and Frequency appear only on lines for selected spike trains (`classroom_readouts.dart:107-169`). The page's RMS / Count / Frequency wording matches, and there's no 0 Hz row to ask for.
- **Channels panel:** each channel has a checkbox with "Enable channel N"; the last enabled channel can't be unchecked. It also has a color dot with a palette, a name field, and a "Signal:" row that opens the type card (`channels_panel.dart:157-296`).
- **Type chooser:**
  - It offers only the board's types, with Custom last.
  - Custom opens the Signal type card.
  - With fewer than two options, tapping opens nothing.
  - It is turned off while recording.
  - The label hides after 4 s and the open chooser after 8 s (`channel_type_tag.dart`).
  - The page deliberately doesn't state an order, which is right: the screenshot's order differs from the default list.
- **Settings:** Channel Width, Dark Mode, Electrical Noise (Off / 50 Hz / 60 Hz), an optional old-boards section, Support & FAQ, Bug Report, and "Ver. x" (`settings_panel.dart:427-485`, `notch_filter_control.dart:40`).
- **Classic link:** the version exists (`docusaurus.config.js:39`).

## Images compared with captions and alt text
- **01-start:** SpikerBox and Measure upper left, File and Record upper right, four tabs. Matches.
- **02-review-recording:** one green channel, 50 µV / 1 s scale, paused (Play icon showing), slider at 3:11 of 6:23, and the ×. The provenance file lists the EEG file as 3 channels, 383 s, with channels 2 and 3 hidden. That matches the caption and 6:23.
- **03-measure:** blue Measure button, two lines, a top bracket with grips, "2.78 s" and "69.0 µV". Matches the alt text. With no trains selected, the tile shows only RMS, as expected.
- **08-tablet-web:** narrow web layout with the same tabs and playback bar, plus the Event 1 flag and banner. Matches.
- **10-channel-types:** the newer tile chooser (Neuron, Plant, Heart, Eye, Brain with a check, Muscle, Custom) opened from the "Brain" label next to the handle. Matches the caption and the note that this is the 4.1.6 layout.

## Optional suggestions (not blocking)
1. **channels-and-settings.md:26:** "press the channel's **Signal** type" could say "press the type shown after **Signal:**". The row shows the type name (for example Brain) with a chevron, not the word "Signal" as a button.
2. **controls.md:32:** in a P300 session the SpikerBox button still takes presses while recording (`allowMenuWhileRecording`). This is a narrow edge case and fine to leave out.
3. **Measure section:** there's no explanation of why Save appears in the review screenshots (an event mark from capture). It doesn't matter for users.

## Limitations
- This was a reading of the code plus a look at the supplied screenshots. I didn't run the app, test hardware, or check native or iOS behavior.
- The screenshots are browser playback of 4.1.6. I didn't check the 4.1.5 chooser layout.
- Pinch directions (vertical changes amplitude, horizontal changes time) come from the explanatory comments in `time_span_zoom.dart:22, 541`. I didn't trace the gesture code.
- "Complete any save prompt" after Stop is generic. After Stop the app reports a failure if there is one, and shows where the file went only on desktop (`main.dart:4047-4052`). I didn't check each platform's save dialogs.
- I used the Watson rules already loaded at session start and the supplied `context.json`; I didn't fetch them again. I made no edits, wrote nothing to memory, and sent no messages.
