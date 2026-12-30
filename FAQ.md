# FAQ

[Deutsch](FAQ.de.md) · [Back to MaiPhoto](README.md) · [Video tutorials](TUTORIALS.md)

## Installation

### macOS won’t open MaiPhoto. Is it broken?

No. MaiPhoto is not registered with Apple, so macOS blocks it the first time. [How to allow it](README.md#allow-it-the-first-time).

### Does it run on an Intel Mac or on Windows?

No. MaiPhoto needs a Mac with Apple silicon (M1 or newer) and macOS 14 or newer.

## General

### What happens if MaiPhoto quits unexpectedly?

Your decisions are still there, MaiPhoto saves each one right away. At most you lose what you were just dragging at that moment, such as a slider. On the iPhone, decisions stay saved until the Mac has taken them over.

### Does MaiPhoto change my originals?

No. MaiPhoto keeps your decisions in its own file on this Mac. For Lightroom it writes stars, colors, keywords and adjustments to small XMP files next to the RAWs. MaiPhoto moves originals only when you delete them yourself or confirm “Free Up Disk Space”, and then always to the Trash.

### How do I update MaiPhoto?

When there is a new version, it shows up on the home screen. “Install” downloads it, replaces the app and restarts. Your shoots, decisions and settings stay. macOS may ask again whether MaiPhoto can access your folders.

### How do I delete a photo or video?

Select it and press ⌘⌫, or click the Trash button at the bottom. The RAW, JPEG and XMP file go to your Mac’s Trash together. MaiPhoto asks the first time, and then not again until you reopen the shoot. ⌘Z brings the files back. Later you can use “File” > “Put Back…”, as long as you haven’t emptied the Trash.

### Are rejected photos deleted?

Not on their own. “Rejected” is only a mark, and ⌘Z takes it back. Only “Free Up Disk Space” moves rejected RAWs to the Trash, and only after you confirm.

### Do my photos go to the internet?

No. Faces are compared only on this Mac, too. The only thing that goes online by itself is the check for a new version, and you can turn that off in the settings. Everything else is started by you: installing a new version, sending feedback or opening the project page.

### I moved the folder. What now?

Open the shoot and choose “File” > “Change Folders of This Shoot…”. If the photos are on a drive, connect it first.

### How do I organize my shoots?

Drag them into the order you want on the left. Create a heading such as “Weddings” with the plus next to “Shoots” and drag the shoots under it. If you delete a heading, its shoots stay.

### How do I remove a shoot from MaiPhoto?

Right-click the shoot in the sidebar and choose “Remove Shoot from MaiPhoto…”. Photos and videos stay where they are, and so do XMP files and saved copies. MaiPhoto only forgets your decisions, edits, faces, iPhone shares and previews for it. This can’t be undone. Anything “Free Up Disk Space” has moved to the Trash can still be put back.

### Can MaiPhoto back up the card to two drives?

Yes. When importing, tick “Also back up to a second drive” and choose the folder. MaiPhoto compares every copy on both drives with the card.

### How long does scoring take for large shoots?

Measured on a MacBook with M2 Pro: 2,153 shots with RAW and JPEG were scored in about four and a half minutes, using around 1.3 GB of memory. This runs in the background, you can start culling right away. Other Macs or slow drives take longer.

## Culling photos

### Why do RAW and JPEG show up as one photo?

They belong to the same shot, so you only decide once. If a pair is wrong, separate it under “View > Matching”.

### Why is a duplicate file such as “IMG_1 2.CR3” missing?

It is an exact copy of the original, so MaiPhoto hides it. It is not deleted. It stays visible if you have already decided on it or if its XMP file differs from the one of the original. “Free Up Disk Space” leaves hidden copies where they are.

### Why does a photo show no focus rating?

For dark pictures without a face, or with very small faces, it would only be a guess. MaiPhoto leaves it out then.

### Does MaiPhoto detect blurry photos from camera shake?

Clearly shaken ones, yes. They are then marked “Check” and are not suggested. Very slight shake can still count as sharp. So look at important photos at 100%.

### A photo or video is sideways. Can I rotate it?

Yes, in the “Transform” menu below the picture or with the comma (left) and period (right) keys, unless you changed them. In the grid this rotates everything you selected at once. The original stays as it is. Copies and exported videos are rotated. RAWs pass the rotation on to Lightroom on first import, as long as there are no edits next to them yet. JPEGs and DNGs you rotate there yourself, and clips in DaVinci Resolve as well.

### Can I crop photos?

Yes. Open the photo large and choose “Transform” > “Crop”, X by default. Drag the corners or sides, move the frame or pick a fixed ratio. Hold Shift to keep the ratio. Your original stays whole: the crop applies to JPEG export, goes along to Lightroom and also shows on the iPhone.

### What are chapters, and do I have to create them myself?

A chapter is one part of the day, such as the ceremony or the party. Click the book above the photos, then “Suggest”. MaiPhoto splits the shoot where no photos were taken for a while or the pictures change clearly. It cannot tell what they show, so you name the chapters yourself. You can move their boundaries and create your own. Chapters help with filtering, with suggesting a selection and with the gap check. Everything else works just the same without them.

### Can MaiPhoto suggest a finished selection, say 40 photos for an album?

Yes. Once MaiPhoto has analyzed all photos, click “Suggest Selection” in the “Photos” view. Choose Tight, Medium, Generous or “My Number” and enter the number. Photos you already kept count too. MaiPhoto spreads the selection over your chapters and shows the next best photos below. One click takes a photo out or adds it. Nothing is kept until you confirm. The selection goes by sharpness, eyes and capture quality, holds back on near-identical pictures and uses what was learned from finished shoots. MaiPhoto cannot know which moment matters to you.

### Which group photo has everyone’s eyes open?

Open a photo from the series and click “Compare Faces” under “Faces” on the right. Each column is a photo, each row a person. Red means eyes closed, orange maybe closed. Above them you see how many have their eyes open, and you can keep or reject right there. At the top you switch between the faces and the whole pictures. MaiPhoto can’t judge faces that are very small or turned away.

### Can MaiPhoto learn which photos I like?

Yes, if you want it to. In the settings under “Your Taste”, tick at least three shoots you have finished sorting. MaiPhoto then checks whether this matches your picks better. Only if it does will “Suggest Selection” use it. It learns from things like sharpness, light, eyes and the number of people. It can’t tell why a moment matters to you. Everything stays on your Mac.

### Where does the time saved in the statistics come from?

MaiPhoto counts the photos you reviewed, multiplies them by the seconds you assume per photo without the app, and subtracts the time you actually spent. The default is 4 seconds. For a better figure, time yourself on 50 photos sorted by hand and enter the average. Breaks over two minutes do not count, nor do more than 12 photos decided in one click.

### Pictures from two cameras are in the wrong order.

One camera clock was wrong. Open “Photo” > “Match Camera Clocks…”. On the left choose the camera whose clock is right, on the right the other one. Find the same moment on both sides and click “Apply”.

### How do I find all photos of one person?

Start the search in the “People” view, click a person and choose “Show Photos”. If someone appears twice, mark both with ⌘-click and choose “Merge”.

### Why can’t I adjust some photos?

Adjustments only work on RAWs. They are not available for JPEG-only photos and for DNG.

### How do I get my photos into Apple Photos?

Click “Export”, choose “JPEG Copies” and save them. Then click “Show in Finder” and drag the photos or the folder onto the Photos icon in the Dock.

### Are my adjustments in the JPEG copies too?

Yes, as long as the RAW is still there. MaiPhoto then makes these copies from the RAW, so the camera's own look may be missing. You can turn this off when exporting. A Lightroom preset is not included, only Lightroom can render it.

## Presets from Lightroom

### Can I see my Lightroom presets in MaiPhoto?

Yes, the presets you marked as favorites in Lightroom Classic. Open a photo large, click “Adjust”, then “Presets” at the top. There you see every preset right on your photo, for RAWs and JPEGs. One click applies it, ⌘Z takes it back. Your originals stay as they are.

### How do I set up the presets?

Mark your presets as favorites in Lightroom. Then click “Set Up” in MaiPhoto under “Adjust” > “Presets”. The very first time, you also create an empty catalog in Lightroom. MaiPhoto shows you the three steps and finds it on its own. After that, Lightroom works through a few samples, about half a minute per preset. You can keep working in the meantime, only Lightroom has to stay open. From then on you don’t need it for the preview.

### Does the setup touch my Lightroom catalog?

No. MaiPhoto works with copies of a few photos in a small catalog of its own. That one is still open in Lightroom afterwards. MaiPhoto tells you and offers a button that opens your own again.

### A preset is missing from the list or grayed out.

MaiPhoto only shows your favorites. In Lightroom’s Develop module, right-click the preset and choose “Add to Favorites”. Back in MaiPhoto, “Set Up” appears for the new preset. The same happens when you change a preset in Lightroom. If one is grayed out for RAWs, its profile is missing on this Mac. You can still use it on JPEGs.

### How do I apply a preset to many photos?

Choose it on one photo, then click “Apply Preset To” below. You can take your selection, the chapter or all photos that aren’t rejected. ⌘Z undoes all of it at once. If you have RAW and JPEG, you decide at the top of the panel which of the two the preset is for.

### Does the photo look the same in Lightroom as in the preview?

Almost. MaiPhoto learns the colors from samples, Lightroom renders the final picture with your real preset. You are most likely to see differences in strong pinks and very bright skies. The preview doesn’t show grain or masks. If a preset contains AI masks, Lightroom offers to update them.

### My preset doesn’t arrive in Lightroom.

For JPEGs the method “Automatic” has to be selected. It is by default, and you find it under “More Options” when you export. RAWs bring their preset along either way. Photos that are already edited keep their edits, so nothing of yours gets lost. If a photo is already in the catalog, Lightroom doesn’t import it again, so choose the preset there directly.

## Videos

### Why is there no suggestion for a clip?

Very short clips get no suggestion, nor do clips that are good almost all the way through or have no steady, sharp part. The analysis may also still be running.

### How do I cut out a part?

Open the clip large and drag the handles at the start and end of the timeline. Or press the start and end keys while it plays, I and O by default. Then keep the clip, otherwise it may be missing from the export. The original stays complete.

### Can I save a frame from a video as a photo?

Yes. Open the clip, pause where you like and click “Still” or press its key, P by default. The first time, MaiPhoto asks for a folder. The photo has the full resolution of the clip, carries the time it was taken and includes rotation and LUT if you see them. There is no more detail than in the video: 4K gives you about 8 megapixels.

### My clips look gray and flat.

That is log footage. Click “LUT” below the clip and add the LUT for your camera. This only changes the view, not the clip.

### What counts toward the video length?

Only kept clips: their cuts or, if there are none, the whole clip.

## iPhone

### Do I need an app on the iPhone?

No. Click “iPhone” on the Mac, share the shots, scan the code with the iPhone camera and enter the password shown on the Mac.

### Can I straighten and rotate on the iPhone, too?

Yes. If a photo is crooked, “Auto” with the angle appears at the top right: one tap straightens it. To set it yourself, use the icon with the two corners above it. Move the slider until it is level, or rotate in quarter turns, then tap “Done”. It arrives on the Mac the same way. Videos can only be rotated. The icon is missing in shares from an older version, so share those shots again.

### How do I see the photo larger on the iPhone?

The button with the four corners on the photo hides everything else, and you swipe as usual. The address bar belongs to the browser. It disappears if you tap “Share” and “Add to Home Screen” there and open MaiPhoto from the new icon. It asks for the password once more there.

### How secure is the connection to the iPhone?

Only someone on the same network who has the QR code and enters the password from your Mac gets in. The password expires after ten minutes, and several wrong attempts lock it for a while. “Disconnect iPhone” also locks out devices that are already connected. The connection is not encrypted, though: use it on your own Wi-Fi, not on someone else’s, such as in a café or hotel.

### The iPhone doesn’t load.

On your Mac, click “iPhone” and check that sharing is turned on. Both must be on the same Wi-Fi, and the shoot must stay open on the Mac. If that doesn’t help, allow incoming connections for MaiPhoto in System Settings under “Network” > “Firewall”.

## Lightroom and disk space

### Which Lightroom does it work with?

Lightroom Classic. The cloud version simply called “Lightroom” is not supported.

### How do my photos get into Lightroom?

Click “Export”, choose “Lightroom” and then “Send to Lightroom”. If you kept photos, MaiPhoto takes exactly those, and the catalog you used last. The first time, it sets up a small add-on in Lightroom, which restarts once for that. Afterwards you find the photos in Lightroom on the left under “Collections”.

### My adjustments don’t show up in Lightroom.

Make them before the first handover, and hand over the RAW as well, not just the JPEG. If a photo already has edits in its XMP file, MaiPhoto doesn’t change them. For photos that are already in the catalog, adjustments don’t come through. Don’t read metadata from the file there, it replaces your edits in Lightroom.

### No import window appears in Lightroom.

By default Lightroom adds the photos without this window. If you chose the import window under “More Options”, close any other open window in Lightroom and hand over again. In the import window choose “Add” and then “Import”.

### How do I free up disk space?

Click “Free Up Disk Space” on the left. It shows how much is possible for each shoot, and “Review” shows every single file. MaiPhoto moves RAWs to the Trash that you rejected or where only the JPEG should stay. To keep only the JPEG of a photo, keep the photo and then choose “Photo” > “Keep JPEG Only”. The space is only freed once you empty the Trash. Until then “Put Back” returns everything. For more space on your Mac, clear the “Cache” further down on that page: MaiPhoto creates those pictures again when it needs them.
