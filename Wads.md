An entry in the _Wad_ table of DMDB represents one or more files which together contain the data for a map or a set of maps. A single .wad or .pk3 file is always the main file, providing the identity of the _Wad_ entry, but additional files to load with it should also be registered in the same entry, such as dehacked patch (.deh), separate music wad, or bonus content. The wad file can be an _iwad_, containing the complete contents of a Doom-engine game, or it is a _pwad_, which depends on an iwad for the base content and is loaded on top of it to provide new content. The _Wad_ entry has one or more _Map_ entries - each _Map_ entry belongs to a _Wad_ entry.

![Screenshot](https://raw.githubusercontent.com/wiki/larsboy/DMDB/img/wad.png)

### Core fields
* DBID: Internal database key. Starts at 1 is is incremented for each new addition, so will indicate the chronological order of addition to the database.
* Main file: Name of the main .wad or .pk3 file. When there are multiple files, the wad analysis will typically select the file with the most maps. The hash of this file is used as a unique identifier for the _Wad_ entry.
* File size: Size in bytes of main file.
* MD5 hash: Hash of main file, used as unique identifier for the _wad_ entry. It is a 16 byte MD5 hash.
* Additional files: List additional files, separated by semi-colon, which has content for this _wad_ entry (separate resource wad, dehacked patch, bonus content, etc.).
* Wad title: Name of the wad. For a single-map wad, this is also used as map title.
* Iwad: The game this wad is for. For pwads, this specifies the iwad needed to play the wad. If entering an iwad into the database, select its type here. The application has a built-in list of known Doom-engine games recognized as iwads. There is also a _Custom_ option, for any iwads not in the list.
* Is iwad: Checked if this wad is itself an iwad.
* Engine: The main category of engine ("source port") needed to run the wad. Note that this categorisation does not capture details like different complevels or different versions of a source port. Such details should be entered in the _Port notes_ field. Not all existing source ports are currently covered by the supported engine categories (more will be added if the need arises). _Original_ means the wad should run with the original DOS executable for the given iwad (a.k.a. "vanilla"). _Limit-removing_ does not use specific port features, but will crash the original executable due to exceeding map geometry limits or containing non-standard lumps. _Custom_ indicates the wad has its own one-off executable built for it.
* Play style
* Year released
* idgames ID
* Ext.Rating

### Content flags
Also part of the core fields are a set of content flags, to indicate additional content (other than map data) included in this resource.
* Sprites
* Textures
* Other graphics
* Palette
* Sounds
* Music
* Dehacked/BEX
* Monsters/items
* Scripts
* GL nodes

### Personal fields
* Rating
* Total playtime
* File present

### Text fields
* Resources
* Port notes
* Web links
* Description/review