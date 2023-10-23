# Snap snapshot backup & restore

Snapshots of Nextcloud snap are created with the Snap snapshot utility. This works for random snapshots or as an automated backup script/cronjob and has the added convenience of easy Nextcloud snap migration to a new device when needed. 

[Snap snapshot documentation](https://snapcraft.io/docs/snapshots) \
[Example backup script](https://github.com/scubamuc/scubamuc.github.io/blob/scubamuc/wiki-md/NEXTCLOUD.snap--backup_snap-snapshot.md#backup-nextcloud-snap-using-snap-snapshots)

## Backup Nextcloud snap with Snap snapshot

Snap snapshot will backup the entire Snap including configuration, apps, certificates, database and data into a compressed file (*.zip) in `/var/lib/snapd/snapshots`

* snap stop nextcloud  `sudo snap stop nextcloud`
* snap save nextcloud  `sudo snap save nextcloud`
* snap start nextcloud `sudo snap start nextcloud`
* find snapshot (*.zip) in `/var/lib/snapd/snapshots` and copy/move to wherever

## Restore Nextcloud snap with Snap restore

* When moving to new device, be sure that Snap an Nextcloud snap is installed
* Snap restore restores the entire Snap including configuration, apps, certificates, database and data
* See documentation in `man snap` and [snapcraft](https://snapcraft.io/docs/snapshots#heading--restoring)

1\. Copy compressed file (\*.zip) from backup media to `/var/lib/snapd/snapshots`

2\. Discover snapshot-ID using `snap saved`

3\. Issue command `sudo snap restore "snapshot-ID"` 

