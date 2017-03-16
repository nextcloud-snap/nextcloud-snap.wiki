# Work In Progress

If you want to switch from Raspberry Pi 2 to Raspberry Pi 3, your need to upgrade your image first.

## Where can I find the new image?

Link to the released image: https://oem-share.canonical.com/partners/irvine/share/temp/ubuntu-core-16-armhf-rpi2-rp i3-installer-20170217.img

## Create an account on Ubuntu SSO

For security reasons, you now need to create an account on Ubuntu SSO

1) Ubuntu SSO account is required to setup an user profile. User needs to create an Ubuntu SSO account before logging into Ubuntu Core 16. 
2) To create Ubuntu SSO account, go to ​https://login.ubuntu.com 
3) Complete account verification 

![](https://cloud.githubusercontent.com/assets/26001373/24001704/26c6b72c-0a5f-11e7-81d2-a11d5fdf236c.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001705/26fd1bd2-0a5f-11e7-9149-880de3fbf191.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001708/2702f836-0a5f-11e7-87d2-fe24f0d90f29.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001706/26fee7e6-0a5f-11e7-91fa-0002aff896c4.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001707/26ff9236-0a5f-11e7-8e48-3be264ebc1c7.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001709/2726ac5e-0a5f-11e7-8750-bc6447ca4956.jpg)

5) Link to the instructions how to generate SSH Key: https://help.ubuntu.com/community/SSH/OpenSSH/Keys  
6) For Window users, please refer to the following link about how to generate SSH key: https://support.rackspace.com/how-to/generating-rsa-keys-with-ssh-puttygen 
7) User needs a keyboard and a monitor plugged to the device to be able go through OOBE and complete the device configuration. 
8) Internet connection is required.

## Upgrade your image

### Copy * Ubuntu Core 16 installer image to SD card 

1) Plug SD card to a laptop/desktop 
page-5 
2) Unmount the SD card first: umount /media/​{user}​/​{mount point} 3. Issue the following command to write the image to SD card: sudo dd if=​ubuntu-core-16-armhf-rpi2-rpi3-installer-​{date}​.img​ of=/dev/​{MMC device}​ bs=32M;sync 
 * NOTE​: Additional methods (Windows/MAC) for writing image to an SD card may be found at  ​https://developer.ubuntu.com/en/snappy/start/raspberry-pi-2/  
 
## Boot the Raspberry Pi 3 device 

1) Plug SD card to Raspberry Pi 3 
2) Connect WD PiDrive, power, WD PiDrive Cable, ethernet cable, USB keyboard, HDMI cable to Raspberry Pi 3 
3) Power on Raspberry Pi 3 
4) After installation done, the writable partition will be set to WD PiDrive and reboot automatically 
5) After booting up Ubuntu Core 16, need to go through OOBE to create the default user (without default user, you still can access Nextcloud, but can not log into the system

## Out-Of-Box Experience (OOBE) 

1) At the beginning of OOBE, the device will prompt “Press enter to configure” 
![](https://cloud.githubusercontent.com/assets/26001373/24003556/15644198-0a64-11e7-9fb7-1779a4c92d59.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24003555/153f0630-0a64-11e7-879f-5f0d99ba0097.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24003557/15a7e150-0a64-11e7-8702-2636d06928b5.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24003775/aeac1e48-0a64-11e7-999e-9543c32e7f1d.jpg)
