## Resolve failed automatic update issues in Nextcloud snap

### 1. Check your logs to discover the cause of the update failure
* See [managing logs](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-logs)
* Run the [debugging script](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Issue-Debugging-Scripts#debugging-script)

### 2. Revert to last known good revision

Snaps were designed to have a robust upgrade story. In the case of the Nextcloud snap, every time it refreshes (updates), it takes a snapshot of the database and other version-specific things (not the raw data though, e.g. pictures and documents) and holds them alongside the old revision of the snap.

```
sudo snap revert nextcloud
```
With that command, you should be back up and running right at the moment before the update happened.

see [FAQ's](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#q-nextcloud-snap-stopped-working-after-an-automatic-update-what-can-i-do)

> [!TIP]
> ### 2.1 Backup your running snap now!
>This would be the perfect opportunity to create a complete Nextcloud snap backup including configuration, apps, certificates, database and data.
>
>* stop Nextcloud snap `sudo snap stop nextcloud`
>* save Nextcloud snap `sudo snap save nextcloud`
>* start Nextcloud snap `sudo snap start nextcloud`
>* copy/move snapshot (*.zip) in `/var/lib/snapd/snapshots` to wherever
>
>see [Backup, restore & migrate](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Backup-and-Restore)

### 3. Resolve auto-update issues

A prevalent cause of auto-update issues is attributed to [**incompatible third party apps**](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#known-incompatible-third-party-apps) due to [snap confinement](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#q-what-is-snap-confinement). Any apps requiring access to executable binaries will cause auto-updates to fail since these are not included in the snap. Disabling the [misbehaving apps](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#known-incompatible-third-party-apps) usually resolves the auto-update issue. Sometimes apps can be re-installed or re-enabled after successful manual refresh (update)... but may recur during the next auto-update.

[**Known incompatible third party apps**](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#known-incompatible-third-party-apps)

 If your Nextcloud interface is unavailable or in [**Maintenance mode**](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/backup.html#maintenance-mode), you can disable apps using the [**management console**](https://github.com/nextcloud-snap/nextcloud-snap/wiki/OCC-management-console) or command line:

1. List apps: ` sudo nextcloud.occ app:list` 
2. Disable app:  `sudo nextcloud.occ app:disable <appname>`
    * Remove app: `sudo nextcloud.occ app:remove <appname>` 
3. Refresh snap: `sudo snap refresh nextcloud`

