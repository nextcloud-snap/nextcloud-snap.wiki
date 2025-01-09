# Apparmor profile syslog entries

see [apparmor](https://ubuntu.com/server/docs/apparmor):

+ install apparmor utilities on the host `sudo apt install apparmor-utils` 
+ run `sudo aa-logprof` to scan the logs for misbehaving apparmor profiles and correcting these

there are also additional apparmor profiles upstream which you could try to see if your log entries are reduced...

+ `sudo apt install apparmor-profiles-extra`

Documentation:

+ https://help.ubuntu.com/community/AppArmor
+ https://ubuntu.com/server/docs/apparmor

Discussion:

+ https://github.com/nextcloud-snap/nextcloud-snap/issues/2971
