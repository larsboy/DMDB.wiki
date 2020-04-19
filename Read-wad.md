The Doom Map Database reads content files for Doom-engine games. It can produce detailed reports on the contents, and it can create _Wad_ and _Map_ database entries based on this. You can either _Read wad_, to analyse a single package, or _Read folder_, to directly create or update database entries for all files in a folder. This page describes the first option. It can be used not just to create database entries, but also for the wad and map analysis reports it produces.

### Supported files
* The main file must be either a **wad** or a **pk3**.
* Additional files can be added to the Wad analysis and included in the Wad database entry. In addition to .wad and .pk3 files, this currently includes .deh files (for external Dehacked patch).
* Zip archives. All wad, pk3 and deh files found in the zip will be added to the Wad analysis.

### Wad classification
Reading the file, the application tries to deduce the _Iwad_ and _Engine_ type it is for. A dialog is shown, allowing you to adjust this classification. This helps the map analysis be correct. See _Iwad_ and _Engine_ under [Wad core fields](https://github.com/larsboy/DMDB/wiki/Wads#core-fields) for more.

### Wad report
The _Wad report_ window has a textual report on the contents of the file(s) read. It lists key characteristics, like size and number of lumps, counts of the various types of lumps found, and content of some lumps of special interest for maps, such as Dehacked, Decorate and Mapinfo.
