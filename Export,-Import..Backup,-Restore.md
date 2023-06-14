# Nextcloud snap export & import

## Export Nextcloud snap with nextcloud.export
* nextcloud.export
* compress export
* move/copy compressed export from backup directory: `/var/snap/nextcloud/common/backups` to wherever
* remove old exports from directory

This works fine as weekly automatic cronjob (as root) and for random backups. Compressed backup may be moved wherever.
Basically there is no downtime. But it's recommended to enable maintencance mode while exporting to freeze the state of your data and prevent breaking it. Then the downtime depents on your resources and data.

## Restore Nextcloud snap with nextcloud.import

* when moving to new device, be sure to install Nextcloud snap first
* nextcloud.import replaces previous installation incl. DB and data

1\. copy/move compressed export file to restore directory: `/var/snap/nextcloud/common`

2\. uncompress export file in restore directory: `/var/snap/nextcloud/common`

3\. issue command `$ sudo nextcloud.import /var/snap/nextcloud/common/...`

**Make sure the path is within Snap [confinement](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#snap-confinement-in-nextcloud-snap):**

The path needs to be available from within confinement, so put it in `/var/snap/nextcloud/common` or `/var/snap/nextcloud/current/` somewhere.
User root needs to be the owner.

----
# Nextcloud snap snapshot & restore

## Backup Nextcloud snap with Snap snapshot

[snapshot documentation](https://snapcraft.io/docs/snapshots)
* snap stop nextcloud 
* snap save nextcloud 
* snap start nextcloud 
* find snapshot in `/var/lib/snapd/snapshots` and copy/move to wherever

This works fine as weekly automatic cronjob (as root) and has the added convenience of easy snap transfer to different server when needed. Downtime depends on resources and data.

## Restore Nextcloud snap with Snap restore

* when moving to new device, be sure to install Nextcloud snap first
* snap restore replaces previous installation incl. certs, DB and data
* see documentation in `man snap` and [snapcraft](https://snapcraft.io/docs/snapshots#heading--restoring)

1\. copy compressed file (\*.zip) from backup media to `/var/lib/snapd/snapshots`

2\. discover snapshot-ID using `snap saved`

3\. issue command `sudo snap restore "snapshot-ID"` 
