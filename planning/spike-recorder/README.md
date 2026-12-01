# Spike Recorder guide source record

Keep this record with the software guide. It identifies the app and code behind the instructions, preserves screenshot originals, and shows what needs review when the app changes. Greg requested this on October 13, 2026.

## Current baseline

- Current guide refreshed from [app source 9fd029c](https://github.com/BackyardBrains/SpikeRecorder/tree/9fd029c30ddde05f345f873e3aa7976345206c1e), the latest main when checked on December 1, 2026.
- [December 1 publication record](publication-2026-12-01.json) pins source files, web JavaScript, original screenshots, and Drive sample hashes. Captured app: test web 4.1.6 at that exact commit, verified by deploy_stamp.json. Public app at capture: 4.1.5 at f1119be. The guide explicitly distinguishes the newer channel chooser from the public app’s earlier layout.
- Eleven Current pages; Classic stays unchanged. Old [October 13 record](publication-2026-10-13.json) and captures are preserved.
- EEG source: Drive `1Wr-ANhP1Ay0nkk8W-Ms6qdLx10e0KwV5`, `eeg/alpha_wave/BYB_Recording_2015-07-26_21.47.25.wav`, 3 channels, 3333 Hz, 383.0723 s. Only channel 1 shown, Brain selected. A demonstration Event 1 was added during capture. Its companion event text was inspected but NOT imported; no claim is made that our selected interval corresponds to those original marks.
- Neuron source: Drive `1_bQJWgKHo-rZTv7jYYsGsoehSguutHe-`, `neurons/rate_coding/BYB_Recording_2022-01-13_13.18.29.wav`, mono, 10000 Hz, 47.1308 s.
- Neither WAV supplies physical calibration. Displayed voltage is the app's placeholder, not verified biological voltage. The guide says this explicitly.
- Raw recordings remain private working data; only app screenshots are published. Drive originals were not modified. Download names for the checker are `eeg-alpha.wav` and `neuron-rate.wav`.
- All eleven pages were approved by Opus after corrections. The [validation record](reviews/2026-12-01/validation.json) pins the final page hashes and links each page to its completed review; browser, link and build results accompany it. The later recheck supersedes the initial Spectrum rejection. Only completed review results count as approval.

## Refresh the guide with a software release

1. Identify the exact released app version, platform, and build. Record the deployed source revision when the release pipeline provides it.
2. Compare the release source against the previous record. Run the checker below and review the release diff, including files added or renamed. The checker covers selected files, not every possible source of a user-facing change.
3. Recheck the affected controls and workflows in the actual release. Update wording, platform notes, captions, and screenshots together. A changed file is a review signal, not proof the corresponding screenshot is wrong.
4. Capture new originals in a new dated folder. Preserve the old folder. Record the sample, viewport, permissions, steps, build identifiers, and limitations. Keep screenshot annotations separate from original pixels.
5. Verify connect → record → stop/save → reopen on each supported platform. Browser resizing does not replace native-device checks.
6. Update the current baseline link here, preserve the old manifest, and commit the guide, images, and source record together. Keep Classic tied to the older app.

## Check for changes

From any directory, using a local checkout of the release being documented:

```sh
python3 /path/to/docs/planning/spike-recorder/check_sources.py \
  --source /path/to/SpikeRecorder \
  --web-build /path/to/published/web/dev \
  --samples-dir /path/to/downloaded/samples
```

`--web-build` is optional. When supplied, the checker compares the deployed `main.dart.js`, version metadata, and saved screenshot hashes. It never writes to the app or updates the baseline automatically. The screenshots are checked even without `--web-build`. Drive sample bytes are checked only when `--samples-dir` is supplied.

The default record is the [December 1 publication record](publication-2026-12-01.json). The October record remains available with `--record`. It maps the published pages, adds the verified SpikerBox menu screenshot and source files, and records wording corrections. Use `--record /path/to/new/manifest.json` for a later one. Exit status 0 means the tracked comparisons match, 1 means changes need review, and 2 means the check could not complete. A match is not an end-to-end test of the release.

## Earlier screenshot capture recipe (October 13)

Start a fresh browser session at the app URL recorded in the manifest. Open the repository's `spike_recorder_sample.nwb`. It is a real sample supplied by Stanislav; its repository path, provenance link, and hash are recorded. Do not overwrite the input file.

These recipes describe the states actually captured. They are not a script that promises pixel-identical results: playback timing and selection positions can change between releases.

| Original | State and capture steps |
| --- | --- |
| `01-start.png` | Open the app at 1440 × 1000 without hardware or a file. Wait for the start prompt and all controls. |
| `02-review-recording.png` | Use File to open the sample. Pause near 7 seconds. Adjust the displayed amplitude scale to 0.5 mV and time scale to 0.5 s. Show the position slider and Play control. |
| `03-measure.png` | From the paused Signal view, select Measure and drag across the waveform. This capture shows 1.98 s and 15.5 µV RMS. Recheck the values after any recapture; do not retain the old numbers automatically. |
| `04-detect.png` | Select Detect, play the recording, and move the right threshold handle near the signal baseline. Capture during playback with the dashed threshold and waveform visible. This capture shows about 9 seconds, a 0.5 mV scale, and a 0.2 s time scale. |
| `05-spectrum.png` | From the paused sample near 7 seconds, select Spectrum. Wait for the waveform and spectrogram to draw. |
| `06-event-and-save.png` | After threshold selection, return to Signal and press 1. Capture the Event 1 marker and the disk-shaped Save control. The screenshot shows unsaved edits; it does not prove that saving succeeded. |
| `07-events-analysis.png` | Open Events after threshold selection and event marking. Show the train list and average with standard deviation. This capture lists CH 1 (38) and event 1 (0). Counts depend on the selection and playback interval. |
| `08-tablet-web.png` | Return to Signal and resize the same browser to 820 × 1180. Capture the responsive layout. Label it tablet-sized web, never native iPad. |

The original capture used Playwright with the app's accessibility controls, keyboard input, and pointer drags. Flutter's semantics overlay intercepted some ordinary automated clicks; dispatching click events to the corresponding accessible control invoked the app's own handlers. No app UI or waveform was replaced. All original PNGs were visually inspected.

## October 13 checks completed and still needed

Completed: real sample playback, interval measurement, threshold selection, event marking, the Save control's appearance, Events, Spectrum, and responsive web capture. The screenshot reference page passed desktop and mobile layout checks, light/dark checks, eight-image loading, callout toggling, and navigation checks with no JavaScript errors; results are preserved in `guide-validation.json`.

Still needed: a connected SpikerBox and live signal; Record changing to Stop with the recording clock; actual completed save/reopen flows; Chromebook's real permission window; native iOS/iPadOS and Android recordings lists. Record those as new evidence when available. Do not infer them from these browser screenshots.

## Published guide maintenance

- Current Markdown and image copies: `spike-recorder-docs/`.
- Frozen older guide: `spikerecorder_versioned_docs/version-classic/`.
- Version setup: `docusaurus.config.js`, `spikerecorder_versions.json`, and `sidebarsSpikeRecorder.js`.
- Visible version links: `src/components/SpikeRecorderGuideNav/`. It uses Docusaurus version metadata, preserves matching pages, and falls back to the version start page.
- Shared site navigation: `plugins/shared-docs-navigation/` reuses the resolved main sidebar and inserts each version’s guide under Software → Spike Recorder. `src/hooks/useSharedDocsSidebar.js` chooses the active version (Current outside the guide). Desktop and mobile use the same tree; the mobile control is `src/components/DocumentationMenu/`. Recheck the pinned Docusaurus sidebar converter when upgrading.
- Supplemental original: `captures/2026-10-13-publication/09-spikerbox-menu.png`, verified by clicking the real deployed app's SpikerBox control.
- Keep the published copies byte-identical to their originals; preserve old capture records when refreshing. Review the publication record's corrections before reusing captions from earlier capture sets.

## December 1 capture recipe

Use a fresh browser at the recorded `/dev/` URL, 1440 × 1000 (tablet: 820 × 1000). Enable Flutter accessibility for control labels. Open the downloaded WAV through the app’s own File chooser, and let the app convert it. No synthetic UI or waveform pixels are used. Chromium ran with software rendering under Xvfb. Browser and display captures were checked for omitted layers; incomplete captures were discarded. Cycling emulated device scale 1 → 1.01 → 1 forced cached layers to repaint before the final display captures, at the original scale.

For EEG, pause, hide channels 2 and 3, select Brain for channel 1, and use the playback bar to inspect the recording near 3:11, then move to about 3:16 to bring the new event mark into view. Set the amplitude display to 50 µV. Capture Signal, draw a Measure interval with its top grips, and capture Spectrum. Add a demonstration Event 1 at the playback position, capture Signal and Events, then resize for the tablet view. For the channel chooser image, tap the handle and its label and capture the open tiles before the auto-hide timeout.

For neurons, open the second WAV in a fresh session, pause, select Spike and Add spikes. Set the editor's amplitude/time view and band handles to show actual detected spikes. Capture the complete editor, including Done and the trash control. Preserve raw screenshots without retouching.

Limitations: no connected hardware, USB permission dialog, live record/stop, or native mobile flow was exercised on this Linux server. Those steps are source-checked, not claimed as hands-on tests.
