# Snap snapshot backup & restore

Snapshots of Nextcloud snap can be created with the snap snapshot utility. This works for random snapshots or as an automated backup script/cronjob and has the added convenience of easy Nextcloud snap migration. 

[Snap snapshot documentation](https://snapcraft.io/docs/snapshots) \
[Example rotating backup script](https://github.com/scubamuc/scubamuc.github.io/blob/scubamuc/wiki-md/NEXTCLOUD.snap--backup_snap-snapshot.md#rotating-nextcloud-snap-snapshots-script-to-media-incl-logging)

## Backup Nextcloud snap with snap snapshot

Snap snapshot will backup the entire Nextcloud snap including configuration, apps, certificates, database and data into a compressed file (*.zip) located in `/var/lib/snapd/snapshots`. See what's [inside a snapshot](https://snapcraft.io/docs/snapshots#heading--anatomy).

See documentation in `man snap` and [snap snapshot documentation](https://snapcraft.io/docs/snapshots#heading--generating)

### Procedure

* stop Nextcloud snap  `sudo snap stop nextcloud`
* save Nextcloud snap  `sudo snap save nextcloud`
* start Nextcloud snap `sudo snap start nextcloud`
* copy/move snapshot (*.zip) in `/var/lib/snapd/snapshots` to wherever

> Note: `stop` and `start` is optional, but highly recommended.

## Restore or migrate Nextcloud snap with snap restore

When migrating be sure that Nextcloud snap is installed on the target device. \
Snap restore restores the entire Nextcloud snap including configuration, apps, certificates, database and data.
> Note: snap restore is not incremental and will completely replace existing installation.

See documentation in `man snap` and [snap snapshot documentation](https://snapcraft.io/docs/snapshots#heading--restoring)

### Procedure

* copy/move snapshot (\*.zip) to `/var/lib/snapd/snapshots`
* discover snapshot-id using `snap saved`
* restore snapshot `sudo snap restore <snapshot-id>` 

## Deleting snap snapshots

See documentation in `man snap` and [snap snapshot documentation](https://snapcraft.io/docs/snapshots#heading--deleting)

### Procedure

* discover snapshot-id using `snap saved`
* delete snapshot `sudo snap forget <snapshot-id>` 