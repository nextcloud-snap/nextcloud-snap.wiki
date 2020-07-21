# Prerequisites

The partition you want to use must be mounted _somewhere_ in `/media/` or `/mnt/`. These are the only locations the snap can access under confinement with the `removable-media` plug. Connect the `removable-media` plug as mentioned in the [README](https://github.com/nextcloud/nextcloud-snap/blob/master/README.md) in order to grant the snap permission to access external drives.

# If you just installed the snap, and haven't created an admin user yet

1. Decide where you want the new data to live. We'll use `/media/my/new/data`. Make sure `root` has write access, but it's not accessible by others, for example:

        $ sudo chown -R root:root /media/my/new/data
        $ sudo chmod 0770 /media/my/new/data

2. Update the Nextcloud config to use the new data directory by editing `/var/snap/nextcloud/current/nextcloud/config/autoconfig.php` and making sure the `directory` setting is pointing to the right place, e.g.:

        // ...
        'directory' => '/media/my/new/data',
        // ...

3. Now, restart the PHP service:

        $ sudo snap restart nextcloud.php-fpm

   If you visited Nextcloud before now, refresh to re-evaluate the changed config (otherwise the `directory` won't change from the default).

4. Make your admin user as usual and carry on, Nextcloud is using the external data.


# If you have already created an admin user

1. Decide where you want the new data to live. We'll use `/media/my/new/data`. Make sure `root` has write access, but it's not accessible by others, for example:

        $ sudo chown -R root:root /media/my/new/data
        $ sudo chmod 0770 /media/my/new/data

2. Update the Nextcloud config to use the new data directory by editing `/var/snap/nextcloud/current/nextcloud/config/config.php` and making sure the `datadirectory` setting is pointing to the right place, e.g.:

        // ...
        'datadirectory' => '/media/my/new/data',
        // ...

3. Stop the snap from running for a moment:

        $ sudo snap disable nextcloud

4. Move (or copy) the current data directory to the new place:

        $ sudo mv /var/snap/nextcloud/common/nextcloud/data /media/my/new/data

5. Re-enable the snap:

        $ sudo snap enable nextcloud

And you should be up and running using external storage for Nextcloud's data.