## How-to change data directory by r00ta

User [r00ta](https://help.nextcloud.com/t/how-to-change-datadir-in-nextcloud-snap/205210) posted this quick and simple how to:

...install nextcloud with snap 

```bash
sudo snap install nextcloud 
```
then
```bash
sudo nextcloud.occ maintenance:install --data-dir <YOUR PATH> --admin-user <YOUR USERNAME>
```
then update the [trusted domains](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php#setting-trusted-domains)
```
/var/snap/nextcloud/44391/nextcloud/config/config.php
```
depending on your setup and finally
```bash
sudo nextcloud.occ maintenance:mode --off
```

