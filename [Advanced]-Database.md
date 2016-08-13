A local database is created in 
```
%LocalAppData%\HeroesParserData\<version>\Database\
```
There will be two files `HeroesParserData.mdf` and `HeroesParserData_log.ldf`.

## Changing the database location
If you want to move the database for whatever reason, then you'll need to update the config file so the application knows where to look.

1. The config file `HeroesParserData.exe.config` is located at `...\HeroesParserData\<version>\`
2. Edit the file and go to the connection strings section. 
3. Update the `attachdbfilename` attribute to where your database is located at.
```
attachdbfilename=|DataDirectory|\Database\HeroesParserData.mdf;
```





