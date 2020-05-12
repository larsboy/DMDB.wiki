DMDB can generate quite extensive statistics from all the numerical data in the database. Once you have a good deal of entries, it can be interesting to look at the numbers. What was the average number of linedefs per map in 1994? How has it changed over the years? So far there are two types of statistics views: Tables organised by some category, like year, engine or author, and detailed statistics for one category. There are map statistics, where properties of each map are counted, and wad statistics. The views are available from the _Statistics_ menu. Some important things to note:

* The statistics will always be generated for the currently selected [Data view](https://github.com/larsboy/DMDB/wiki/Viewing-the-database#data-views) and [text search](https://github.com/larsboy/DMDB/wiki/Viewing-the-database#text-search) - i.e. what is shown in the main list. So if you have filtered to only show iwads, the statistics will be for the iwads. Combine the view filter with the statistics categorisation to get the statistics you want.
* Map statistics can be generated for any view. With a Wad view, all maps of the listed wads are counted.
* Wad statistics can only be generated for wad views, so this part of the menu will be grayed out if you are in a map view.

![Screenshot](https://raw.githubusercontent.com/wiki/larsboy/DMDB/img/statistics.png)

### Table by category
Each of the _Statistics by_ options gives a table with the maps or wads categorised according to some field in the first row, such as year, engine or author. Various counts and averages are given for each category. The table can be sorted on any column (click the column header). Double-click on a line to bring up a detailed report for that category.

### Detailed report
Extensive statistics for some collection of maps or wads. _Map statistics_ and _Wad statistics_ from the menu reports on the current data view. Double-clicking on a line in a statistics category table shows the detailed report for that line.