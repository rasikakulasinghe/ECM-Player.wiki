## 14. Sending a teaching set to another computer (Export)

Export saves the playlists you choose into **one folder** that you can copy to a USB stick or a shared drive. The folder holds the original videos and pictures, unchanged and arranged like your playlists, plus files with your notes, bookmarks, annotations and playlists (`export.json` and others) and a plain `summary.txt` you can read.

1. Click **Export…** at the top right (or right-click a playlist and choose **Export…**).
2. **Playlists to export:** tick one or more playlists.
3. **Contents:** every group, linked folder and file of the ticked playlists has a tick box. Untick anything you want to leave out; unticking a group or folder unticks everything inside it.
4. **Your data:** video notes, bookmarks and annotations (pictures saved with your drawings). Untick a type to leave it out. Tags and player view settings are not part of exports yet.
5. **Hide patient names:** turn it on before sharing outside your team. Names become Patient 01, 02… and folder names P01, P02…. Video note and bookmark text is exported exactly as written, so check it contains no names.
6. Under **Save to**, choose the place with **Browse…** and check the **Folder name**.
7. Check the numbers along the bottom (playlists, files and total size), then click **Export**.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/28-export.png" alt="The Export window" width="100%">

*Picture 30 — Exporting a playlist: playlists on the left, contents below, your data underneath, and a preview of the files on the right.*

**If the Export button is grey,** the line beside it says why, for example "Nothing ticked to export", "Choose where to save it" or a message about free space. When the export names three or more patients, you must tick a box confirming that the drive is kept safe, or turn on Hide patient names. If a folder with the same name is already there, the new export gets "(2)" added to its name, so nothing is overwritten.

**A file in two playlists** is copied into each playlist's folder, so every folder is complete on its own. When the export is done, copy the **whole folder** to the other computer.

**A ticked file that is missing on this computer** (moved, renamed or on an unplugged drive) is left out, and `summary.txt` lists it. The rest of the export imports normally.

**If the export fails** (for example, the drive is full), its unfinished folder is removed, so nothing half-written is left on the drive.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/29-export-done.png" alt="Export finished" width="100%">

*Picture 31 — Export finished: the number of files, their size and where they were saved.*

## 15. Receiving a teaching set (Import)

Import opens an export folder made on another computer and adds everything in it to your app, arranged exactly as it was.

1. Click **Import…** at the top right, or drag the export folder from Windows Explorer onto the ECM Player window.
2. Click **Browse…** and pick the export folder (the one that contains `export.json`).
3. The app checks every file in the export. You see "All files verified" and what the export holds. If a file is damaged, a yellow message names it; the rest still import. Click **Continue**.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/30-import-verified.png" alt="An export folder after it was checked" width="100%">

*Picture 32 — The export has been checked.*

4. Under **Copy files to**, keep the suggested folder or pick another with **Change…**. Keep this folder after importing; the videos stay there.
5. Leave **Apply view settings from the export** ticked to use the sender's zoom, brightness and contrast, when the export has them.
6. Click **Import**.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/31-import-choices.png" alt="Choices when a playlist with the same name exists" width="100%">

*Picture 33 — Choices when a playlist already exists.*

**If something already exists** the app asks before importing:

- **A playlist with the same name:** **Merge** (add only the new items) or **Keep both** (import it under a new name).
- **A patient ID used with a different name:** say whether it is the **same patient** (**Merge into** that patient) or a different patient (**Keep both**). You must choose for each such patient before **Import** works.

7. When it is done, a summary lists what was added. Click **Open playlist** to go straight to it, or **Done**.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/32-import-done.png" alt="Import complete" width="100%">

*Picture 34 — Import complete.*

## 16. When the app can't find files

Imported recordings and linked folders stay in the folder they were copied to or linked from. If that folder is moved, renamed, or on a USB drive that is unplugged, the app shows **Imported folder not found** or **Linked folder not found**.

1. Plug the drive back in, if it was unplugged.
2. In the message, click the place where the folder is now. The app suggests matching folders it found nearby.
3. Click **Relink**. The recordings work again.

You can also do this later: Settings › Import & export lists every imported folder; a missing one has a **Locate…** button.

---

← [Projector and privacy](Projector-and-Privacy) · [Home](Home) · [Converter](Converter) →
