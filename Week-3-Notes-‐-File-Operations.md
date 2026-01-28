### NTFS

NTFS stores two sets of timestamps for each file in different attributes within the Master File Table (MFT). Both contain MACB/MACE timestamps (Modified, Accessed, Changed, Born/Created) but they serve different purposes and have different forensic value

#### $STANDARD_INFORMATION (0x10)

* Timestamps displayed in windows explorer (what users see)
* Easily modified by users and applications
* Updated when file properties change

Forensic Value: Less Reliable - Can be modified by timestomping tools