# Settings->**Misc**
### Use native Ffmpeg binding
- When this options is enabled, it will call ffmpeg functions natively instead of spawning a new ffmpeg.exe process. This is MUCH(!!) faster.
  - WARNING: Must use the latest SHARED and STABLE ffmpeg version. If something goes wrong then whole program will crash.
- Default value = (**Windows=enabled, otherwise=disabled**)
- By default this value is enabled on Windows platform, because the Windows MSI package comes with the correct ffmpeg binaries.

### Max Degree Of Parallelism
- Limits the quantity of simultaneous tasks. A value of -1 leaves it up to the system to decide.
- Default value = **-1**
- The search generally executes faster with a higher value, but it also consumes more CPU processing.
- A value of 1 is recommended when troubleshooting or debugging MediaFileDuplicateFinder (**MFDF**).

### Always retry failed sampling
- When this options is enabled, scan engine will try to generate thumbprints of failed entries each time it is run. Otherwise consecutive attempt will be taken only after cleanup of the database.
- Default value = disabled (**unchecked**)

### Scan against non-existing files
- If checked non-existing files which have all necessary information are included.
- Default value = disabled (**unchecked**)

### Scan against entire database
- If checked, scan is also performed against entire database unless database files are excluded otherwise (i.e. exclude list, file path must contain, etc)
- Default value = disabled (**unchecked**)

### Hardware Acceleration
- Hardware acceleration mode of ffmpeg
- Default value = **auto**

### Custom FF Arguments
- FF(mpeg/probe) arguments passed to the end of the internal arguments.
- Default value = {empty}
- Most users can leave this empty.




