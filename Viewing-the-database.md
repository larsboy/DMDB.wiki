This goes through the main user interface, with the windows, lists and dialogs to view and edit the database entries. The main application window is split horizontally in two or three parts. The main, central part is an entry list - either a wad or map list. The _Data views_ panel on the left is for selecting which wad or map entries to include in the entry list. A panel on the right shows some content for the currently selected entry in the list (this panel can be toggled in the settings). Double-click a line in the list to bring up an entry dialog with full content.

![Screenshot](https://raw.githubusercontent.com/wiki/larsboy/DMDB/img/main.png)

### Wad and map list
The main entry list allows you to browse all entries in a sorted and filtered view. There are two types of list - wad and map - depending on the currently selected data view. You can select exactly which columns to include in these lists in the application settings, in the _Wad list_ and _Map list_ tabs. Any field can have a column, including a number of wad fields in the map list. The list can be sorted on any column of numerical and textual values - click on the column header to sort. Note that while you can change column widths and column order, the order is not currently persisted so will be reset the next time the application is started.

### Data views
In the left-side panel you select the data view - what to show in the entry list (the initial view is _All wads_). The currently selected view is also indicated on the status line along the bottom of the window, with number of entries. The views are organised in a tree, with the following top-level elements:
* All wads/maps: List every entry in the database, either wads or maps.
* Map author...: Map view, filtering on a specific author from the _People_ table.
* Map style tag...: Map view, filtering on a specific style tag.
* New entries: New here means entries added since the last time the application was started.
* Wad filters: A lot of filters for wad entries. These allow filtering on the various categories and flags of wad entries, such as wads for a specific engine, iwad or year.
* Map filters: A lot of filters for map entries, for both wad and map fields.
* Wad/Map lists: Here you can create your own views, where you select specific entries for inclusion. See next section.

### Custom lists
These are the two last categories in the _Data views_ (left-side panel). A custom list is simply a named list of either wad or map entries which is stored in the database. Right-click on _Wad lists_ and select _New list_ to create a new custom list. You can rename a custom list at any time by clicking on an already selected list. To enter items into the custom list, you need to drag and drop them from the central list of wads. So you need to select another wad view, such as _All wads_, to find the entries you want to add. Then you drag them from the central list and drop them on the custom list name in the left panel. You can likewise create custom lists for map entries under _Map lists_. If you drag a wad entry onto a map custom list, all maps in the wad will be included in the list. You can remove entries from a custom list by selecting the custom list and then right-click on the entry in the central list, selecting _Remove from list_. And you can delete custom lists from their right-click menu.

Custom lists allow you to make both logical and personal collections, such as a map list for all Master Levels and lists of favorite wads of various types or a list of things to play next.

### Text search
The toolbar of the main window has a text search box. Text entered here is applied to the current wad or map data view.
* With one or two characters entered, and the list is sorted on a column of text, it selects the first entry in the list starting with the entered characters.
* With three or more characters entered, it becomes a search for this text anywhere in the textual fields in the entries of the list. The list is filtered to only show matches.

Note that so far only the core fields are searched, not the larger descriptive texts.

Various other sorted lists, such as people and tags, have text searches which work in the same way.

### Wad and map dialogs
Double-click an entry in the main entry list to bring up a dialog with all fields. A wad is either shown in a wad dialog, or a combined dialog which includes map fields. A map is either shown in a map dialog, or the combined dialog which includes the wad fields. You can select the dialog type in the application settings (and you can select either type from the right-click menu in the list).

The _Previous/Next_ buttons in the wad and map dialogs goes through the currently sorted and filtered list. The wad dialog has a list of maps, and these can be opened in a map dialog. The map dialog has buttons to access the wad entry, authors and any _Based on/Same as_ map entry. The combined dialog allows seeing the fields of one map entry at a time, selectable from the map list, together with the wad fields. By default, only the personal fields are editable in these dialogs. In edit mode (see next section) all stored fields are editable.

### Edit content
Firstly, note that while you can always read files to create new entries or edit personal fields, the rest of the content can only be modified in _Edit mode_. The edit mode can be toggled on the toolbar. You can then edit all fields in the map and wad dialogs, and you can work with the [People](https://github.com/larsboy/DMDB/wiki/People) and [Tags](https://github.com/larsboy/DMDB/wiki/Style-tags) tables. You can delete wad and map entries from their right-click menu in the main list. Keep in mind that there is no undo feature, and most changes are persisted right away (if you close a dialog with the top right cross, without navigating to another entry first, any current changes are cancelled). So be careful in edit mode, and make a backup of the database once in a while.