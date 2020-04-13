# Wad entry
An entry in the _Wad_ table of DMDB represents one or more files which together contain the data for a map or a set of maps. A single .wad or .pk3 file is always the main file, providing the identity of the _Wad_ entry, but additional files to load with it should also be registered in the same entry, such as dehacked patch (.deh), separate music wad or bonus content. The wad file can be an _iwad_, containing the complete contents of a Doom-engine game, or it is a _pwad_, which depends on an iwad for the base content and is loaded on top of it to provide new content. The _Wad_ entry has one or more _Map_ entries.

### Core fields
* DBID: Internal database key. Starts at 1 is is incremented for each new addition, so will indicate the chronological order of addition to the database.
* Main file: Name of the main .wad or .pk3 file. When there are multiple files, the wad analysis will typically select the file with the most maps. The hash of this file is used as a unique identifier for the _Wad_ entry.
* File size
* MD5 hash
* Additional files
* Wad title
* Iwad
* Is iwad
* Engine
* Play style
* Year released
* idgames ID
* Content flags
* Ext.Rating

### Personal fields
* Rating
* Total playtime
* File present

### Text fields
* Resources
* Port notes
* Web links
* Description/review