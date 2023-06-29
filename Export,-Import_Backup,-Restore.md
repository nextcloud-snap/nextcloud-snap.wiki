# 1. Nextcloud snap export & import

Nextcloud snap includes a CLI utility for exporting and importing data, apps, configuration and database.

## 1.1 Export Nextcloud snap with `nextcloud.export`

### View export options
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
### Procedure

* **`nextcloud.export` will backup the entire instance into a timestamped folder E.g. `20230101-153921`, inside `/var/snap/nextcloud/common/backups/`**

1\. Issue command: `sudo nextcloud.export`. 
The export is created in the backup directory `/var/snap/nextcloud/common/backups`

2\. Move/copy export from backup directory: `/var/snap/nextcloud/common/backups` to wherever

> After the export is complete the Snap will forget about it, so feel free to do whatever you like with it; one option could be to `tar` it, with a command like this:
`sudo tar -cvf 20230101-153921_nextcloud-backup.tar /var/snap/nextcloud/common/backups/20230101-153921`**

> This works as an automatic cronjob (as root) or for random backups. The backup may be moved/copied from `/var/snap/nextcloud/common/backups` to wherever. Basically there is no downtime. But it is recommended to enable maintenance mode while exporting to freeze the state of your data. Downtime will depend on your system resources and data volume.

## 1.2 Import Nextcloud snap with `nextcloud.import`

### View import options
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
### Procedure

* **When moving to new device, be sure to [install Nextcloud snap](https://github.com/nextcloud-snap/nextcloud-snap/wiki/install-Nextcloud-snap) first**
* **`nextcloud.import` replaces previous installation including apps, config, database and data depending on export/import options**

1\. Copy/move export to restore directory: `/var/snap/nextcloud/common/` or `/var/snap/nextcloud/current/` somewhere

2\. Issue command including path to restore directory: `sudo nextcloud.import /var/snap/nextcloud/common/...`

> The path needs to be available from within [confinement](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#snap-confinement-in-nextcloud-snap), so copy/move the export into `/var/snap/nextcloud/common` or `/var/snap/nextcloud/current/` somewhere. User **root** needs to be the owner.

**Make sure the path is within Snap [confinement](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#snap-confinement-in-nextcloud-snap):**

----
# 2. Snap snapshot backup & restore

Snapshots of Nextcloud snap are created with the Snap snapshot utility.

## 2.1 Backup Nextcloud snap with Snap snapshot

* Snap snapshot will backup the entire Snap incl. configuration, apps, certificates, database and data

[snapshot documentation](https://snapcraft.io/docs/snapshots)
* snap stop nextcloud  `sudo snap stop nextcloud`
* snap save nextcloud  `sudo snap save nextcloud`
* snap start nextcloud `sudo snap start nextcloud`
* find snapshot in `/var/lib/snapd/snapshots` and copy/move to wherever

>This works as an automatic cronjob (as root) or for random snapshots and has the added convenience of easy snap transfer to different server when needed. 

## 2.2 Restore Nextcloud snap with Snap restore

* When moving to new device, be sure that Snap is installed
* Snap restore restores the entire Snap incl. configuration, apps, certificates, database and data
* See documentation in `man snap` and [snapcraft](https://snapcraft.io/docs/snapshots#heading--restoring)

1\. Copy compressed file (\*.zip) from backup media to `/var/lib/snapd/snapshots`

2\. Discover snapshot-ID using `snap saved`

3\. Issue command `sudo snap restore "snapshot-ID"` 
