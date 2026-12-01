---
id: files-and-sharing
slug: /files-and-sharing
title: Files and sharing
sidebar_position: 10
---

# Files and sharing

Spike Recorder saves new recordings as **`.nwb`** files. Keep the file itself when moving a recording between devices; a screenshot preserves only the visible picture.

## Where to find a recording

| Platform | After Stop | Open it again |
| --- | --- | --- |
| **Browser / Chromebook** | Finish the browser save dialog, or check Downloads if the browser downloads the file. | Press **File** and choose the saved file. |
| **Windows / macOS desktop app** | Read the saved-location message. The app normally uses a **Spike Recorder** folder under Documents; permissions can cause it to use an app-specific location. | Press **File** and browse to the location shown. |
| **iPhone / iPad app** | The recording is stored by the app. | Press **File** to open its recordings list. |
| **Android app** | The recording is stored in a location the app can write to. OS storage restrictions affect whether a file manager can see it. | Press **File** to open its recordings list. |

The buttons in the main app are shared. The save dialog and file access are provided differently by each platform, so do not expect every device to show the same file window.

## Save edits or keep a copy

When an opened recording has unsaved changes, a disk-shaped **Save** button appears beside File. Use it after adding event marks or changing saved analysis information.

On **iPhone/iPad and Android**, a Save popup asks for a name. Keeping the current name replaces the opened file; a new name creates a copy. A name already used by another recording is refused—choose a different name. On **desktop**, the system save dialog starts in the opened file’s folder with its name filled in. In the **browser**, follow the destination/overwrite prompt or keep the downloaded copy. Choose a new name when you want to preserve the original.

If you cancel the save or see **“The changes were not saved,”** your edits have not been written successfully. Keep the recording open and retry with a writable destination. Closing with ×, opening another recording, or connecting a device discards unsaved edits without asking. This retry applies to **edits of an opened file**: canceling the browser save after Stop leaves a **new recording** unsaved, with no later save action in the app.

## Share a recording

On a computer or Chromebook, find the saved `.nwb` file using the location shown by the app or the browser's downloads. Use your usual file-copy or sharing workflow to send a copy. On the receiving device, open it with **File** in Spike Recorder.

On iPhone/iPad and Android, press **File** to open the recordings list. Tap a recording to open it, or use its information control to open the preview. The preview provides **Rename** and **Share**; Share opens the operating system's sharing choices. Finish the receiving app's steps to send or save the copy. Rename is disabled for the recording currently open; close it first after saving any edits.

The preview also gives access to experiment photos. On mobile, you can add photos to a recording and manage them there. When an open recording contains photos, the **paperclip beside the playback bar** opens its gallery. Desktop and browser playback can display embedded photos; photo editing is available in the mobile app.

On mobile devices, files received through the operating system's **Open in / Share to Spike Recorder** workflow can be imported into the app's recordings list. The wording and available actions depend on the OS. Use the app's list if an Android file manager cannot access the app's storage.

## Older WAV recordings

Spike Recorder can convert supported older Spike Recorder **WAV** recordings when you open them. Let the conversion finish; the working recording uses NWB. On **iPhone/iPad**, press **File → Import** to open the system picker. Select the WAV and its matching events text file together to import both signal and marks. Android has no Import button; use the operating system’s Open in / Share to Spike Recorder workflow. Other file pickers may offer a companion events file; include the matching file when offered. Keep your original WAV and any accompanying event files as an archive, and check the converted signal and marks before relying on it for analysis.

For instructions specific to the older app and its recording workflow, use [Classic](/software/spike-recorder/classic/).
