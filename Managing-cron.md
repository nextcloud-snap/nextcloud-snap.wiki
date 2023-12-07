# Managing `cron` in Nextcloud snap

### View `cron` configuration with "get":
```
sudo snap get nextcloud nextcloud.cron-interval
```
### Set `cron` configuration with "set":

value =10 in minutes
```
sudo snap set nextcloud nextcloud.cron-interval=10
```

### Restart `cron` manually 
```
sudo snap restart nextcloud.nextcloud-cron
```

### If `cron` fails after update
```
sudo nextcloud.occ background:cron
```

### Disable `cron`
```
sudo snap set nextcloud nextcloud.cron-interval=-1
```

### Enable `cron`

value =10 in minutes
```
sudo snap set nextcloud nextcloud.cron-interval=10
```
