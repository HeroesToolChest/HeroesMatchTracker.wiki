Here you will be able to parse and save your replays the database.  Also available is a [HOTS Logs uploader](https://www.hotslogs.com/Default) and a [HotsApi](http://hotsapi.net/) uploader.

# Replays
Clicking on `Re(Scan)` and then `Start` will start the replay parsing.
- The application will scan the given `Replays Location` directory and subdirectories for replays
- By the defaulted option `Latest Parsed Replay Date/Time`, the table will only be populated with replays that are the same or greater date and time than the latest parsed replay.
- Will be parsed one by one
- Parsed by the last modified date of the replays file in ascending order

### Re(Scan)
Scans the `Replays Location` directory and all of its subdirectories for replay files
- The table will be populated in ascending order in the order of the last modified date of the replay files

### Start
Parses all replays in the table by the date in ascending order one by one until done or stopped.

### Stop
Stops the current parsing.  

### Watch
If checked, the `Replays Location` directory will be periodically scanned for new replays and the replays will automatically be added to the table.
- The parsing process will not be stopped if all replays have been parsed

### Auto Scan on Start
If checked, clicking on `Start` will perform a `Re(Scan)` automatically and then start the parsing

### Auto Start on Startup
When the application starts up, a `Start` will be performed. Its recommend to have `Auto Scan on Start` checked as well.

### Manually Select Files
Allows you to select your own replays to be parsed.
- Will uncheck `Auto Scan on Start`

### Replays Location
The directory for the `Re(Scan)` to scan for replay files.  
- If the checkbox `Include Subdirectories` is checked then all subdirectories will be scanned

### Latest Parsed Replay Date/Time
The date and time that is used in `Re(Scan)` to determine if a replay should appear in the table
- The table will only be populated with replays that are the same or greater date and time than the latest parsed replay
- You can set your own date/time using `Set`
- `Default` will set the date/time to the latest parsed replay in the database
- `Clear` will set the date/time to year 1
- Note: You can only have one Scan Date/Time Options checked. It is recommended to have a `Latest Uploaded Replay` option check in one of the uploader sections if you are uploading replays.

### Last Parsed Replay Date/Time
Same as above in `Latest Parsed`, but instead it's the last parsed replay.

# Status
There are 15 different statuses.  For the most part you will see `Saved`.
- `ParserException`: The parser failed to parse the replay.
- `NotYetSupported`: The parser failed to parse a new replay build. The parser is out of date
- `SqlException`: There is most likely a bug in my code
- `TranslationException`: Hero name or Map name failed to translate. Check out [[Non-English Clients|Non-English-Clients]]
- `Exception`: There is a bug in the parser, outdated database, or bug in my code
- `ComputerPlayerFound`, `Incomplete`, `TryMeMode`, `UnexpectedResult`, `PreAlphaWipe`, `FileSizeTooLarge`, and `PTRRegion`: The replay is unsupported by the parser and there is nothing to worry about
- `FileNotFound`: The file existed when the scan initiated but has since been moved or deleted

Status | Description
------ | -----------
Success | Replay successfully parsed
Saved | Replay data saved in database
Duplicate | Replay already found in database
SqlException | Parsed, but failed to save in database
[[TranslationException|Non-English-Clients]] | Parsed, but did not save in the database
Exception | Failed, nothing saved
ComputerPlayerFound | Failed, nothing saved
Incomplete | Failed, nothing saved
TryMeMode | Failed, nothing saved
UnexpectedResult | Failed, nothing saved
FileNotFound | Failed, nothing saved
PreAlphaWipe | Failed, nothing saved
FileSizeTooLarge | Failed, nothing saved
PTRRegion | Failed, nothing saved
NotYetSupported | Failed, nothing saved
ParserException | Failed, nothings saved

## Failed Replays Log File
There is a failed replays log file `FailedReplays.txt` that is created in 
```
%LocalAppData%\HeroesMatchTracker\app-<Version>\logs
```
This file records the name of the replay and the status of the failed replays.

# Uploaders
- There are two uploaders, a HOTS Logs uploader and a HotsApi uploader

To enable a uploader, check the `Enable Uploader` option.
- Replays will only be uploaded if the replay was successfully saved to the database
- You may stop/start the upload feature at any time when parsing replays

### Latest Parsed Replay Date/Time
Same as above in the parsing options.
- Note: You can only have one Scan Date/Time Options checked. It is recommended to have a `Latest Uploaded Replay` option check in one of the uploader sections if you are uploading replays.

### Last Parsed Replay Date/Time
Same as above in the parsing options.

# Status
There are 7 different statuses for the HOTS Logs upload.

Status | Description
------ | -----------
Success | Uploaded successful
Duplicate | Already uploaded
Failed | Uploaded, but not a supported replay
UploadError | Could not upload
Maintenance | host is under maintenance
Uploading | In process of uploading 
FileNotFound | Could not retrieve the status from hotslogs.com
PreAlphaWipe | Very old/non-supported replay
