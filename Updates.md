This application uses [Squirrel.Windows](https://github.com/Squirrel/Squirrel.Windows) for automatic updates.
- Start the application, if there is an update, it will automatically be downloaded and installed
  - It will only update if the option `Update on Startup` is checked in the settings menu 
- In the settings menu, click the `Check for Updates` button, if there is an update the `Apply Update` button will be enabled, click it to update

**Note: If you manually download and install a newer version, it will delete your database.  So always use the auto-updater or backup your database. The database is located at** 
```
%LocalAppData\HeroesParserData\app-<Version>\Database\HeroesParserData.db
```

Starting with version 1.2.0, your database will be automatically backup to 
```
%LocalAppData\HeroesParserData\BackupDatabases\HeroesParserData.db
```
