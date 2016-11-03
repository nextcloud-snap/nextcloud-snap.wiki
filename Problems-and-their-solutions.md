## Current

Snaps can't be updated sometimes when the Box is behind a VPN/proxy. It's mostly due to the fact that resuming (206) is not supported in snapd.

## Past

Unfortunately, a broken OS component was pushed to the Box at the end of September and the following process had to be followed to restore the Box to a working condition. This has now been fixed and the Nextcloud Box will auto-update, as intended.

### Windows

1. [Connect to the Box](https://github.com/nextcloud/nextcloud-snap/wiki/How-to-connect-to-the-Nextcloud-Box)
1. Type `sudo apt update && sudo apt dist-upgrade` and press "Enter"
1. Press the "y" key to accept the proposed changes
1. Type `sudo snap refresh ubuntu-core` and press "Enter"
1. Type `sudo snap refresh` and press "Enter"

*Note: You will be asked for a password. Type in the password you used for step 1*

*Note2: It's important to refresh all snaps after you're updated ubuntu-core*