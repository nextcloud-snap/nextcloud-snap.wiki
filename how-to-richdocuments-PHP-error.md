# Richdocuments error in Nextcloud snap logs

https://github.com/nextcloud/richdocuments/issues/3780

Error in Nextcloud logs:
```
"Could not boot richdocuments: OCA\\Richdocuments\\Service\\CachedRequestService::get(): 
```

Resolution: https://github.com/nextcloud-snap/nextcloud-snap/issues/2901

```bash
sudo /snap/nextcloud/current/bin/redis-cli -s /tmp/snap-private-tmp/snap.nextcloud/tmp/sockets/redis.sock
```

```
FLUSHDB
```

![grafik](https://github.com/user-attachments/assets/aa56960a-5726-4be0-b0a7-4a0220afd274)

error in log disappears! ✔