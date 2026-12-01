# Opus review: detect.md, events.md, spectrum.md

I checked the three pages against the code at SpikeRecorder-docs `9fd029c`, following the code that actually runs rather than comments. I opened all four images (04–07) and compared them with their captions. I made no edits and sent no messages.

| Page | Verdict |
|---|---|
| detect.md | **APPROVE** |
| events.md | **APPROVE** |
| spectrum.md | **FIX** (one broken image and two wording errors) |

---

## detect.md: APPROVE

**What the code confirms:**
- **Esc, Back, tapping outside:** Esc and the system Back action both apply the edit (`spike_editor_dialog.dart:101-120`). Tapping outside does nothing (`main.dart:2002`).
- **Trash button:** on a new selection it discards it; on an existing train it deletes it (`main.dart:2024, 2038`).
- **Undo:** it is offered after a delete and after an overlap removal, and stays for 5 s (`main.dart:1697, 2067-2077, 1779`).
- **Overlap:** the train you just finished editing wins (`main.dart:2047-2056`).
- **Limit of two:** at most two trains (`main.dart:1899`).
- **Average:** on by default and averages 30 windows (`main.dart:1469, 5401-5403`).
- **Save:** adding or editing a train brings up the Save button (`_setSpikeTrains` calls `_noteChange`, `main.dart:1683`).

**Image 04 matches its caption:** it shows the SPIKE 1 editor with the magenta color dot, the red trash button, ✓ DONE, two dashed band handles on the right, and the detected-spike marks.

**Optional:**
- "Add spikes", "Spike 1/2" and "Average" are icon-only buttons; those names exist only as screen-reader labels (`shell_top_bar.dart:664-697`). Naming the icons would help, for example "the spike button with a +" and "the colored spike button for that train".
- A new selection opens with a band the app has already suggested (`main.dart:1953-1990`). Step 2 could say "adjust the suggested band".

## events.md: APPROVE

**The previous review's corrections, checked independently:**
- **Closing with × drops unsaved marks.** I read the close code itself, not just the comment (`main.dart:3453-3472`).
- **Switching sources warns first?** A comment at `main.dart:3460` mentions a "source-switch warning", but the active code has none: `_onSelectFile` just opens the new file (`main.dart:4213-4245`), and `_hasUnsavedChanges` is checked in only three places. So the page's "without asking" is correct and the comment is out of date. (A Drive/cloud open is *refused* while there are unsaved changes, `main.dart:2393`; that's too minor to document.)
- **Where a mark lands:** on live data, the newest sample; on a file, the right edge of the window, which is the play position (`event_mark_spot.dart:6-14, 31-40`).
- **Which entries are listed:** only event marks that have at least one contributing waveform, on channels that are on (`events_workspace.dart:1102-1104`).
- **Empty-state messages:** the text matches the app (`events_workspace.dart:2009-2035`).
- **Narrow screens:** the list starts hidden below 544 pt and opens with the info button (`events_workspace.dart:1231-1250`).
- **Buttons and on-screen event control:** COPY and SD match `train_list_panel.dart:280-284`. The on-screen event button appears only on Signal and on live Spectrum (`main.dart:5693-5697`).

**Images:**
- **06** matches: an EVENT 1 flag, the Save disk, and the on-screen EVENT 1 control.
- **07** matches: the EVENTS list with COPY, SD and the info button. Its average comes from a single event (count badge "1"), which the caption already says honestly.

**Optional:** in "For precise placement…", say that the mark lands at the **right edge** of the trace. Users may otherwise expect it at the center or under the pointer.

## spectrum.md: FIX

**Required fixes:**
1. **Image 05 is broken.** The app drew only about 1200×833 of the 1440×1000 frame, leaving wide white bands on the right and bottom and a dark line along the bottom edge. The working copy in this directory has the same problem. Recapture it at the right window size, or crop it to the app area. The content itself matches the alt text: an EEG trace, the spectrogram with 10–40 Hz labels, and the playback bar.
2. **"The interval length appears above the measurement arrow" is out of date.** The arrow was removed. The current Measure tool draws a caliper bracket with grips across the top, with the length in a small blue-bordered card just under it (`measure_overlay.dart:332-339, 1267, 1408`). The previous review took this wording from a stale comment in `measure_readout_card.dart:27-29`. Suggested text: *"the interval length appears under the bracket at the top."*
3. **"Each displayed channel" is wrong on this tab.** Spectrum draws only the selected channel's trace (`signal_workspace.dart:53-58, 1953`). The readout table, however, has a row for every channel that is **turned on** (`signal_workspace.dart:939`, which uses `session.drawnChannels`). With two channels on, a reader sees two rows after being told only displayed channels appear. Change both mentions to "every channel that is turned on".

**What the code confirms:**
- **Bands:** only Theta, Alpha and Beta, with their ranges (`classroom_readouts.dart:6-16, 177-181`).
- **Units:** one squared-voltage unit for the whole table (µV², mV² or V²) (`classroom_readouts.dart:251-266`).
- **Copy:** tapping the tile copies the readout (`measure_readout_card.dart:156-158`).
- **Grips and moving the data:** the top grips exist, and dragging paused data re-measures under the same window (`measure_overlay.dart:318-339`).
- **Divider:** it can be dragged (`signal_workspace.dart:1961-1968`).
- **Calibration caveat:** appropriate as written.

**Optional:** in 05 the EEG trace looks almost flat at that amplitude scale. A capture with a larger amplitude would better support "compare waveform changes".

---

## Limitations
- This was a code and image review only. I did not run the app, build 4.1.6, or confirm that the photographed 4.1.6 test build was made from `9fd029c`.
- The screenshots come from browser playback, so this says nothing about how the app behaves on native platforms or with hardware.
- I relied on the Watson rules packet the session hook loaded (status ok) and did not open `context.json` separately. Nothing in this review depended on it.
