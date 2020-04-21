As part of the map analysis, Doom Map Database produces gameplay statistics, such as the ratio of ammo to monster health. Doom maps have a THING table with all the monsters, pickups, decorations etc. placed in the map. The thing type is specified here with a numerical ID, and DMDB uses a list of _Thing definitions_ to define the properties of each thing type. DMDB stores thing definitions in files (extension .thg), and comes with default definitions for some specifically supported games/engines. These are by default found in the same folder as the DMDB executable. These can be opened and also edited from the ThingDefs menu, and its possible to change which files to use in the application settings. In addition, DMDB currently has parsers for Dehacked and Decorate, the two most common ways to modify or define custom things, and use these in addition to the base files to produce correct thing definitions for each wad.

![Screenshot](https://raw.githubusercontent.com/wiki/larsboy/DMDB/img/thingdefs.png)

### Thing definition
These are the properties of the DMDB "ThingDef":
* **ID**: A.k.a. DoomEd number, this is the number specifying the thing type in map data.
* **Dehacked**: Things which can be modified by a Dehacked patch have this number, and it is used to find the correct ThingDef when parsing Dehacked.
* **Name**: A text label. These are found in the Decorate format introduced by ZDoom, and can be used to match Decorate actors to ThingDefs. Note that the DMDB Decorate parser is case-insensitive, and will produce all-lowercase names.
* **Category**: DMDB applies a category to each thing. These are not always set correctly by the Decorate parser, but they play a very limited role in the map analysis.
* **Hit points**: The damage the thing takes before dying or being destroyed. Note that the Decorate parser and default ThingDef files use a scale which is 1/10th of the technical health value, so that the hp value matches the average number of Doom bullets needed to kill the monster. For instance, the Doom imp has 6. Used to compute ratios. Things of category _Friendly_ does not contribute hit points in the calculations.
* **Spawner**: Indicates if the thing can create or reanimate monsters, thereby increasing the monster load of a map beyond the original population.
* **Health**: Health increase/restoration the item can give to the player. Note that this is in %, so not in the same scale as monster hit points. Used to compute a health ratio.
* **Ammo**: Ammo the item can give to the player, in the number of hit points it can deduct from the monster population (scaled as hit points, equivalent of number of bullets in Doom). Used to compute ammo ratio.
* **Armor**: Armor points the item can give to the player. Used to compute an armor ratio.

### Editing thing definitions
The thing definitions used as a basis to analyse supported games/engines can be found in the ThingDefs menu, and you can edit them (if you save new definition files, you can set which to use in the application settings). Double-click a row to edit it. Just keep in mind that this will affect the numbers produced in map analysis and stored in the database.

Thing definitions can be produced from Decorate, the actor definition format of ZDoom. Currently there is an option in the ThingDefs menu which attempts to parse every file in a specified folder, producing a thing definition table. Note that the Decorate parser in DMDB does not capture every aspect of the format, and that not all properties are explicitly defined in the Decorate script. You will need to go through the table and provide manual checks and fixes.

Finally it should be pointed out that setting the numerical values which defines how a thing affects overall gameplay stats is not always straight-forward, and there is some room for interpretation. For instance, how many health points is a mega-sphere? We could say 200, since it makes the player health 200 no matter how low it was before, but the player health is always above 0 when picking it up. The important thing is to understand how these attributes affect gameplay statistics, and set the values according to the wanted effect. Gameplay statistics will never be a totally accurate science anyway, since there are always factors not captured, like infighting. But the ratios do give a pretty good indication of map difficulty.

### Map analysis
When DMDB reads a wad, Iwad and Engine classification is used to select the base thing definitions. Then, any Dehacked or Decorate found is parsed, and the thing definitions are updated accordingly. Make sure to add any external .deh file, if it is not included in the wad/pk3. The Decorate parser supports things like inheritance and item drops, and even the oldest Decorate format should work, but keep in mind that this is not a complete Decorate implementation, so there may be missed aspects.

In the _Wad report_ dialog, press _Map Things..._ to see the complete ThingDef table which will be used to analyse the maps of this wad. New and modified entries will be highlighted. You can edit the entries in this table (this only affects the use in this wad). If the wad has extensive Dehacked or Decorate, it is a good idea to go through the highlighted modifications. Sort the table on Category, or focus on the numerical stats.

Open a Map report from the map list of the Wad report to see the complete analysis. Aspects of thing analysis:
* Thing count for each category, including unknown thing IDs.
* Detect if skill levels, coop and deathmatch are implemented.
* Gameplay statistics for each of the 3 main skill levels.
* Which weapons are found in the map on each skill level (things of category _Weapon_).