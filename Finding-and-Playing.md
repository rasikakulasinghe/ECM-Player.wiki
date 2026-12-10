## 2. Finding a patient

Type part of a name or patient ID in the search box, then click the recording you want.

1. Click **Search** in the side menu (it is open when the app starts).
2. Type part of the patient's name or ID, for example `chen` or `2109`. The list shrinks as you type. (While names are hidden, search by ID.)
3. Click a patient to open their visits. Click a visit date (for example *2026-12-09 · 3 files*) to see its recordings.
4. Click a recording. It starts in the player, and the patient's folder appears in the file list on the right.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/04-search-chen.png" alt="Searching for the ID 2109" width="100%">

*Picture 4 — Searching for "2109". The list shows only matching patients.*

**Labels.** Each recording has a coloured label: teal **ECHO**, purple **CATH**, gold **IMG** (still picture), a grey-blue **VIDEO** for a video that has no type yet, a gold **CAPTURE** (a frame you saved) and a green **CONVERTED** (a copy made by the Converter).

**Setting Echo or Cath.** New recordings start as **VIDEO** or **IMG**. To mark one, **right-click** it in the file list and choose **Echo**, **Cath** or **Unclassified**. The Echo / Cath filters use this.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/44-file-type-menu.png" alt="Right-click menu in the file list: Set study type" width="100%">

*Picture 5 — Right-click a recording to set its type.*

**Filters.** The file list on the right has two rows of buttons. The top row picks **All**, **Echo** or **Cath**; the row under it picks **All**, **Images** (still pictures) or **Videos**. Pick one from each row and they work together: for example **Echo** + **Images** shows only echo still pictures. When a filter hides some files, a line says, for example, "Showing 1 of 4"; click **Clear filters** to see everything again.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/05-filters-echo-images.png" alt="Echo and Images filters applied" width="100%">

*Picture 6 — Echo + Images: only the echo still pictures are shown.*

**Search everything (Ctrl + K).** Click the **Search everything** box at the top, or press <kbd>Ctrl</kbd>+<kbd>K</kbd> on any screen. Type part of a name, an ID, a date, words from a note, or a playlist name. The results are grouped into **Patients**, **Files**, **Video notes**, **Bookmarks** and **Playlists**. Click a result, or use <kbd>↑</kbd> <kbd>↓</kbd> and <kbd>Enter</kbd>. **Esc** closes it.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/06-search-everything.png" alt="Search everything for teach" width="100%">

*Picture 7 — Search everything, looking for "teach": a bookmark and a playlist.*

**Bookmark ribbon.** The small ribbon at the right of a patient or recording bookmarks it (see [section 9](Video-Notes-and-Bookmarks#9-bookmarks)).

## 3. Playing a recording

Click the round **Play** button under the video, or press <kbd>Space</kbd>. Press it again to pause.

**The play bar, left to right**

- **Play / Pause** (<kbd>Space</kbd>).
- **Time line.** Click anywhere on it, or drag the white dot, to jump to that moment. Small pink marks are your video notes; click one to jump to it.
- **Time.** The current time and the total length, for example `00:02.20 / 00:09.00`. For a still picture it says "Still image".
- **Repeat** (<kbd>R</kbd>). When it is lit, the video starts again from the beginning when it ends. While Repeat is lit, **Previous file** and **Next file** arrows appear to its right. They (or <kbd>Ctrl</kbd>+<kbd>←</kbd> / <kbd>→</kbd>) open the neighbouring file in the file list and keep playing or paused as before. During Play all they move through the playlist instead.

**When a video ends with Repeat off.** What happens is set in Settings › Playback under **After a video ends**: **Stop**, **Loop**, **Next** (the next file in the patient's folder; the usual choice) or **Random**. A picture reached this way stays for the time set under **Pictures during auto-advance** (Skip, or 3, 5, 8 or 10 seconds). Nothing moves on while a window is open, while you are typing, or after you step or drag to the end of a video yourself.

**One frame at a time**

- Press <kbd>→</kbd> for the next frame and <kbd>←</kbd> for the previous one. Hold <kbd>Shift</kbd> to jump one second.
- Or turn the **mouse wheel** over the video: one notch = one frame, with <kbd>Shift</kbd> = 10 frames. You can turn this off in Settings › Playback.
- Every recording moves at its own true speed (for example 30, 50 or 60 frames each second), so each step is exactly one frame.

**Stop** (<kbd>S</kbd>) goes back to the start. Playback speed (0.25× to 2×) is in Settings › Playback. The speed also applies to both sides of a compare and to the projector.

**The file list on the right**

- At the top it says **Patient folder** and the patient's name, with an arrow that hides the list.
- Click any picture (thumbnail) to play that recording. The one playing has a blue frame and a ▶ mark.
- The buttons under the name change the layout (one column, two columns or a list) and the size (small, medium or large pictures). Under them are the two filter rows.
- In one or two columns each picture shows its label at the top left and its length, or "Picture", at the bottom right. In the list each line shows the file name with the date, length and frames per second.
- Hold <kbd>Ctrl</kbd> and click two thumbnails, then click **Compare** to show them side by side ([section 7](Compare#7-comparing-two-recordings-side-by-side)).
- You can put the file list on the left of the video in Settings › General.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/07-file-list-large.png" alt="File list shown as a list with large pictures" width="100%">

*Picture 8 — The file list as a list with large pictures.*

**What the file list shows.** It shows the folder of the patient you clicked. Open a playlist, a group or a linked folder in the **Lists** panel and it shows just those files, with a link at the top to go back to the patient folder.

---

← [Install and set up](Installation) · [Home](Home) · [Zoom and save frames](Zoom-and-Capture) →
