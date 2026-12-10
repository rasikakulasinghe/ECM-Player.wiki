## 1. Installing and opening the app

### Install

1. Download the **ECM Player** installer (a file such as `ECM.Player.0.1.0.exe`) from the **Releases** page of the project on GitHub.
2. Double-click it. Windows may show **"Windows protected your PC — Unknown publisher"** because the installer is not yet signed by a commercial certificate authority. Click **More info**, then **Run anyway**.
3. Choose the install folder if you wish, keep the desktop and Start menu shortcuts ticked, and click **Install**.
4. To update later, run the newer installer over the old one. It keeps all your notes, bookmarks and playlists. Uninstalling also keeps them.

ECM Player needs Windows 10 or Windows 11 (64-bit).

### Tell the app where your recordings are

The first time you open the app, the list on the left says **"No patients yet. Open Settings and choose your data folder, then Rescan."**

1. Click the **gear** at the top right (or **Setup** at the bottom of the side menu).
2. On **General**, click **Change…** beside **Data folder** and choose the folder that holds your patients.
3. Click **Rescan folders**. The patients appear in the list.

**How your folders should be named.** The app finds patients by folder name, in the form `ID_code_NAME_YYYYMMDD`, for example `204817_26_ALVAREZ MARIA_20261209`. Such a folder can sit directly in your data folder, or inside day folders named like `09-12-2026`. Videos (`.mp4`, `.avi`, `.mov`, `.mkv`, `.webm`) and pictures (`.jpg`, `.png`, `.bmp`, `.tif`) inside it are added. A sub-folder called `images` is read too. Your files are never moved or changed. After adding files, click the **refresh** button next to "Find a patient" to look again.

### The main screen

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/01-main-screen.png" alt="The main screen of the Video Player" width="100%">

*Picture 1 — The main screen with a recording open.*

1. **Main tabs** (top left): Video Player (watch), Playlists Manager (organise), Converter (make copies).
2. **Search everything, projector, Import, Export and Settings** (top).
3. **Side menu** (far left): Search, Bookmarks, Video notes and Lists. The small number shows how many you have. **Setup** at the bottom opens Settings.
4. **Side panel:** shows what you picked in the side menu. Click the side-menu item again to hide it and give the video more room.
5. **Header:** the kind of recording, the patient's name and the file name.
6. **Video:** the recording itself. The green text shows the patient ID, frame number, frame rate and zoom. When you move the mouse over the video, its buttons appear in the bottom-right corner.
7. **Play bar:** play and pause, the time line, the time, and repeat.
8. **File list** (right): every recording in this patient's folder, with filters at the top. Click one to play it. The **›** arrow hides it.
9. **Status bar** (bottom): the folder of the open recording, and a reminder of the main keys.

**First-time tips.** The first time you open the app, three short tips point to the main controls: Search everything, the side menu, and Import and Export. Click **Next** to read them or **Skip tips** to close them. You can see them again in Settings › General › **Show tips again**.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/02-first-run-tip-1.png" alt="The first of the three first-time tips" width="100%">

*Picture 2 — The first of the three first-time tips.*

**Continue where you left off.** Next time you open the app, it offers to go back to the last video at the same moment. Click **Continue**, or **Start fresh**. You can turn this off in Settings › Playback.

<img src="https://raw.githubusercontent.com/rasikakulasinghe/ECM-Player/main/docs/screenshots/03-continue.png" alt="The Continue where you left off message at the bottom right" width="100%">

*Picture 3 — The "Continue where you left off?" message.*

## Check your download (optional)

Each [release](https://github.com/rasikakulasinghe/ECM-Player/releases) lists a SHA-256 checksum. To check yours, open PowerShell and run (change the file name to the one you downloaded):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\ECM.Player.0.1.0.exe" -Algorithm SHA256
```

The value printed must match the one in the release notes. If it does not, delete the file and download it again.

## Silent install (IT departments)

```powershell
.\ECM.Player.0.1.0.exe /S                    # silent, per user
.\ECM.Player.0.1.0.exe /S /D=C:\ECMPlayer    # custom folder (must be the last argument)
```

## Where your data lives

`%APPDATA%\ecm-player\` holds the app's local database and saved annotation images. Your recordings are not stored there. Back this folder up before upgrading on a clinical machine.

---

[Home](Home) · [Find and play](Finding-and-Playing) →
