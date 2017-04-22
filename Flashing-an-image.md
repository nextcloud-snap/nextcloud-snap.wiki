You can make a backup of your SD Card image, [instructions here.](https://github.com/nextcloud/nextcloud-snap/wiki/How-to-backup-your-SD-card)

You can get original SD card images [from our download server.](https://download.nextcloud.com/server/images/)

**Note** that the images for Pi2 and Pi3 are different!

**Note** that if you have a fresh sd card with a new image, **it will format the hard drive** irrespective of what is on it. If you don't want this to happen:

1. Plug the SD card in a card reader connected to a laptop or desktop computer
1. Open the SD card's 1st partition
1. Open the cmdline.txt file
1. Modify "root=/dev/sda2" to "root=/dev/mmcblk0p2"
1. Plug the SD card back into the Raspberry Pi 2
1. Power on

## Windows

1. Download Rufus from https://rufus.akeo.ie/
1. Launch Rufus
1. Select your SD card under "Device".
1. Under "Create a bootable disk using", click on the CD-ROM icon next to it
1. Switch the file type filter from ISO to "* all files"
1. Select the extracted `.img` file that you have downloaded or backed up
1. Click on Start and wait a few seconds for the image to be written to the SD card
1. Click on Close

## Linux
Insert the SD Card and figure out which device it was assigned by viewing syslog.

```
# dmesg |tail

[576857.695594] scsi 8:0:0:0: Direct-Access     SanDisk  SDDR-113         9412 PQ: 0 ANSI: 0
[576857.695999] sd 8:0:0:0: Attached scsi generic sg2 type 0
[576857.879896] sd 8:0:0:0: [sdc] 7744512 512-byte logical blocks: (3.97 GB/3.69 GiB)
[576857.880613] sd 8:0:0:0: [sdc] Write Protect is off
[576857.880615] sd 8:0:0:0: [sdc] Mode Sense: 03 00 00 00
[576857.881387] sd 8:0:0:0: [sdc] No Caching mode page found
[576857.881389] sd 8:0:0:0: [sdc] Assuming drive cache: write through
[576857.892594]  sdc: sdc1 sdc2
[576857.894960] sd 8:0:0:0: [sdc] Attached SCSI removable disk
[576858.230304] EXT4-fs (sdc2): mounted filesystem with ordered data mode. Opts: (null)
```
On this system it was assigned _/dev/sdc._

Use dd to write the image to the card.

```
# dd if=./Nextcloud_sdcard.bin of=/dev/sdc

7744512+0 records in
7744512+0 records out
3965190144 bytes (4.0 GB, 3.7 GiB) copied, 187.631 s, 21.1 MB/s
```
Where _if_ is the input file(the device) and _of_ is the output file.

You may need to be root to run this, so you can use _sudo_ or _su_ to root before running the write. Be sure to not write to the wrong drive, it would overwrite all data!

## macOS

Insert the SD Card and figure out which device it was assigned by using diskutil.

`diskutil list`

For example, the SD Card could be something like _/dev/disk2_ - we're working with this example right now.

Flash the image with the following:

`sudo dd bs=1m if=./Nextcloud_sdcard.bin of=/dev/disk2`

After flashing, securely remove the SD Card from the system.

`sudo diskutil unmountDisk /dev/disk2`