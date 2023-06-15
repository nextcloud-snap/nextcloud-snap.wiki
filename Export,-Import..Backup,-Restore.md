# Nextcloud snap export & import

## Export Nextcloud snap with nextcloud.export

**View Options:** 
```
sudo nextcloud.export -h
```
```
Usage:
    nextcloud.export [OPTIONS]
    Export data suitable for migrating servers. By default this
    includes the Nextcloud database, configuration, and data
    (equivalent to running nextcloud.export -abcd).

Available options:
    -h: Display this help message
    -a: Include the (non-default) apps
    -b: Include the database
    -c: Include the config
    -d: Include the data (can be quite large)
```
**Procedure**

1\. Create an export with `sudo nextcloud.export`. The export is created in the backup directory `/var/snap/nextcloud/common/backups`

2\. Move/copy export from backup directory: `/var/snap/nextcloud/common/backups` to wherever

> This works as an automatic cronjob (as root) or for random backups. The backup may be moved/copied wherever. Basically there is no downtime. But it is recommended to enable maintenance mode while exporting to freeze the state of your data. Downtime will depend on your resources and data.

## Restore Nextcloud snap with nextcloud.import

**View Options:** 
```
sudo nextcloud.import -h
```
```
Usage:
    nextcloud.import [OPTIONS] <backup dir>
    Import data exported from another Nextcloud snap instance.
    By default this imports the database, config, and data
    (equivalent to running nextcloud.import -abcd).

Available options:
    -h: Display this help message
    -a: Include the (non-default) apps
    -b: Include the database
    -c: Include the config
    -d: Include the data (can be quite large)
```
The path needs to be available from within confinement, so copy/move the export in `/var/snap/nextcloud/common` or `/var/snap/nextcloud/current/` somewhere. User **root** needs to be the owner.

**Procedure**

* when moving to new device, be sure to install Nextcloud snap first
* nextcloud.import replaces previous installation incl. DB and data

1\. Copy/move export to restore directory: `/var/snap/nextcloud/common/` or `/var/snap/nextcloud/current/` somewhere

2\. Issue command including path to restore directory: `$ sudo nextcloud.import /var/snap/nextcloud/common/...`

**Make sure the path is within Snap [confinement](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#snap-confinement-in-nextcloud-snap):**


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
