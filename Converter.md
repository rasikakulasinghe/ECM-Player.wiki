## 17. Converter: making smaller or easier-to-share copies

The **Converter** tab makes new copies of recordings: smaller ones for email, ones that play in PowerPoint, or compact copies of a hospital DICOM CD. Your originals are never changed.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/33-converter-empty.png" alt="The Converter, ready for sources" width="100%">

*Picture 35 — The Converter. Sources and settings are on the left; progress appears on the right.*

**Setting up (left side, top to bottom)**

1. **Source:** click **Add source…** and choose **Files…** (one or several videos, pictures or DICOM files) or **Folder or DICOM CD…** (everything in a folder or drive). Videos and pictures are added straight away; for DICOM you tick the series you want.
2. **Format:** leave it on **Same kind as input** (videos become MP4, pictures become PNG), or choose **MP4 (H.264)** (plays everywhere), **Smaller MP4 (H.265)**, **Lossless archive (MKV)**, **PNG sequence** (one file per frame), or **Single PNG still** (first frame).
3. **Preset:** how much to shrink the file (see the table).
4. **Strip audio:** tick to leave the sound out of the copies.
5. **De-identify copies:** tick to remove file names and details such as patient names and IDs from the copies. This does **not** cover names that are part of the picture itself, such as a name strip burned into the image.
6. **Save copies:** where the copies go. By default they go into the patient's own folder and appear in the app with a green **CONVERTED** label. Click **Change…** to pick another place, or **Reset** to go back to the default.

| Preset | Best for |
| --- | --- |
| Visually lossless (default) | Teaching, projector and compare. Looks the same as the original |
| Balanced | Everyday sharing between computers |
| Small for sharing | Email, messaging, slow USB sticks |
| Lossless archive | Shrinking DICOM CD copies without losing any detail |
| Custom | Your own quality, size and options |

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/33b-converter-options.png" alt="The Converter's presets and options" width="100%">

*Picture 36 — Presets, Strip audio, De-identify copies and where the copies are saved.*

**Lossless archive (MKV).** For DICOM series only. The copy is an MKV video file that keeps every pixel of the picture as the app shows it. It is not a DICOM file: it holds no patient or study details, and PACS systems and DICOM viewers can't open it, so keep the original CD or files. PowerPoint and some players can't play it; choose MP4 for sharing.

**One file.** When you add a single file, the screen shows its details and a preview. Check the size estimate and click **Convert**. When it finishes, click **Open copy** to watch it, or **Show in folder**.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/34-converter-single.png" alt="Converting one file" width="100%">

*Picture 37 — One file: its details and a size estimate on the right, the Convert button at the bottom left.*

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/35-converter-done.png" alt="A finished conversion" width="100%">

*Picture 38 — The finished copy, with Open copy and Show in folder.*

**Many files.** With several files the right side becomes a queue. Click **Start batch**. Two files convert at a time. Each line has buttons to pause, cancel or remove it. **Pause all**, **Cancel all** and **Clear finished** act on the whole queue. If the app is closed in the middle, it offers to carry on next time.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/38-converter-batch-done.png" alt="A batch: two finished, two converting" width="100%">

*Picture 39 — A batch: two finished and two converting.*

**From a DICOM CD**

1. Put the CD in the drive, click **Add source…**, choose **Folder or DICOM CD…** and pick the drive.
2. The app lists each patient and their series on the disc. DICOM files in an ordinary folder, without a disc index (DICOMDIR), are listed the same way.
3. Leave **Copy the disc to this PC first** on for slow or scratched discs. While it copies, the percentage done is shown; **Stop copying** stops it and keeps your ticks.
4. Click **Add … series**, then **Start batch**.

---

← [Export and import](Export-and-Import) · [Home](Home) · [Settings](Settings) →
