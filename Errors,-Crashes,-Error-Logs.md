## Error/Warning/Info Logs
If your having problems with the application, you might want to check out the logs folder
```
%LocalAppData\HeroesParserData\app-<Version>\logs\
```

- If the application fails to start correctly, check out `_StartupLog.txt`
- Couldn't update, `UpdateLog.txt`

## Verify Xml files exists
If the issue is about any type of images not showing (such as talents), you will need to verify that application installed the needed xml files correctly. The xml files are located at
```
%LocalAppData\HeroesParserData\app-<Version>\Xml\
```


There should be four folders, `Heroes`, `HomeScreens`, `MapBackgrounds`, and `MatchAwards`

In the `Heroes` folder, there should be folders with build numbers (47479, 47903, 48027, etc...) and in each of those folder should be xml files of the Heroes and two text files (the number of xml files depends on the number of heroes for that build), like the image below shows
![eLog1](http://i.imgur.com/YDNkxdl.png)

In the 'HomeScreens' folder, there should be one file called `HomeScreens.xml`.

In the `MapBackgrounds', there should be xml files with all the maps.
![eLog2](http://i.imgur.com/UTPahic.png)

In the 'MatchAwards` folder, there should be xml files with all the awards (the number of xml files depends on the amount of awards for that build).
![eLog2](http://i.imgur.com/V0LpRJ6.png)



