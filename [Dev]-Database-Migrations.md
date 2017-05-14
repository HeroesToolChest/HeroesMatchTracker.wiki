## Add Migrations   
Project: HeroesMatchTracker.Data  

Create new folder `Migration<X>_v<Y>`
 - X = Migration version
 - Y = Version of application that migration will be applied on
 - Example: `Migration6_v2_1_0`
   - Migration version 6 that will be applied to version 2.1.0 of the application

Folder will contain required migration file that has the same name as folder
- Example: Folder is `Migration6_v2_1_0`, so file will be `Migration6_v2_1_0.cs`

In Migration .cs file
 - `Version` variable needs to be set to migration version
 - Add `steps`
   - Will be straight up SQL code
   - **There is only one `steps` list**
   - Add to `migrations` variable
 - Add `addonSteps`
   - `addonSteps` list variable required but adding new MigrationAddons are optional
   - Are SQL code that relies on using C# code (for example, adding new columns)
   - Mulitple `MigrationAddon` can be added to `addonSteps`
   - Add `addonSteps` to `migrationAddons` variable

MigrationAddon<X>_v<Y>.cs file
 - X = Migration version
 - Y = Version of application that migration will be applied on
 - Each `MigrationAddon` file will have a _# appended to the end

### Finalizing Migrations
- In `<File>ContextMigrator.cs` file add the Migration object
- In project `Settings.settings`, up the migration version
