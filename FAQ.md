# FAQ

[Deutsch](FAQ.de.md) · [Back to MaiPhoto](README.md) · [Video tutorials](TUTORIALS.md)

## Installation

### macOS won’t open MaiPhoto. Is it broken?

No. MaiPhoto is not registered with Apple, so macOS blocks it the first time. [How to allow it](README.md#allow-it-the-first-time).

### Does it run on an Intel Mac or on Windows?

No. MaiPhoto needs a Mac with Apple silicon (M1 or newer) and macOS 14 or newer.

## General

### Does MaiPhoto change my originals?

No. MaiPhoto keeps your decisions in its own file on this Mac. For Lightroom it writes stars, colors, keywords and adjustments to small XMP files next to the RAWs. Only “Free Up Space…” moves originals, into the Trash and only after you confirm.

### How do I update MaiPhoto?

When there is a new version, it shows up on the home screen. “Install” downloads it, replaces the app and restarts. Your shoots, decisions and settings stay. macOS may ask again whether MaiPhoto can access your folders. The old version is in the Trash.

### Are rejected photos deleted?

Not on their own. “Rejected” is only a mark, and ⌘Z takes it back. Only “Free Up Space…” moves rejected RAWs to the Trash, and only after you confirm.

### Do my photos go to the internet?

No. Faces are compared only on this Mac, too. The only thing that goes online is the check for a new version, and you can turn that off in the settings.

### I moved the folder. What now?

Open the shoot and choose “File” > “Change Folders of This Shoot…”. If the photos are on a drive, connect it first.

### How do I get a new version?

The start page tells you. “What’s New” lists the changes, “Download” opens your browser. Then quit MaiPhoto and replace the old app in your Applications folder. Your shoots and decisions are kept.

## Culling photos

### Why do RAW and JPEG show up as one photo?

They belong to the same shot, so you only decide once. If a pair is wrong, separate it in the “Matching” view.

### Why does a photo show no focus rating?

For dark pictures without a face, or with very small faces, it would only be a guess. MaiPhoto leaves it out then.

### How do I get to 40 photos for an album?

In the “Photos” view click “Target Count…”, enter the number and click “Suggest”. This works once all photos have been assessed. MaiPhoto spreads its suggestions over the whole day. If there aren’t enough usable photos, you get fewer. Nothing is kept until you choose “Keep Suggested…”.

### Pictures from two cameras are in the wrong order.

One camera clock was wrong. Open “Photo” > “Match Camera Clocks…”. On the left choose the camera whose clock is right, on the right the other one. Find the same moment on both sides and click “Apply”.

### How do I find all photos of one person?

Start the search in the “People” view, click a person and choose “Show Photos”. If someone appears twice, mark both with ⌘-click and pair them.

### Why can’t I adjust some photos?

Adjustments only work on RAWs. They are not available for JPEG-only photos and for DNG.

## Videos

### Why is there no suggestion for a clip?

Very short clips get no suggestion, nor do clips that are good almost all the way through or have no steady, sharp part. The analysis may also still be running.

### How do I cut out a part?

Open the clip large and drag the handles at the start and end of the timeline. Or press the start and end keys while it plays, I and O by default. Then keep the clip, otherwise it may be missing from the export. The original stays complete.

### My clips look gray and flat.

That is log footage. Click “LUT” below the clip and add the LUT for your camera. This only changes the view, not the clip.

### What counts toward the video length?

Only kept clips: their cuts or, if there are none, the whole clip.

## iPhone

### Do I need an app on the iPhone?

No. Click “iPhone…” on the Mac, share the shots, scan the code with the iPhone camera and enter the password shown on the Mac.

### The iPhone doesn’t load.

Both must be on the same Wi-Fi, and the shoot must stay open on the Mac. If that doesn’t help, allow incoming connections for MaiPhoto in System Settings under “Network” > “Firewall”.

## Lightroom and disk space

### Which Lightroom does it work with?

Lightroom Classic. The cloud version simply called “Lightroom” is not supported.

### My adjustments don’t show up in Lightroom.

Make them before the first handover, and hand over the RAW as well, not just the JPEG. If a photo already has edits in its XMP file, MaiPhoto doesn’t change them. For photos that are already in the catalog, adjustments don’t come through. Don’t read metadata from the file there, it replaces your edits in Lightroom.

### No import window appears in Lightroom.

Close any other open window there and hand over again. In the import window choose “Add” and then “Import”.

### How do I free up disk space?

In the “Photos” view choose “File” > “Free Up Space…”. MaiPhoto moves RAWs to the Trash that you rejected or where only the JPEG should stay. The space is only freed once you empty the Trash. Until then “Put Back…” returns everything.
