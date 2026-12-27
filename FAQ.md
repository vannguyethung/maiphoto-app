# FAQ

[Deutsch](FAQ.de.md) · [Back to MaiPhoto](README.md) · [Video tutorials](TUTORIALS.md)

## Installation

### macOS won’t open MaiPhoto. Is it broken?

No. MaiPhoto is not registered with Apple, so macOS blocks it the first time. [How to allow it](README.md#allow-it-the-first-time).

### Does it run on an Intel Mac or on Windows?

No. MaiPhoto needs a Mac with Apple silicon (M1 or newer) and macOS 14 or newer.

## General

### Does MaiPhoto change my originals?

No. MaiPhoto keeps your decisions in its own file on this Mac. For Lightroom it writes stars, colors, keywords and adjustments to small XMP files next to the RAWs. Only “Free Up Disk Space” moves originals, into the Trash and only after you confirm.

### How do I update MaiPhoto?

When there is a new version, it shows up on the home screen. “Install” downloads it, replaces the app and restarts. Your shoots, decisions and settings stay. macOS may ask again whether MaiPhoto can access your folders. The old version is in the Trash.

### Are rejected photos deleted?

Not on their own. “Rejected” is only a mark, and ⌘Z takes it back. Only “Free Up Disk Space” moves rejected RAWs to the Trash, and only after you confirm.

### Do my photos go to the internet?

No. Faces are compared only on this Mac, too. The only things that go online are the check for a new version, which you can turn off in the settings, and its download when you install it.

### I moved the folder. What now?

Open the shoot and choose “File” > “Change Folders of This Shoot…”. If the photos are on a drive, connect it first.

## Culling photos

### Why do RAW and JPEG show up as one photo?

They belong to the same shot, so you only decide once. If a pair is wrong, separate it under “View > Matching”.

### Why does a photo show no focus rating?

For dark pictures without a face, or with very small faces, it would only be a guess. MaiPhoto leaves it out then.

### A photo or video is sideways. Can I rotate it?

Yes, in the “Transform” menu below the picture or with the keys A (left) and D (right), unless you changed them. In the grid this rotates everything you selected at once. The original stays as it is. Copies and exported videos are rotated. RAWs pass the rotation on to Lightroom on first import, as long as there are no edits next to them yet. JPEGs and DNGs you rotate there yourself, and clips in DaVinci Resolve as well.

### What are chapters, and do I have to create them myself?

A chapter is one part of the day, such as the ceremony or the party. Click the book above the photos, then “Suggest”. MaiPhoto splits the shoot where no photos were taken for a while or the pictures change clearly. It cannot tell what they show, so you name the chapters yourself. You can move their boundaries and create your own. Chapters help with filtering, with suggesting a selection and with the gap check. Everything else works just the same without them.

### Can MaiPhoto suggest a finished selection, say 40 photos for an album?

Yes. Once all photos are rated, click “Suggest Selection” in the “Photos” view. Choose Tight, Medium, Generous or “My Number” and enter the number. Photos you already kept count too. MaiPhoto spreads the selection over your chapters and shows the next best photos below. One click takes a photo out or adds it. Nothing is kept until you confirm. The selection goes by sharpness, eyes and capture quality. MaiPhoto cannot know which moment matters to you.

### Which group photo has everyone’s eyes open?

Open a photo from the series and click “Compare Faces” under “Faces” on the right. Each column is a photo, each row a person. Red means eyes closed, orange maybe closed. Above them you see how many have their eyes open, and you can keep or reject right there. At the top you switch between the faces and the whole pictures. MaiPhoto can’t judge faces that are very small or turned away.

### Can MaiPhoto learn which photos I like?

Yes, if you want it to. In the settings under “Your Taste”, tick at least three shoots you have finished sorting. MaiPhoto then checks whether this matches your picks better. Only if it does will “Suggest Selection” use it. It learns from things like sharpness, light, eyes and the number of people. It can’t tell why a moment matters to you. Everything stays on your Mac.

### Where does the time saved in the statistics come from?

MaiPhoto counts the photos you reviewed, multiplies them by the seconds you assume per photo without the app, and subtracts the time you actually spent. The default is a cautious 4 seconds. For a better figure, time yourself on 50 photos sorted by hand and enter the average. Breaks over two minutes do not count, nor do photos you decide on in one click for many.

### Pictures from two cameras are in the wrong order.

One camera clock was wrong. Open “Photo” > “Match Camera Clocks…”. On the left choose the camera whose clock is right, on the right the other one. Find the same moment on both sides and click “Apply”.

### How do I find all photos of one person?

Start the search in the “People” view, click a person and choose “Show Photos”. If someone appears twice, mark both with ⌘-click and pair them.

### Can I see my Lightroom presets in MaiPhoto?

Yes, the presets you marked as favorites in Lightroom. Open a photo large, click “Adjust”, then “Presets” at the top. The first time, Lightroom works through a few samples, which takes some minutes. After that you see the preview without Lightroom running. It is an approximation. On handover, Lightroom gets the real preset: RAWs either way, JPEGs with the plugin. If a preset contains AI masks, Lightroom offers to update them. Photos you already edited in Lightroom stay as they are.

### Why can’t I adjust some photos?

Adjustments only work on RAWs. They are not available for JPEG-only photos and for DNG.

## Videos

### Why is there no suggestion for a clip?

Very short clips get no suggestion, nor do clips that are good almost all the way through or have no steady, sharp part. The analysis may also still be running.

### How do I cut out a part?

Open the clip large and drag the handles at the start and end of the timeline. Or press the start and end keys while it plays, I and O by default. Then keep the clip, otherwise it may be missing from the export. The original stays complete.

### Can I save a frame from a video as a photo?

Yes. Open the clip, pause where you like and click “Still” or press its key, S by default. The first time, MaiPhoto asks for a folder. The photo has the full resolution of the clip, carries the time it was taken and includes rotation and LUT if you see them. There is no more detail than in the video: 4K gives you about 8 megapixels.

### My clips look gray and flat.

That is log footage. Click “LUT” below the clip and add the LUT for your camera. This only changes the view, not the clip.

### What counts toward the video length?

Only kept clips: their cuts or, if there are none, the whole clip.

## iPhone

### Do I need an app on the iPhone?

No. Click “iPhone” on the Mac, share the shots, scan the code with the iPhone camera and enter the password shown on the Mac.

### Can I straighten and rotate on the iPhone, too?

Yes. Tap the icon with the two corners at the top right of the photo. Move the slider until it is level, or rotate in quarter turns, then tap “Done”. It arrives on the Mac the same way. Videos can only be rotated. The icon is missing in shares from an older version, so share those shots again.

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

Click “Free Up Disk Space” on the left. It shows how much is possible for each shoot, and “Review” shows every single file. MaiPhoto moves RAWs to the Trash that you rejected or where only the JPEG should stay. The space is only freed once you empty the Trash. Until then “Put Back” returns everything.
