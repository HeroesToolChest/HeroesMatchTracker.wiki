Heroes Parser Data 1.5.9 is the last release for version 1 of the application. For version 2, the application has been renamed to Heroes Match Tracker. 

**Version 1 (Heroes Parser Data) will NOT CORRECTLY update to version 2 (Heroes Match Tracker)**.

Heroes Match Tracker must be manually download from the releases page.

## Migrating your Database
You can continue to use your database from version 1, however it will take a few steps to get the database moved over to version 2.
```
Please perform these steps before starting Heroes Match Tracker for the first time.
If already started then delete the Databases folder in %LocalAppData%\HeroesMatchTracker
```
1. Open up the HeroesParserData directory at `%LocalAppData%\HeroesParserData` (which is `C:\Users\<user>\AppData\Local\HeroesParserData` in case you don't know)

2. Open up the latest version folder of the application that you have (most likely it will be `app-1.5.9`)

3. In the `Database` folder, copy the file `HeroesParserData.db`

4. Go to `%LocalAppData%\HeroesMatchTracker`, and open the latest version folder (`app-2.x.x`)

5. Create a folder named `Database` and paste `HeroesParserData.db`

6. Run the `Heroes Match Tracker` application from the shortcut on your desktop and you should be good to go.

