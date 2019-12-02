# Note: This is a placeholder based on the RG-350 update process, and needs to be verified still. Links have been removed. 

There are two methods for installing custom firmware, the flash method and the OPK method. The OPK method avoids having to open the device, but it's wise to replace the (rather cheap and unreliable) SD card that comes with the device, so the first update should use the flash method. 

The latest OPK release is 1.5.1  dated 10-27-2019. 

## OD Update (1.5.1) 10-27-2019-2  (STABLE RELEASE)
[Download Here]

# Installation
1. Copy the OPK to the "apps" directory in the root of your SD card. If the folder does not exist, create it.
2. After inserting the card into your device and starting, an "OS Update" Icon will appear on youe Applications Tab. Open it.
3. Use the "Start" button to select "Ok" as needed to proceed with the update.
4. System will reboot. After this point the updater OPK can be deleted. 

The latest flash-firmware release (installed by opening the device up) is 1.5.

## OD v1.5_BASE 10-23-2019 Firmware (STABLE RELEASE)
### [Download Here]

## Installation 
**PLEASE MAKE A BACKUP FIRST BEFORE YOU FLASH THIS**

1. Remove the internal sd card make sure you completely wipe it inc all the partitions 
2. Flash using Balena Etcher
3. Then finally extend the ext4 partition with diskgenius or any other partition tool and your be good to go.

### See Changelogs below:


## Reference Key for [Bitgala](https://rs97.bitgala.xyz/RG-350/localpack/) repository
* apps= aplications copy to /media/data/apps
* emulators= tested emulators copy to  /media/data/apps
* games= games that require no additional data copy to /media/data/apps
* ports= ports that require additional data in folders copy to /media/data/apps
