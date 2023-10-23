# Snap snapshot backup & restore

Snapshots of Nextcloud snap can be created with the snap snapshot utility. This works for random snapshots or as an automated backup script/cronjob and has the added convenience of easy Nextcloud snap migration to a new device. 

[Snap snapshot documentation](https://snapcraft.io/docs/snapshots) \
[Example backup script](https://github.com/scubamuc/scubamuc.github.io/blob/scubamuc/wiki-md/NEXTCLOUD.snap--backup_snap-snapshot.md#nextcloud-snap-snapshot)

## Backup Nextcloud snap with snap snapshot

Snap snapshot will backup the entire Nextcloud snap including configuration, apps, certificates, database and data into a compressed file (*.zip) located in `/var/lib/snapd/snapshots`.

### Procedure

* stop Nextcloud snap  `sudo snap stop nextcloud`
* save Nextcloud snap  `sudo snap save nextcloud`
* start Nextcloud snap `sudo snap start nextcloud`
* find snapshot (*.zip) in `/var/lib/snapd/snapshots` and copy/move to wherever

## Restore or migrate Nextcloud snap with snap restore

When migrating to a new device, be sure that Nextcloud snap is installed on the target device. \
Snap restore restores the entire Nextcloud snap including configuration, apps, certificates, database and data.
> Note: snap restore is not incremental and will completely replace existing installation.

See documentation in `man snap` and [snapcraft](https://snapcraft.io/docs/snapshots#heading--restoring)

### Procedure

* Copy/move compressed file (\*.zip) to `/var/lib/snapd/snapshots`
* Discover snapshot-ID using `snap saved`
* Issue command `sudo snap restore "snapshot-ID"` 

