# NFS Carbon Save Editor

Free save editor for **Need for Speed: Carbon** (PC, 2006) that runs in your browser. Your save is read and written on your own computer and is never uploaded.

- **Open the editor:** [nfsc.divon.eu](https://nfsc.divon.eu/)
- **Guides:** [nfsc.divon.eu/guides/](https://nfsc.divon.eu/guides/)

![NFS Carbon Save Editor with a career save open](assets/web.png)

## Features
- **Career garage (up to 10 cars)**
  - Add bonus cars and the tuned Quick Race cars from your save. The cars you own stay.
  - Heat, impound strikes, infractions and bounty of each car.
- **Unlocks**
  - Car lot cars and Quick Race cars, all at once or one by one.
  - Performance packages, aftermarket parts, body kits, rims, paint, Autosculpt and vinyls.
- **Profile and bank**
  - Cash up to $999,999,999, profile name, get out of jail and impound strike markers.
  - Reward card tasks, career and online.
  - Replace or remove the CD key stored in the save, for downloaded saves that do not load.
- **Safe to try**
  - Undo any change (Ctrl+Z) and see a list of everything that changed before you download.
  - The checksums and the signature are rebuilt on download, also for a save that came broken.

## How to Use
1. Close the game. Press `Win + R` and paste `%USERPROFILE%\Documents\NFS Carbon`.
2. Open the folder of your profile and drop the file inside it (same name, no extension) on the editor.
3. Make your changes, download the save and put it back in the same folder under the same name. After a rename, make a new folder with the name of the downloaded file.

Keep a copy of the original save, or tick **Auto .bak** in the top bar. Add one or two cars at a time and check them in the game: adding five at once made it crash.

## Guides
- [Save file location](https://nfsc.divon.eu/guides/nfs-carbon-save-file-location/)
- [Save will not load](https://nfsc.divon.eu/guides/nfs-carbon-save-not-loading/)
- [Money on PC](https://nfsc.divon.eu/guides/nfs-carbon-money-cheat/)
- [Unlock all cars](https://nfsc.divon.eu/guides/nfs-carbon-unlock-all-cars/)
- [PC cheat codes](https://nfsc.divon.eu/guides/nfs-carbon-cheat-codes-pc/)
- [The save file format](https://nfsc.divon.eu/guides/nfs-carbon-save-file-format/)

## Other Games
- Most Wanted (2005): [nfsmw.divon.eu](https://nfsmw.divon.eu/) ([repository](https://github.com/Starladdey/nfsmw-save-editor))
- Underground 2: [nfsu2.divon.eu](https://nfsu2.divon.eu/) ([repository](https://github.com/Starladdey/nfsu2-save-editor))

## Not Supported
Xbox 360, PlayStation and other console saves. Story cars such as Nikki's Ford GT and the BMW M3 GTR: the save has no tuning data for them and the game crashes.

## Running Locally
Clone this repository and serve the folder with any static server, for example `python -m http.server 8000`, then open `http://localhost:8000`.

## Feedback
Found a bug or miss a feature? [Open an issue](https://github.com/Starladdey/nfsc-save-editor/issues) or write to info@divon.eu.

## Credits
- [NFS-Carbon-Save-Editor](https://github.com/TheLastOfLogic/NFS-Carbon-Save-Editor) by TheLastOfLogic: first public notes on the Carbon save structure.
- [hyperlinked](https://github.com/MaxHwoy/hyperlinked) by MaxHwoy: how the game hashes names.
- [NFSCarbonDLCUnlocker](https://github.com/NicknineTheEagle/NFSCarbonDLCUnlocker) by NicknineTheEagle: Collector's Edition unlock names.
- [NFS Wiki](https://nfs.fandom.com/wiki/Need_for_Speed:_Carbon/Cars): car pictures and data. PCGamingWiki: save paths.

The editor is under the [MIT License](LICENSE). Car pictures are screenshots of the game and belong to Electronic Arts.

Unofficial, non-commercial fan project. Not affiliated with or endorsed by Electronic Arts. Need for Speed is a trademark of Electronic Arts.
