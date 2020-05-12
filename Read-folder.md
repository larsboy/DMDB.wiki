The _Read folder_ option, found in the menu and toolbar, is for mass importing wads into the database. It performs the same wad and map analysis as [Read wad](https://github.com/larsboy/DMDB/wiki/Read-wad), but for each file in a folder, and it does not produce reports or ask you to acknowledge results. It simply attempts to enter one database _Wad_ entry for each supported file found in the selected folder, each with _Map_ entries for all maps. There are cases where you might want to use the single-wad approach, for instance if you want to check or edit the Thing definitions parsed from Decorate or Dehacked.

### Supported files
The process looks for three types of files in the folder: **wad**, **pk3** and **zip**. Each wad or pk3 is processed to produce one [Wad entry](https://github.com/larsboy/DMDB/wiki/Wads) in the database. For a zip file, a single Wad entry is created to represent all supported files found in the archive (wad, pk3, deh). If there are multiple wad/pk3 files, the one with the most maps will be the main file of the entry, and the rest will be listed as additional files. This matches the way wads are usually stored, so should work as expected.

Also see [limitations described for reading wads](https://github.com/larsboy/DMDB/wiki/Read-wad#limitations).

![Screenshot](https://raw.githubusercontent.com/wiki/larsboy/DMDB/img/dialogs.png)

### Options
Before starting to process the files, there are three pages of options you can set (basically the same things as you can set at various stages of the _Read wad_ process). Press _More..._ to advance to the next page, and _Start_ to start processing the files.
* Wad classification: To specify _Iwad_ or _Engine_ type for all wads. Leave blank for a best guess to be made in each case. See _Iwad_ and _Engine_ under [Wad core fields](https://github.com/larsboy/DMDB/wiki/Wads#core-fields) for more.
* Aspects to set: Toggle which aspects of Wad and Map entries to populate when creating or updating database entries. You may want to turn off some aspects if you are updating existing entries where you have made changes you don't want to overwrite, but keep in mind that the setting applies to all wads in the folder. The option to copy failed files to a _failed_ folder in the database is useful if attempting to read a large set of zips, making it easy to find the files which need manual attention. You can also toggle what to do if encountering files which are already in the database (matching hash). Either skip it or update the existing entry.
* Map template: [See description for single wad](https://github.com/larsboy/DMDB/wiki/Read-wad#map-template). Again, this applies to all wads processed, so you usually want to leave these blank.

### Processing
The progress dialog has a log listing each file processed. If there are errors, this will be indicated here. Once done, all successful entries will be in the database. There is a glitch with this dialog, where it can become unresponsive while files are processed, in which case it won't refresh until processing is finished.

Note that processing many large files can take some time, especially maps in UDMF format, as these amount to a lot of text parsing. It is therefore advised to process such files one by one.

![Screenshot](https://raw.githubusercontent.com/wiki/larsboy/DMDB/img/progress.png)