## Current

### VPN/Proxy blocks updating
Snaps can't be updated sometimes when the Box is behind a VPN/proxy. It's mostly due to the fact that resuming (206) is not supported in snapd.

### Trusted Domain issues
If you get errors that nextcloud.local or the IP you try to reach Nextcloud on is not part of trusted domain (requests to Add "192.168.1.XXX" as trusted domain), you might be bumping in a security protection. It is possible your router assigned a new IP address to Nextcloud and if you did access it at setup directly to its IP instead of to nextcloud.local, the IP address is added to the trusted list, not nextcloud.local. You have to SSH into the box and add other trusted addresses and domains manually to the config file. Find out how to [connect to the box on this page](How-to-connect-to-the-Nextcloud-Box-with-SSH) and see the [Nextcloud documentation on the config.php file](https://docs.nextcloud.com/server/11/admin_manual/configuration_server/config_sample_php_parameters.html) for how to add more trusted domains.