An entry in the _Wad_ table of DMDB represents one or more files which together contain the data for a map or a set of maps. A single .wad or .pk3 file is always the main file, providing the identity of the _Wad_ entry, but additional files to load with it should also be registered in the same entry, such as dehacked patch (.deh), separate music wad, or bonus content. The wad file can be an _iwad_, containing the complete contents of a Doom-engine game, or it is a _pwad_, which depends on an iwad for the base content and is loaded on top of it to provide new content. The _Wad_ entry has one or more _Map_ entries - each _Map_ entry belongs to a _Wad_ entry.

![Screenshot](https://raw.githubusercontent.com/wiki/larsboy/DMDB/img/wad.png)

### Core fields
* **DBID**: Internal database key. Starts at 1 is is incremented for each new addition, so will indicate the chronological order of addition to the database.
* **Main file**: Name of the main .wad or .pk3 file. When there are multiple files, the wad analysis will typically select the file with the most maps. The hash of this file is used as a unique identifier for the _Wad_ entry.
* **File size**: Size in bytes of main file.
* **MD5 hash**: Hash of main file, used as unique identifier for the _wad_ entry. It is a 16 byte MD5 hash.
* **Additional files**: List additional files, separated by semi-colon, which has content for this _wad_ entry (separate resource wad, dehacked patch, bonus content, etc.).
* **Wad title**: Name of the wad. For a single-map wad, this is also used as map title.
* **Iwad**: The game this wad is for. For pwads, this specifies the iwad needed to play the wad. If entering an iwad into the database, select its type here. The application has a built-in list of known Doom-engine games recognized as iwads. There is also a _Custom_ option, for any iwads not in the list.
* **Is iwad**: Checked if this wad is itself an iwad.
* **Engine**: The main category of engine ("source port") needed to run the wad. Note that this categorisation does not capture details like different complevels or different versions of a source port. Such details should be entered in the _Port notes_ field. _Original_ means the wad should run with the original DOS executable for the given iwad (a.k.a. "vanilla"). _Limit-removing_ does not use specific port features, but will crash the original executable due to exceeding map geometry limits or containing non-standard lumps. _Custom_ indicates the wad has its own one-off executable built for it. Others are source ports which introduce new features. Not all existing source ports are currently covered by the supported engine categories (more will be added if the need arises).
* **Play style**: Used to distinguish between the original _2.5D_ (no jumping, no freelook) and _3D_ (wads meant to be played with a modern control scheme, and/or room-over-room). There is also _special_, to capture non-FPS games like side-scrollers.
* **Year released**: This will be automatically set from file timestamp, but you may in some cases want to change it manually. If a wad has been released in several revisions, in different years, it is a question of how you want to reflect this in the database. It is of course possible to include multiple versions of a wad, or just the most recent version (in which case you can still choose to use the original release year). Also note that year is only a wad field, it is not on individual map entries.
* **idgames ID** (not currently used): Numerical ID in the idgames database, for wads which can be found there.
* **Ext.Rating** (not currently used): Field reserved for an external (non-personal) rating of the wad, such as a community average.

### Content flags
Also part of the core fields are a set of content flags, to indicate additional content (other than map data) included in this resource. Use the _Resources_ text field if you want to give details.
* **Sprites**: Changed/new sprites (map things, weapons, etc.).
* **Textures**: Patches, flats and other textures for walls, floors and ceilings.
* **Other graphics**: Other than sprites and textures, such as titlepic.
* **Palette**: Palette data, such as PLAYPAL and colormaps.
* **Sounds**: Sound effects.
* **Music**: Music tracks.
* **Dehacked/BEX**: A Dehacked patch, or the Boom equivalent.
* **Monsters/items**: New or modified monsters or items. This could be in Dehacked form or port-specific definitions like Decorate.
* **Scripts**: Script lumps/files, such as ACS or ZScript.
* **GL nodes**: Map nodes in a GL format, indicating the wad is for a hardware renderer.

### Personal fields
A personal complement to the core data, stored separately.
* **Rating**: Your personal rating of the wad. For a single-map wad, this uses the map rating, while a multi-map wad has an independent wad rating. Rating is currently scaled to a 0-10 range.
* **Total playtime**: The sum of the playtime of each map in the wad.
* **File present**: To indicate if you have the wad in the local file system.

### Text fields
* **Resources**: To give a brief textual description of additional wad resources like graphics, sound and music, complementing the content flags.
* **Port notes**: To complement the _Engine_ category with compatibility information, such as errors occuring on certain ports/versions.
* **Web links** (not currently used): URLs, such as to an online review or description of the wad. The intention is to show these as clickable links.
* **Description/review**: Free text, to write what you want about the wad.