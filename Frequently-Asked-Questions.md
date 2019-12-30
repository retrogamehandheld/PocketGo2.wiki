**Where are my configs and saves located? Everything is read only!**<br>
Only the /media folder is writable, to keep the system stable. Configuration and save files are located in /media/home/, in subfolders starting with a period, which typically indicates a hidden folder. 

**What do I do if my device starts boot-looping?**<br>
If you have configured USB network access and it's working (initial releases of this device's firmware had it not working) then you can log into the device via SSH or FTP and make modifications to get it to boot again. In order to do this, you need to open the Network app in the Settings tab, note the IP address if listed (it defaults to 10.1.1.2), and set this to "Allow logon without password" (it's fine, there's no WiFi).

If you haven't doine this ahead of time, you're SOL, and will likely have to re-flash.

**What the heck is the name of this thing??**<br>
It goes by many hames, because a single ODM manufacturer is building it, and branding it for several clients.  RetroMimi/Bittboy brand their version as the PocketGo, while in China it's branded as the Miyoo Max, while other companies brand it as the PlayGO. As far as we're aware, the branding is the only difference between the devices. 

**Where can I find (software)?**<br>
Start here: https://github.com/retrogamehandheld/OpenDingux


**What's the difference between this and the RG-350?**<br>
The RG-350 has two clickable analog sticks, but has the D-pad placed in a lower position than the PocketGo2, which is less comfortable for some. The PocketGo2 device only has one analog control, and it's a non-clickable slider rather than a stick, but that makes for a thinner, more pocketable profile. It also provides access to the "internal" SD card without disassembly. All of these items are matters of opinion rather than clear advantages. 

Probably the bottom line is that for analog gaming, the RG-350 may be better, and for D-Pad gaming the PocketGo may be better. 

**How do I report issues?**<br>
Hardware issues would be the responsibility of the manufacturer, and should be reported via whatever channel you purchased your device, though the Discord channels are always available to ask for advice.  Software for the OpenDingux operating systemn and its applications are supported by dozens of individual developers working in a volunteer capacity, each with their own development resources, websites, and GitHubs, but the Retro Game Handhelds Discord has set up a central issue-reporting Github for convenience's sake: https://github.com/retrogamehandheld/RG-350/issues (currently being used for general OpenDingux issues)

**My SD card doesnt work!**<br>
MicroSD cards greater than 32 GB come formatted with the exFAT file system. You must reformat your card as FAT32 before use. A Windows utility for formatting an SD card as FAT32 can be found here: http://www.ridgecrop.demon.co.uk/guiformat.htm

Please note that while ext2 and ext3 are technically functional as SD card filesystems, they are not recommended in most cases due to the relatively high number of I/O operations on the filesystem, which signficiantly shortens the life of the SD card.

**Can I install IPKs on my device?**<br>
No. An IPK is a package format used by the RetroFW operating system, which is used on other devices such as the LDK and RG-300. The OpenDingux operating system doesn't know what to do with IPK files, and instead uses the OPK package format for software. 

**I plugged my device into my PC and nothing happened?**<br>
This device doesn't use Mass Storage mode when connected to a PC. There's a method to connect over USB but the simplest method for transferring files is to just use a MicroSD card.

**I heard you can do some cool stuff connected to the PC though!**<br>
Normally you can, but unfortunately support hasn't been enabled in the PG2 kernel yet. 

**How do I install these OPK files?**<br>
OpenDingux has a package "management" system that's both simple and complex. All "installed" OPKs are stored in /media/data/apps on the device. To install an OPK, simply move it to this folder. To uninstall, delete it or move it out of this folder (I'd suggest moving it somewhere else in case you want to reinstall it again later). Unfortunately there's no way at this time to select an OPK file and have it automatically moved to the apps folder, but it's easy enough to copy off of the SD card to /media/data/apps.  

**How do I manually install software?**<br>
There are several software packages that already work and were never packeged as OPK files. However, installing them, while not as simple as installing an OPK file, isn't TOO difficult.<br>
1. Copy the folder containing your installation to /media/data/local/share (SFTP is suggested for this procedure, see the [Connecting to your PC](https://github.com/retrogamehandheld/RG-350/wiki/Connecting-to-your-PC) Wiki page) 
2. Go into the folder using your SFTP (or SSH) client and set the file to be executable by anyone (usually by adjusting properties, permissions, or the "chmod" command).
3. On the device, go to the tab where you want to add your new app, hit "Select" and choose "Add link to application."
4. Browse to your new folder and select your new executable (it won't appear here until you've marked it executable as in Step 2). 
5. There is no 5. You're done! 