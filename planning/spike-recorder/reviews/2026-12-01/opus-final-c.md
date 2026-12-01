# Opus review: assigned Spike Recorder pages (source `9fd029c`)

**All four pages: APPROVE.** I found no material bugs. Every correction from the previous review is in place, and I checked each one against the active code paths, not the code comments.

| Page | Verdict | Material bugs |
|---|---|---|
| record-and-save.md | **APPROVE** | 0 |
| files-and-sharing.md | **APPROVE** | 0 |
| connection-methods/index.md | **APPROVE** | 0 |
| troubleshooting/index.md | **APPROVE** | 0 |

## Browser Stop and cancel (the point you flagged)
- **What the code does:**
  - The recording is kept in memory as soon as Stop runs (`recording_controller.dart:507`).
  - Cancelling the browser save returns quietly and writes nothing (`:584-589`, `:552`).
  - `saveAgain` and `canSave` exist (`:359`, `:372`), but nothing in the app outside the controller calls them. Only tests use them.
  - So there really is no way to save that recording later from the app.
- **What the docs say:** record-and-save line 35, files-and-sharing line 29 and troubleshooting line 38 all say the new recording is "unsaved, with no later save action". None of them claims the in-memory data is erased. The wording is correct.

## Other claims checked against source
- **"Without asking":** a comment at `main.dart:3460` mentions a "source-switch warning". I checked whether one exists. Neither the open-file path (`_onSelectFile`, `:4213-4245`) nor the connect path shows an unsaved-changes prompt. The only guard is on the cloud-open path (`:2393`), which these pages don't describe. So "discards unsaved edits without asking" is correct for:
  - closing with ×
  - opening another recording
  - connecting a device

  The edit counter is reset in each case (`:3461`, `:2196`).
- **Messages:**
  - "Recording not saved" appears on every platform.
  - "Recording saved" with the path appears only on desktop (`:4692-4706` with `shouldSayWhereTheFileWent`).
  - "The changes were not saved" (`:3518`, `:3560`).
  - "Connect a SpikerBox to record." (`:4036`).
  - Record restarts a paused live signal (`:4046`).
- **Save for an opened file:**
  - On phones a name popup appears, and another recording's existing name is refused (`save_destination_io.dart:36-51`). That refusal surfaces as "The changes were not saved".
  - On desktop the system dialog starts in the file's folder with its name filled in (`:55-62`).
  - In the browser it's Chrome's picker, or a download in browsers without one (`save_destination_web.dart`).
  - A failed or cancelled save leaves the edits and the Save button in place, so retrying works (`main.dart:2197`).
- **Desktop folder:** a "Spike Recorder" folder under Documents. If the first location is refused, the app falls back to its own folder (`recordings_folder_io.dart:99-170`). The table row is correct.
- **Mobile list:**
  - Import appears on iOS only (`main.dart:1143-1145`).
  - Rename is disabled for the recording that's open (`recordings_chooser_card.dart:1160`).
  - Share, the photo paperclip and OPEN are in the preview (`:1171-1197`).
  - Each row has a "Details" control (`:821`).
- **During recording:**
  - The SpikerBox menu isn't built (`workspace_shell.dart:1039`).
  - The top-bar tools are hidden (`shell_top_bar.dart:400`).
  - There's a single Record/Stop button that stays in place.
  - A red clock pill shows, and a red frame surrounds the screen (`recording_frame.dart`).
- **Connect:**
  - Hidden on native iOS (`main.dart:5078-5079`).
  - The row reads "Device" once a device is connected (`workspace_shell.dart:1044-1047`).
  - Channels and Events show only when a file is open or a device is connected (`:1065-1066`, `sourceOpen = _acquisition.hasSource`).
  - The app version is at the foot of Settings (`main.dart:5156`).
- **Troubleshooting labels:** the GO LIVE label (`shell_top_bar.dart:1161`) and "Add spikes" (`:676`) both match.

## Image (09-spikerbox-menu.png, the only image on these pages)
What's on screen matches the caption:
- The menu shows Connect, Channels, Events and Settings.
- A recording is open: the playback bar shows 3:16 / 6:23 with ×.
- No device is connected: the SpikerBox status dot is grey.

The disk-shaped Save button is also visible, because the Event 1 mark is an unsaved edit. That's consistent with the Save behavior, and the caption doesn't need to mention it.

## Optional suggestions (not needed for approval)
1. **connection-methods line 49:** you could mention that closing a file with × reconnects the board that was live before (`main.dart:3467`).
2. **troubleshooting line 38:** "this version" is a bit vague. "the app offers no later save action" would read more cleanly.
3. **files-and-sharing line 43:** "Other file pickers may offer a companion events file" is vague, though harmless.

## Limitations
- **Read-only review:** I had only Read, Glob and Grep, and made no edits, messages or memory writes.
- **Watson context:** I couldn't run the `watson-memory` CLI myself. The startup hook reported a loaded packet with status=ok, 423 rules, truncated=false. I didn't separately re-validate `context.json`.
- **Behavior not run:** I didn't run the app or any tests, and didn't do hardware, native, Firefox/Safari or Android/iOS checks. The screenshot is browser playback only.
- **iOS Import:** I took the WAV-plus-events pairing on iOS Import from the comment at `main.dart:4189-4191` and the wiring. I didn't trace it into the converter.
