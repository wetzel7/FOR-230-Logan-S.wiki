### File Operations

### Intro

NTFS stores two sets of timestamps for each file in different attributes within the Master File Table (MFT). Both contain MACB/MACE timestamps (Modified, Accessed, Changed, Born/Created) but they serve different purposes and have different forensic value

#### $STANDARD_INFORMATION (0x10)

* Timestamps displayed in windows explorer (what users see)
* Easily modified by users and applications
* Updated when file properties change

Forensic Value: Less Reliable - Can be modified by timestomping tools

#### $FILE_NAME (0x30)

* System-maintained timestamp in parent directory's view
* Harder to modify (requires low-level tools)
* Updated when file is created/moved/renamed in directory

Forensic Value: More Reliable - Often survives timestomping attempts

#### When Modified < Created

<img width="236" height="59" alt="image" src="https://github.com/user-attachments/assets/343fdfd4-6c6a-4ffa-adb0-9daeb1cca5aa" />

When a Modified date is earlier than a created date, there can be multiple reasons

In windows, when copying a file, the created date is updated, the modified date stays the same, and the access date is also updated, meaning it is possible that the modified date to be earlier (the same as the original file) than creation and access times (standard information attribute)

* When moving a file, The created and access dates stay the same unless moving volumes, ie C: to D:

* When Modifying/Saving an existing file, the only updated attribute would be the Modified date

When accessing a file, the access date stays the same, however on windows xp and prior non NTFS volumes it is updated

#### Accessed Timestamp Caveats

* By default, accessed timestamps do not change in windows 10 if a file is opened
* Can be enabled/disabled in the registry (NtfsDisableLastAccessUpdate)
* The NTFS file system delays updates to the last access time for a file by up to 1 hour after the last access

<img width="637" height="215" alt="image" src="https://github.com/user-attachments/assets/2218684f-fe1e-4b02-9080-4c7ee5c96133" />

#### Entry Modified Timestamp

* Changes for every operation
> Creation
>
> Modification
>
> Access
>
> Copy
>
> Rename

#### $STANDARD_INFORMATION and $FILE_NAME

What modified when cheat sheet

<img width="743" height="531" alt="image" src="https://github.com/user-attachments/assets/9c13e007-6885-4b1e-9a65-89b3bb573236" />


### Timezones

#### Intro

Timestamps play a major role in forensic investigation
* Report the date and time an activity took place
* Build timeline of events

The standard formats for most timestamps include:
* YYYY-MM-DD hh:mm:ss
* MM-DD-YYYY hh:mm:ss
* "Month" DD, YYYY, hh:mm:ss

* 24h Universal Time Coordinated (UTC)