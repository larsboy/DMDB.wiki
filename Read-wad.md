The Doom Map Database reads content files for Doom-engine games. It can produce detailed reports on the contents, and it can create _Wad_ and _Map_ database entries based on this. You can either _Read wad_, to analyse a single package, or _Read folder_, to directly create or update database entries for all files in a folder. This page describes the first option. It can be used not just to create database entries, but also for the wad and map analysis reports it produces.

### Supported files
* The main file must be either a **wad** or a **pk3**.
* Additional files can be added to the Wad analysis and included in the Wad database entry. In addition to .wad and .pk3 files, this currently includes **deh** files (for external Dehacked patch).
* **Zip** archives, including nested zips. All wad, pk3 and deh files found in the zip will be added to the Wad analysis.

#### Supported content
* Any of the original Doom-engine games, and pwads for these games.
* Dehacked modifications.
* Additional wad lumps for Boom, Legacy, ZDoom and GZdoom families of ports.
* Maps in original/Boom, Hexen/ZDoom and UDMF formats.
* Nodes in the original and variety of extended and GL formats (but not compressed nodes).
* Map things for Doom, Heretic, Boom, ZDoom/GZdoom and Skulltag.
* Decorate for new/modified map things.

#### Limitations
Firstly, note that the database only allows entries for a file (or set of files) which contains maps.

The zip implementation in DMDB supports the most commonly used compression methods, but there are some old archives with unsupported methods. Unsupported files can be copied to the _failed_ folder of the database (mainly useful when processing a folder of many files, to easily find those which require manual attention). Such a zip needs to be uncompressed with an external tool like 7-Zip. The application is also unable to handle file names starting with hashtag - there exists a few such wads (rename to process with DMDB). When working with nested zips, it is possible to find two wads with the same name in the same package (in separate inner zips). Only the first file found will be used.

### Wad classification
Reading the file, the application tries to deduce the _Iwad_ and _Engine_ type it is for. A dialog is shown, allowing you to adjust this classification. This helps the map analysis be correct. See _Iwad_ and _Engine_ under [Wad core fields](https://github.com/larsboy/DMDB/wiki/Wads#core-fields) for more.

![Screenshot](https://raw.githubusercontent.com/wiki/larsboy/DMDB/img/wadreport.png)

### Wad report
The _Wad report_ window has a textual report on the contents of the file(s) read. It lists key characteristics, like size and number of lumps, counts of the various types of lumps found, and content of some lumps of special interest for maps, such as Dehacked, Decorate and Mapinfo. On the right is a list of maps found. Click on one of these to produce a map analysis report on the map.

The following buttons can be found in the bottom of the window:
* **Add file..** (if not zip): If reading a wad or pk3 directly, additional files can be added to the report, such as an external Dehacked path or music wad. If you will create a wad entry in the database, make sure to include all content files which belongs to the wad, for a complete entry.
* **Remove file..** (if zip): If reading a zip with multiple files, files can be removed from the report.
* **Map things..**: Opens the table of _Thing definitions_ which will be used to analyse the maps. This is based on the Wad classification (iwad and engine), and modified with content from any Dehacked or Decorate in the wad. Modified lines are highlighted. Double-click a line to edit it. See the [Thing definitions page](https://github.com/larsboy/DMDB/wiki/Thing-definitions) for more.
* **Aspects..**: Toggle which aspects of Wad and Map entries to populate when creating or updating database entries. All aspects are enabled by default. You may want to turn off some aspects if you are updating existing entries where you have made changes you don't want to overwrite. There is also an option to copy archives the application is unable to process into the _failed_ folder of the database. Note that your choices are persistent, and will be the new defaults the next time you process a wad.
* **Add to database**: Creates or updates a wad database entry based on the report contents ([more below](https://github.com/larsboy/DMDB/wiki/Read-wad#add-to-database)).
* **Discard**: Close the window without adding the wad to the database.

### Map report
The _Map report_ presents the analysis of a single map. This includes numbers for map geometry, nodes and other compiled structures, and texture usage. The main effort in DMDB lays in the gameplay analysis, based on _Thing definitions_. The [Thing definition page](https://github.com/larsboy/DMDB/wiki/Thing-definitions) describes this. Note that the report has the gameplay stats for each of the three skill levels which can be differentiated in the map data, while only the highest (UV) is brought over to the database entry.

#### Area calculation
The map analysis also computes the total square area of all the sectors of the map. This is done by using the BSP tree (nodes) of the map data, as this is the data structure which divides the map into simple polygons. It therefore requires nodes to be included and in a supported format (all formats should be supported, except compressed nodes), otherwise it will be 0. Nodes from early node-builders can have errors and inaccuracies, which will be reflected in the calculated area, but this is mitigated by checking against the boundaries of map geometry.

The square area is reported in map units, which match pixels in the original texture resolution. A sector of 1024x1024 will have an area of 1,048,576. In the database, we call this 1 "Mega Unit", giving the area in MUs for a more manageable figure. For instance, Doom's E1M1 has a square area of 4.3 MU. The biggest map in this iwad, E3M6, is 30 MU.

### Add to database
The analysed wad can be entered into the database. This creates a single _Wad_ entry, and a _Map_ entry for each map. See the [Wads page](https://github.com/larsboy/DMDB/wiki/Wads) for a description of the wad database entry, and the [Maps page](https://github.com/larsboy/DMDB/wiki/Maps) for the map entry. Understand that a _Wad entry_ can include more than one wad or pk3 file, but that it always has one main file, and additional files should be directly related as part of the same package, loaded together or providing bonus content in the game. Note that not all information in the reports go into the database. The database fields are selected to represent key properties, while the reports are more extensive.

#### Map template
If there are more than one map in the wad, you will be presented with the _Map template_. This allow providing common values for a subset of the map fields, to be applied to all map entries. If all maps are made by the same author, this can be set here. Note that for _Game modes_, the map analysis provides best-guess values for each map, and any choice you make in the template will also be modified based on the existence or not of starting locations for the mode in the map.

#### Wad entry
Once the map analysis is done, the new Wad entry is shown. Here you can remove map entries (select the map in the list and click the minus button below), for instance to weed out empty or non-gameplay maps. The entry is only added to the database when you click _Save_.

#### Update existing entry
If a wad entry based on the same main file (matching hash) is already found in the database, you will be asked if you want to update this entry. If there exists a wad entry with the same file name for the main file (but different hash), you will be asked if you want to update the existing entry (changing its hash) or create a new entry.