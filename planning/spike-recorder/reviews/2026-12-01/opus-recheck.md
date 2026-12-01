**spectrum.md: APPROVE.** **detect.md: APPROVE.** Neither page has a material issue. I made no edits and sent no messages.

## spectrum.md: APPROVE

**The two wording fixes are correct:**
- **Interval length:** "the interval length appears under the bracket at the top" matches the current Measure tool. The old arrow has been replaced by a caliper bracket, and the length card sits under it (`packages/sr_ui/lib/src/tools/measure/measure_overlay.dart:315-339, 417`).
- **Channels:** "every channel that is turned on" and "the measurement table includes all enabled channels" match the code. The Spectrum readout has one row per channel in `session.drawnChannels` (`apps/spikerecorder/lib/signal_workspace.dart:933-945`). The spectrogram follows only the selected channel, as the page says.

**Image 05 is fixed:**
- It is the full app at 1440×1000, with no white bands and no dark line along the bottom edge.
- Nothing is cut off: the top bar (SPIKERBOX, Measure, Save, Open, Record), the zoom +/− buttons, the playback bar (3:16 / 6:23, ×) and all four tabs are complete.
- The EEG trace now has visible variation, including a large deflection near x≈1035, so it does support "compare waveform changes".
- The alt text matches: a waveform above a spectrogram, frequency labels 10/20/30/40, and a playback bar. The caption is also accurate: it shows an EEG example with a single channel shown in both views.

**Optional:**
- The capture shows an **EVENT 1** flag and the Save disk. The page describes the example as a WAV, and WAV files carry no events (`file_marks_writer.dart:53`). So the mark was probably added while capturing, and the Save disk is showing because of that unsaved change. The page also tells readers to rely on "recorded event marks", so someone could read this flag as an experimental mark such as eyes closed. Either recapture without the mark, or add to the caption: "EVENT 1 is an illustrative mark, not part of the original recording."

## detect.md: APPROVE (new icon wording)

- **Add spikes (the spike icon with a +):** the button draws `SpikeSymbol(add: true)` with the label 'Add spikes', and only appears while fewer than two trains exist (`shell_top_bar.dart:672-687`, and the compact-screen version at `746-759`). Image 04 shows this icon at the top, highlighted while the editor is open.
- **Average (stacked-waveform icon):** the button draws `AverageIcon` with the label 'Average' (`shell_top_bar.dart:689-700, 762-768`). The image shows the stacked-windows-with-waveform icon.
- **The colored train button, Spike 1 or Spike 2:** on wide screens these are round icon buttons drawn in the train's color, labeled with the train's name and opening its editor (`shell_top_bar.dart:656-670`). The names are generated automatically as "Spike N" (`main.dart:1630-1647, 2013-2015`), and users cannot rename them, so naming "Spike 1/Spike 2" is safe.

**Optional:**
- On compact screens the train buttons move out of the top bar into a row inside the canvas (`shell_top_bar.dart:657, 727`). "The colored train button" still covers that case, so no change is needed.
- Image 04 has no train button because the first train has not been applied yet. The text doesn't claim one appears there, so this is fine.

## Limitations
This was a code and image review only. I didn't run the app or rebuild the site. I'm relying on the provenance, build and link checks you reported, and on the hook-loaded Watson packet (status ok, not truncated). I didn't open `context.json` separately, and nothing in this review depended on it.
