Once the Nextcloud box is locally reachable, you may want to connect it to the Internet. To enhance security, connecting your Nextcloud box now requires to create a user profile and a core system user on your Nextcloud box.

## Ubuntu SSO account for out-of-box experience (OOBE) 

First, user needs to create a Ubuntu SSO Account.

1) Ubuntu SSO account is required to setup an user profile. User needs to create an Ubuntu SSO account before logging into Ubuntu Core 16. 
2) To create Ubuntu SSO account, go to ​https://login.ubuntu.com 
3) Complete account verification 

![](https://cloud.githubusercontent.com/assets/26001373/24001704/26c6b72c-0a5f-11e7-81d2-a11d5fdf236c.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001705/26fd1bd2-0a5f-11e7-9149-880de3fbf191.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001708/2702f836-0a5f-11e7-87d2-fe24f0d90f29.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001706/26fee7e6-0a5f-11e7-91fa-0002aff896c4.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001707/26ff9236-0a5f-11e7-8e48-3be264ebc1c7.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24001709/2726ac5e-0a5f-11e7-8750-bc6447ca4956.jpg)

## Connecting to the Nextcloud box

You have two options:
* either you plug a keyboard and a monitor to go through the Out-of-the-box-experience and complete the device configuration
* or you can create a secure system user on their unmanaged Core device. Then they can log into the device and, for example, install new snap applications.

5) Link to the instructions how to generate SSH Key: https://help.ubuntu.com/community/SSH/OpenSSH/Keys  
6) For Window users, please refer to the following link about how to generate SSH key: https://support.rackspace.com/how-to/generating-rsa-keys-with-ssh-puttygen 
7) User needs a keyboard and a monitor plugged to the device to be able go through OOBE and complete the device configuration. 
8) Internet connection is required.

## Copy Ubuntu Core 16 installer image to SD card

You will find more informations [here](https://github.com/nextcloud/nextcloud-snap/wiki/Flashing-an-image)

## Out-Of-Box Experience (OOBE) 
1) At the beginning of OOBE, the device will prompt “Press enter to configure” 
![](https://cloud.githubusercontent.com/assets/26001373/24003556/15644198-0a64-11e7-9fb7-1779a4c92d59.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24003555/153f0630-0a64-11e7-879f-5f0d99ba0097.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24003557/15a7e150-0a64-11e7-8702-2636d06928b5.jpg)
![](https://cloud.githubusercontent.com/assets/26001373/24003775/aeac1e48-0a64-11e7-999e-9543c32e7f1d.jpg)

## Connect to NextCloud or the system 

After system boots up completely, the default hostname is set to “nextcloud”, and a MDNS service is also up, so if you would like to connect to Nextcloud in a local network: 
* Open a browser and use this URL: ​http://nextcloud.local​. 
* After a nextcloud user account is created, you can use ‘nextcloud.local’ to connect  to nextcloud from owncloud client and webdav 
 
After the OOBE is done completely, you can use SSH to log into the system: 
* $ ​ssh {default user}@nextcloud.local 
* Password: Ubuntu Core 16 uses SSH key of the default user to log in, so the private SSH key needs to be placed in the ~/.ssh folder. 

-------------------------------- 

By default, the Box can be reached easily via your browser on the local network, see the inlay which came with your Box for the URL. But if you want to log in through ssh, follow the instructions below.

## 1. Find the Box

You can first try to use the hostname defined in the Box, which is:

`ubuntu-standard.local` or `ubuntu-standard.localdomain` or `nextcloud.local` (see the inlay which came with your Box)

If that doesn't work, you can open a command prompt in your favourite OS and type:

`$ arp -a`

In the list of entries, if you're using a Raspberry Pi 2, you should see one which starts with:

`b8-27`

Use the IP address next to it as the URL to use to connect to the Box

## 2. Connect to the Box

1. Use [Putty](http://www.chiark.greenend.org.uk/~sgtatham/putty/) on Window or your Linux command line and open an SSH session using your Box's IP or internal hostname
1. Use the password/login ubuntu/ubuntu

## 3. Change your password

If you haven't done so already, you should change your SSH password

`$ passwd`

*Note: type your new password twice and make sure to remember it or you will lose access to the Box!*