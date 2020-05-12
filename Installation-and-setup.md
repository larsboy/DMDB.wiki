### Installation
Windows binary can be downloaded from the [Releases page](https://github.com/larsboy/DMDB/releases).

There is currently no installer. Just unpack the files, and the application is ready to run (double-click DMDB.exe).

### Database
The application works with a database, which is stored in a folder in the local file system. You will be prompted to select a location on first startup, and you can change this later, so it is possible to work with multiple databases. The application comes with a sample database, folder idgamesDB, which is the result of analysing a dump of all wads in [idgames/levels](https://www.doomworld.com/idgames/levels/). If you have downloaded another database, unpack it and select its location. Otherwise, create or select a new folder. Make sure the folder is in a location where the application can write files.

DMDB is not a mature or well-tested application at the time of writing, and you are advised to make backups of your database, especially before and after major operations. The database folder contains a folder called _temp_, which it uses as temporary storage while processing files, and it can put zips it couldn't process in the _failed_ folder. If anything gets left behind here, it can safely be deleted.