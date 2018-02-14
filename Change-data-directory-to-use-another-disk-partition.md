# Prerequisites

The partition you want to use must be mounted _somewhere_ in `/media/`. This is the only location the snap can access under confinement with the `removable-media` plug.

# Let's get started

1. Connect the `removable-media` plug as mentioned in the [README](https://github.com/nextcloud/nextcloud-snap/blob/master/README.md) in order to grant the snap permission to access external drives.
2. Decide where you want the new data to live. We'll use `/media/my/new/data`. Update the Nextcloud config to use it by editing `/var/snap/nextcloud/current/nextcloud/config/config.php` and making sure the `datadirectory` setting is pointing to the right place, e.g.:

```php
// ...
'datadirectory' => '/media/my/new/data',
// ...
```

3. Stop the snap from running for a moment:

        $ sudo snap disable nextcloud

4. Move (or copy) the current data directory to the new place:

        $ sudo mv /var/snap/nextcloud/common/nextcloud/data /media/my/new/data

5. Re-enable the snap:

        $ sudo snap enable nextcloud

And you should be up and running using external storage for Nextcloud's data.