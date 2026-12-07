PART SETUP HELPER - CNC 6040  (installable app)
================================================

The same page as the "Part setup helper" artifact, packed as an app that installs
on Android from Chrome and works offline. Address once hosted:

    https://<your-user>.github.io/cnc-helper/

Files in this folder (upload all of them, including the empty .nojekyll):
    index.html              the helper itself
    manifest.webmanifest    app name, colours and icons (what makes it installable)
    sw.js                   service worker: offline copy and updates
    icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png
    .nojekyll               empty file; tells GitHub Pages to serve the files as they are
    README.txt              this file


1. HOSTING ON GITHUB PAGES (once)
---------------------------------
1. github.com -> "+" -> New repository.
   Name: cnc-helper   Visibility: Public   .gitignore: None   License: none.
   Create repository.
2. On the empty repository page click "uploading an existing file".
   Drag in the CONTENTS of this folder (the files, not the folder itself).
   If .nojekyll does not appear in the list (some file pickers hide it):
   Add file -> Create new file -> name ".nojekyll" -> leave it empty -> Commit.
   Click "Commit changes".
3. Settings -> Pages -> Build and deployment -> Source: "Deploy from a branch",
   Branch: main, folder: / (root) -> Save.
4. Wait until the green tick appears under the Actions tab (1-2 minutes), then open
   https://<your-user>.github.io/cnc-helper/

Your Triaxial cell helper (…/triaxial-helper/) lives on the same github.io address.
The two apps keep separate offline caches (this one only touches caches whose names
start with "cnc6040-helper-") and separate saved data (this one uses the key
"cnc6040-setup-v1"), so neither can delete the other's files or data.


2. INSTALLING ON ANDROID
------------------------
1. Open the address above in Chrome on the phone (online, the first time).
2. Chrome menu (⋮) -> "Install app"  (on some versions: "Add to home screen" -> Install).
3. "CNC helper" appears in the app drawer with its own icon and opens full screen.
   After the first visit it works without internet.

On a PC you can install it the same way from Chrome/Edge (install icon at the right
of the address bar), or keep using the offline single file PartSetupHelper_CNC6040.html.


3. MOVING YOUR DATA INTO THE APP
--------------------------------
The app is a different address from the artifact, so it starts with the original
example data. Your setups, notebook, tools and materials move with one backup file.

A. Make the backup file
   From the artifact page (claude.ai):
   1. Open the Part setup helper artifact in the browser where you entered your data.
   2. Notebook tab -> Backup -> "Save backup (.json)".
      The online page cannot save files, so it copies the backup to the clipboard
      ("the contents were copied instead"). If instead a box with text appears:
      click in the box, Ctrl+A, Ctrl+C.
   3. Open Notepad and press Ctrl+V. The text starts with {"app": "cnc6040-setup-helper" ...
   4. File -> Save As:
         File name:     cnc6040-backup.json
         Save as type:  All files (*.*)      <- important, otherwise it becomes .json.txt
         Encoding:      UTF-8
      Save. Check in Explorer that the name ends in .json (rename it if it ends in .txt).
   From the offline file PartSetupHelper_CNC6040.html:
      Notebook tab -> "Save backup (.json)" downloads cnc6040-notebook-<date>.json directly.

B. Put the file on the phone
   Any of: email it to yourself and download the attachment; upload it to Google Drive
   and download it on the phone; or copy it over a USB cable into the phone's Download folder.

C. Restore in the app
   1. Open CNC helper -> Notebook tab -> scroll to Backup.
   2. "Restore a backup" -> choose the .json file (Files -> Downloads).
   3. The page confirms: "Restored N tools, N materials and N records and N setups ...".
   Restore REPLACES the app's tools, materials, records and setups with the file's,
   so do it before you start entering new data in the app.
   Not in the backup: the touch-point lists and the touch tool Ø / paper settings of the
   Circle, Rectangle and Rock outline tabs (working inputs). Re-enter those if needed.

Going the other way (phone -> PC) works the same: in the app, "Save backup (.json)"
downloads a real file (to Downloads), and "Export records (.csv)" downloads the notebook
as a spreadsheet file.


4. UPDATING THE APP LATER
-------------------------
1. Replace the changed file(s) in the repository: Add file -> Upload files, drag them in,
   Commit changes.
2. ALWAYS also open sw.js (pencil icon to edit) and change the VERSION line:
       const VERSION = APP + 'v1';   ->   const VERSION = APP + 'v2';   (then v3, v4 ...)
   Commit. Without this step phones keep the old copy.
3. Wait for the green tick under Actions (allow up to 10 minutes for GitHub's caches).
4. Open the app once while online. It downloads the new version and reloads itself.
   Notebook tab -> Backup shows "Installed app version: v2." so you can confirm.
Your saved data is kept through updates.
When Claude sends you a new version, VERSION in sw.js is already bumped.


5. GOOD TO KNOW
---------------
- A public repository means anyone who knows the address can open the page. Your data
  is never uploaded: it stays in the browser storage of each device.
- Data in the installed app is deleted if you uninstall the app or clear Chrome's site
  data for github.io. Save a backup now and then (Notebook -> Save backup).
- Each device/browser has its own data. Use backup + restore to move it.
