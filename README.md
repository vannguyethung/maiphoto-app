# MaiPhoto

[Deutsch](README.de.md) · [Video tutorials](TUTORIALS.md) · [FAQ](FAQ.md)

A native Mac app for sorting photos **and videos** after a shoot. Import the card, keep or reject, adjust exposure and color, then hand your selection to Lightroom or DaVinci Resolve. Everything runs on your Mac, with no account and no cloud.

<p align="center">
  <img src="maiphoto-video.gif" width="300" alt="Short film: photo and video mode, importing a card, culling, comparing faces in a group photo, focus check, a suggested selection, best moments in a clip, saving a still, swiping on the iPhone, adjusting exposure, Lightroom"><br>
  <a href="https://github.com/vannguyethung/maiphoto-app/raw/main/maiphoto.mp4">Download with voice and music (MP4, 7.7 MB)</a>
</p>

**[Download MaiPhoto](https://github.com/vannguyethung/maiphoto-app/releases/latest)** for Macs with Apple silicon, macOS 14 or newer.

MaiPhoto is free. If it saves you time, you can [buy me a beer](https://ko-fi.com/thienmai).

## Two modes, one app

Switch between **Photos** and **Videos** at the top of the window, or see both together.

| Photos | Videos |
| --- | --- |
| RAW and JPEG count as one photo, even in separate folders | Play, scrub and mark the parts you want |
| Hints for closed eyes, missed focus, camera shake and tilted horizons | Hints for shaky, blurry, too dark or silent parts, faces, speech and laughter |
| **Focus check:** perfect, good, soft or missed, also as a filter | **Best moments:** marked in longer clips, one key cuts them out |
| Recommends the best shot of a series | Recognizes wide, medium, close-up, detail and drone shots |
| Compare up to 12 photos | Target length: how many seconds you have, how many are missing |
| Adjust exposure and color | LUT preview for log footage |
| Export to Lightroom Classic or as JPEG | Export to DaVinci Resolve or as separate clips |

## Adjust right away, continue in Lightroom

Fix a photo that is too dark without leaving MaiPhoto: white balance, exposure, contrast, highlights, shadows, whites and blacks for RAW photos, plus straightening. Your settings carry over to Lightroom Classic together with stars, colors and keywords, and you can keep working on them there. Lightroom renders RAW files a little differently, so the picture will look close but not identical.

## Your Lightroom presets, right in the preview

MaiPhoto finds the presets you marked as favorites in Lightroom Classic and shows them on your own photos, RAW and JPEG. Choose one, apply it to more photos, and it goes to Lightroom together with your selection. Setting it up takes a few minutes with Lightroom open, after that the preview works without it. The preview comes close to the final picture but is not identical.

## And also

- **Import:** copies from the card, to a second drive as well if you like, and verifies every copy by checksum. Nothing on the card is deleted.
- **Cull with the keyboard:** keep, reject, stars, colors. Every key can be changed, ⌘Z undoes a decision.
- **Suggest a selection:** puts together a ready-made set for each chapter with the reasons, by how generous it should be or for a number you choose.
- **Compare faces:** switch from whole photos to faces. MaiPhoto shows every face of a series side by side, so you see who blinked in which photo.
- **Your own order:** put your shoots under headings such as “Weddings” and drag them into place. From 15 shoots on, a search field finds them by name.
- **Rotate photos and videos:** many at once if you like, the original stays as it is.
- **Crop photos:** drag the frame or pick a ratio like 3:2, 5:4, 1:1 or 16:9. The original stays whole, and the crop goes into JPEG exports and to Lightroom Classic.
- **Stills:** saves a frame from a clip as a JPEG in full resolution.
- **Your taste:** learns from finished shoots if you want it to, and only uses it when its suggestions really match your picks better.
- **Statistics:** series and what you keep of them, focus by camera and lens, tilted photos, storage and time saved.
- **Delete a shot:** ⌘⌫ moves RAW and JPEG, or a video, to the Trash together. MaiPhoto asks first, ⌘Z brings everything back.
- **Free up disk space:** shows for every past shoot how much space unused RAWs take, and moves them to the Trash after you have seen them. It can also clear the small pictures MaiPhoto keeps for people search and previews.
- **People and chapters:** groups the faces in your photos by person and lets you correct the result, splits the day into chapters and shows where your selection has gaps.
- **Swipe on the iPhone:** choose, see what MaiPhoto thinks of each photo, straighten with one tap and rotate, all in the browser on your own Wi-Fi, without an app and protected by a password that expires.
- **JPEG copies:** with saved settings, logo and copyright, in several sizes at once if you like.
- **Light and dark, in six languages:** English, German, Spanish, French, Italian and Vietnamese. Pick yours at the top right when no shoot is open. The videos are in English.

The app only makes suggestions. You decide.

Your originals stay unchanged. MaiPhoto only moves them when you tell it to, and only to the Trash: when you delete a shot, or when “Free Up Disk Space” clears out RAW files you don’t need.

## Requirements

- Mac with Apple silicon (M1 or newer)
- macOS 14 or newer
- about 350 MB of space

Formats: RAF, CR2, CR3, NEF, ARW, ORF, RW2, DNG, JPEG, HEIF, TIFF, MOV and MP4. Tested most thoroughly with the Fujifilm X100VI. Drone clips are recognized by the markings DJI writes into its files. This has not been tested with real drone footage yet.

## Install

1. Download `MaiPhoto-…-mac.zip` from [Releases](https://github.com/vannguyethung/maiphoto-app/releases/latest) and double-click it.
2. Drag `MaiPhoto.app` into your Applications folder.
3. Open it and allow it once, see below.
4. Read the [terms of use](TERMS.md) at first launch and agree to them. Without that, the app can’t be used.
5. macOS asks for permission the first time MaiPhoto opens a folder or an external drive.

Or just give Claude this repository and tell it to install it for you.

### Allow it the first time

MaiPhoto is not registered with Apple and has not been checked by Apple, so macOS blocks it at first. To allow it:

1. Double-click MaiPhoto and close the warning with “Done”. Don’t move it to the Trash.
2. Open System Settings > Privacy & Security and scroll down to “Security”.
3. Click “Open Anyway” and confirm, depending on your macOS with your password. The button is available for about an hour.

After that MaiPhoto opens normally. Only allow an app you downloaded from this page. More [from Apple](https://support.apple.com/en-us/102445).

### Verify the download

If you like, put the `.sha256` file next to the ZIP and compare:

```bash
shasum -a 256 -c MaiPhoto-*-mac.zip.sha256
```

## Updates

MaiPhoto asks GitHub at launch and then once a day whether there is a new version, and shows it on the start page. “What’s New” next to it lists the changes since your version, “Install” downloads it, checks that it is genuine, replaces the app and restarts. Your shoots, decisions and settings are kept, and the old version is removed. The full list of changes is always at the bottom left of the sidebar. macOS may ask once more for access to your folders.

Versions 0.1.0 and 0.2.0 can’t do this yet. Download the ZIP once more, quit MaiPhoto and replace the old app.

You can also check by hand in the MaiPhoto menu, or turn the automatic check off in the settings.

## Privacy

- Photos, videos, decisions and recognized faces stay on your Mac. There are no usage statistics.
- The only things that go to the internet are the update check and the update itself when you install it, plus feedback if you send any. If your Mac opens email in the browser, your text and the error log already go to Gmail when you open the prepared message. As with any page view, GitHub sees your IP address.
- Faces are compared locally and stored in `~/Library/Application Support/MaiPhoto`. For client work, you are responsible for being allowed to do that.
- You turn sharing to the iPhone on and off yourself. It only accepts connections from your local network and needs both the key in the QR code and the password shown on the Mac. The password expires after ten minutes, and “Disconnect iPhone” also locks out devices that are already connected. After several wrong attempts it is locked for a while. It is not encrypted, so only use it on your own Wi-Fi, not on someone else’s, such as in a café.

## Questions and bugs

The [video tutorials](TUTORIALS.md) show the most important features step by step. They are in the app, too, under “Tutorials” in the sidebar. Many answers are in the [FAQ](FAQ.md). You can also send feedback from the Help menu in the app, with an error log that contains no photos, file names or folders. For anything else, write to [MaiPhoto.App@gmail.com](mailto:MaiPhoto.App@gmail.com) or open an [issue](https://github.com/vannguyethung/maiphoto-app/issues). Don’t attach private photos to issues, they are public.

## Buy me a beer

MaiPhoto is free, and everything works without paying. If it saves you an evening of sorting, I’d be happy about a beer: [ko-fi.com/thienmai](https://ko-fi.com/thienmai). A tip is voluntary and doesn’t unlock anything.

## Terms of use and licenses

MaiPhoto is free. The [terms of use](TERMS.md) apply (also in [German](TERMS.de.md), [Spanish](TERMS.es.md), [French](TERMS.fr.md), [Italian](TERMS.it.md) and [Vietnamese](TERMS.vi.md)), please read them before you download it. Most important: keep your own complete backup of your photos and videos.

The components used are listed in [LICENSES.md](LICENSES.md). MaiPhoto itself is not open source, all rights reserved.

Lightroom is a trademark of Adobe, DaVinci Resolve of Blackmagic Design, Fujifilm of FUJIFILM. MaiPhoto is not affiliated with any of these companies.
