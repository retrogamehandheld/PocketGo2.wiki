# Note: This is a placeholder based on the RG-350 update process, and needs to be verified still. Links have been removed. 

There are two methods for installing custom firmware, the flash method and the OPK method. Either is easily workable given that the firmware SD card (left slot) is accessible without opening the device. 

There is no OPK firmware update at this time. 

## OPK Update (None)
[Download Here]

# Installation
1. Copy the OPK to the "apps" directory in the root of your SD card. If the folder does not exist, create it.
2. After inserting the card into your device and starting, an "OS Update" Icon will appear on youe Applications Tab. Open it.
3. Use the "Start" button to select "Ok" as needed to proceed with the update.
4. System will reboot. After this point the updater OPK can be deleted. 

The latest flash-firmware release (installed to the left SD card) is 1.0

## v1.0_BASE 12-10-2019 Firmware (STABLE RELEASE)
### [Download Here](https://rs97.bitgala.xyz/Pocketgo%202/firmware/PocketGo2_v1.0_2019-12-10.img.7z?fbclid=IwAR0bzORewif-3adARxu6vN2ay5CyzfetgyM9qAqhwIs-Z3b7JBeNWAx4qS0)

## Installation 
**PLEASE MAKE A BACKUP FIRST BEFORE YOU FLASH THIS**

1. Remove the card from the left sd card slot (save it as a backup)
2. Make sure you completely wipe your new SD card including all the partitions 
2. Flash using Balena Etcher
3. Then finally extend the ext4 partition with diskgenius and your be good to go (some other partitions tools have had issues extending these partitions).

### See Changelogs below:
[Open 1.0 Changelog](https://rs97.bitgala.xyz/Pocketgo%202/firmware/changelog%20v1.0.txt)

## Reference Key for [Bitgala](https://rs97.bitgala.xyz/RG-350/localpack/) repository
* apps= aplications copy to /media/data/apps
* emulators= tested emulators copy to  /media/data/apps
* games= games that require no additional data copy to /media/data/apps
* ports= ports that require additional data in folders copy to /media/data/apps
