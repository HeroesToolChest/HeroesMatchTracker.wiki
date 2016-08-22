# Replays
Clicking on `Re(Scan)` and then `Start` will start the replay parsing.
- The application will scan the given `Replays Location` directory and subdirectories for replays
- By the defaulted option `Latest Parsed Replay Date/Time`, the table will only be populated with replays that are the same or greater date and time than the latest parsed replay.
- Will be parsed one by one
- Parsed by the last modified date of the replays file in ascending order

###Re(Scan)
Scans the `Replays Location` directory and all of its subdirectories for replay files
- The table will be populated in ascending order in the order of the last modified date of the replay files

###Start
Parses all replays in the table by the date in ascending order one by one until done or stopped.

###Stop
Stops the current parsing.  

### Watch
If checked, the `Replays Location` directory will be periodically scanned for new replays and the replays will automatically be added to the table.
- The parsing process will not be stopped if all replays have been parsed

### Auto Scan on Start
If checked, clicking on `Start` will perform a `Re(Scan)` automatically and then start the parsing

### Manually Select Files
Allows you to select your own replays to be parsed.
- Will uncheck `Auto Scan on Start`

### Replays Location
The directory for the `Re(Scan)` to scan for replay files.  
- All subdirectories will also be scanned

### Latest Parsed Replay Date/Time
The date and time that is used in `Re(Scan)` to determine if a replay should appear in the table
- The table will only be populated with replays that are the same or greater date and time than the latest parsed replay
- You can set your own date/time using `Set`
- `Default` will set the date/time to the latest parsed replay in the database
- `Clear` will set the date/time to year 1

### Last Parsed Replay Date/Time
Same as above in `Latest Parsed`, but instead it's the last parsed replay.

## Fast Parse
Parses the relays in the table at a faster rate. It is only recommended to use `Fast Parse` if your willing to wait until all the replays in the table are parsed. The replays will be parsed out of order, so the `Latest Parsed Replay Date/Time` and `Last Parsed Replay Date/Time` will be incorrect.
- Select the number of threads to use before clicking `Start`
- Maximum is 1 less than the total threads on your computer
- Minimum is 3
- Does not work with `Watch`
- Does not work with `Auto Scan on Start`
- Disabled for computer with less than 4 threads
- Replays parsed out of order
- Will need to adjust the `Last/Latest Parsed Replay Date/Time` if process is interrupted or stopped

# Status
There are 13 different statuses.  For the most part you will see `Saved`.
- `SqlException` means that there is most likely a bug in my code
- `Exception` means that there is a bug in the parser
- `ComputerPlayerFound`, `Incomplete`, `TryMeMode`, `UnexpectedResult`, `PreAlphaWipe`, `FileSizeTooLarge`, and `PTRRegion` means that the replay is unsupported by the parser and there is nothing to worry about
- `FileNotFound` should never be shown

Status | Description
------ | -----------
Success | Replay successfully parsed
Saved | Replay data saved in database
Duplicate | Replay already found in database
SqlException | Parsed, but failed to save in database
Exception | Failed, nothing saved
ComputerPlayerFound | Failed, nothing saved
Incomplete | Failed, nothing saved
TryMeMode | Failed, nothing saved
UnexpectedResult | Failed, nothing saved
FileNotFound | Failed, nothing saved
PreAlphaWipe | Failed, nothing saved
FileSizeTooLarge | Failed, nothing saved
PTRRegion | Failed, nothing saved

## Failed Replays Log File
There is a failed replays log file `FailedReplays.txt` that is created in 
```
%LocalAppData%\HeroesParserData\app-<Version>\logs
```
This file records the name of the replay and the status of the failed replays.

