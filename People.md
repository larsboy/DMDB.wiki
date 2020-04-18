The database has a _People_ table, to represent the makers of the maps. Currently, this aspect must be added manually to the map entries. Each map entry has two _Author_ slots, so that two authors can be assigned from the People table. It's still possible to assign more than two authors to a map, as a People entry can be a group comprised of a number of other entries (see _Groups_, below). To set the same author on all maps in a wad, use the _Map template_ dialog, available when adding a wad to the database and from the Wad entry in edit mode (_Edit all_ button).

![Screenshot](https://raw.githubusercontent.com/wiki/larsboy/DMDB/img/people.png)

### Naming
The _Person_ entry has four name fields: first and last (real) name, and up to two aliases. The application has a preference for how to show names, available in the application settings. Note that this affects what is displayed in tables, and therefore the sort order when sorting on names.
* Real (First Last): Prefer real names, only using alias for entries with no real name. First name first, ex: "John Romero".
* Real (Last, First): Prefer real names, but last name first, so that lists are sorted on last name. Ex: "Romero, John".
* Alias: Prefer aliases, only using real names for entries with no alias.

### Groups
It is possible to make Group entries in the People table. A group is a collection of other Person entries. So if you have all the original level designers for Doom in the database, you could make an "id software" entry for them. There are basically two reasons you might want to assign a group entry to a map:
* You know the group of people who made a wad, but you don't know who made which map in it. You can add all the people to a group and assign the group to each map.
* There are more than two authors of the map, and you want to include them all. You typically have to make a group entry specifically for this map, with all the people who worked on the map.

Note that when a group is used as author of a map, all entries in the group will be credited for this map, meaning that the map will be included in their map count. Also note that is is of course possible to make a regular (non-group) entry representing some group or company, if you don't need to explicitly represent the people in the group.

### Working with People
Enter the People table in edit mode to change the contents. Note that some options are available as buttons, while others are only available by right-clicking on an entry in the table.
* Edit: Allows you to add/change names, as well as edit the _Notes_ field, where you can put any text.
* Merge (right-click menu): Merging two entries deletes the first and replaces all references to it with references to the merged entry. Useful if you find you have two entries for the same person.
* Delete (right-click menu): Delete the entry, removing all entries to it.