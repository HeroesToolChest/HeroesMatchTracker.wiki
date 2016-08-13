## Replays
Clicking on `Start` or `Start With Watch` will start the replay parsing.
- The application will scan the given replay location directory for replays
  - The table will only be populated with replays that are the same or greater date than the last parsed replay saved in the database
- Will be parsed one by one (single threaded)
- Parsed by the date of the replays file in ascending order

###Start
Parses all replays in the given replays location one by one until done.

###Start With Watch
Same as `Start` but will continuously monitor the replays locations for new Replays.  

## Status
There are 13 different statuses.  For the most part you will see `Saved`.
- `SqlException` and `Exception` means that something went wrong. Most likely a bug in the code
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

