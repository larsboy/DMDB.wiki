As part of the map analysis, Doom Map Database produces gameplay statistics, such as the ratio of ammo to monster health. Doom maps have a THING table with all the monsters, pickups, decorations etc. placed in the map. The thing type is specified here with a numerical ID, and DMDB uses a list of _Thing definitions_ to define the properties of each thing type. DMDB stores thing definitions in files (extension .thg), and comes with default definitions for some specifically supported games/engines. These are by default found in the same folder as the DMDB executable. These can be opened and also edited from the ThingDefs menu, and its possible to change which files to use in the application settings. In addition, DMDB currently has parsers for Dehacked and Decorate, the two most common ways to modify or define custom things, and use these in addition to the base files to produce correct thing definitions for each wad.

### Thing definition
These are the properties of the DMDB "ThingDef":
* ID: A.k.a DoomEd number, this is the number specifying the thing type in map data.
* Dehacked: Things which can be modified by a Dehacked patch have this number, and it is used to find the correct ThingDef when parsing Dehacked.
* Name: A text label. These are found in the Decorate format introduced by ZDoom, and can be used to match Decorate actors to ThingDefs. Note that the DMDB Decorate parser is case-insensitive, and will produce all-lowercase names.
* Category: DMDB applies a category to each thing. These are not always set correctly by the Decorate parser, but they play a very limited role in the map analysis.
* Hit points:
* Spawner: Indicates if the thing can create or reanimate monsters, thereby increasing the monster load of a map beyond the original population.
* Health
* Ammo
* Armor

### Editing thing definitions
TODO

### Map analysis