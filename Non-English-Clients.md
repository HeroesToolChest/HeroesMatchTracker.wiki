For non-English HOTS clients, when parsing you may come across a `TranslationException` for a replay. That means either a Hero name or a Map name (most likely this) could not be translated to its English equivalent.

To find the culprit, check out the log file TranslationReplays.txt in the Logs folder at 
```
%LocalAppData%\HeroesMatchTracker\app-<2.x.x>\Logs
```

The file will list the Map and Heroes names and whether it could translate the names correctly.  
- If its [Good] then it is a supported translation
- If its [Auto], then the Hero/Map name was automatically translated through its talents or map objectives
- If its [Unknown], then this is what caused the translation exception

**It is highly recommended to create an [issue](koliva8245/HeroesMatchTracker/issues) and let me know the [Auto] and [Unknown] names so I can get those added for future version of the application.**

## Manually Updating Language Translations
There is no need to wait for an update if you want those `TranslationException` replays to be parsed.  You can add the translations yourself.

**Please note that this only applies if the Hero or map exists already in the application (although you could create the necessary xml files if you wanted)**

Open up the `Xml` folder at 
```
%LocalAppData%\HeroesMatchTracker\app-<2.x.x>\Xml
```

The two folders that are important are `Heroes` and `MapBackgrounds`

### Updating Hero Names
- Inside the `Heroes` folder, open up `Heroes.xml`
- Search for the Hero name
- Inside the tag `<Aliases></Aliases>`, add your Hero name for your HOTS client's language (these are comma delimited, so add a comma before the name you're adding)
- Save the file and restart the application

### Updating Map Names
- Inside the `MapBackgrounds` folder, open the corresponding xml map file that could not translate
- Inside the tag `<Aliases></Aliases>`, add your Map name for your HOTS client's language (these are comma delimited, so add a comma before the name you're adding)
- Save the file and restart the application
