# Configure Nextcloud snap

After install, assuming you and the device on which it was installed are on the same network, you should be able to reach the Nextcloud installation by visiting `<hostname>.local` in your browser. If your hostname is `localhost`  or `localhost.localdomain`, like on an Ubuntu Core device, `nextcloud.local` will be used instead.

Upon visiting the Nextcloud installation for the first time, you'll be prompted for an admin _username_ and _password_. After you provide that information you'll be logged in and able to create users, install apps, and upload files.

Note that this snap includes a service that runs cron.php every 15 minutes, which will automatically change the cron admin setting to Cron for you.

The only thing we recommend you do up front is [enable HTTPS](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-Lets-Encrypt#enable-lets-encrypt-in-nextcloud-snap). Nextcloud snap includes a service for automated HTTPS encryption using Lets Encrypt, or self-signed certificates. Run `nextcloud.enable-https -h` for more information.

[Port configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Port-configuration)

[Putting Nextcloud snap behind a reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy)

[Let NGINX proxy manager handle encryption](https://github.com/nextcloud-snap/nextcloud-snap/wiki/NGINX-proxy-manager)

## Lets Encrypt 

Enable LetsEncrypt in Nextcloud-snap:

`$ sudo nextcloud.enable-https lets-encrypt`

Enter email address and domain/subdomain to get your SSL certificate

[Managing encryption](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-encryption)

## Removable media

Also note that the interface providing the ability to access removable media is not automatically connected upon install, so if you'd like to use external storage (or otherwise use a device in `/media` or `/mnt` for data), you need to give the snap permission to access removable media by connecting that interface:

`$ sudo snap connect nextcloud:removable-media`

## System monitoring

The System application requires a bit more access to the system than the snap uses by default (e.g. the ability to monitor network hardware, etc.). If you'd like to utilize those features, you'll need to connect the interface that allows that kind of access:

`$ sudo snap connect nextcloud:network-observe`

## PHP Memory limit configuration

By default, PHP will use 128M as the memory limit. If you notice images not
getting previews generated, or errors about memory exhaustion in your Nextcloud
log, you may need to set this to a higher value.

If you'd like to set the memory limit to a higher value (say, 512M), run:

    $ sudo snap set nextcloud php.memory-limit=512M

To set it to be unlimited (not recommended), use -1:

    $ sudo snap set nextcloud php.memory-limit=-1

## Cronjob interval configuration

By default the cronjob interval is 15 minutes.

To adjust it (say, 10 minutes) simply run:

    $ sudo snap set nextcloud nextcloud.cron-interval=10m

If you want to disable the cronjob completely, run:

    $ sudo snap set nextcloud nextcloud.cron-interval=-1

To reenable it again simply set the `nextcloud.cron-interval` snap variable to a value that isn't `-1`

[Managing cron](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-cron)

## HTTP compression configuration

By default, the snap does not enable HTTP compression. To enable it, run:

    $ sudo snap set nextcloud http.compression=true

To disable it, run:

    $ sudo snap set nextcloud http.compression=false


## Adding trusted domains

View trusted domains:

    $ sudo snap run nextcloud.occ config:system:get trusted_domains 0

Set trusted domains:

    $ sudo snap run nextcloud.occ config:system:set trusted_domains 0 --value=cloud.sexy.domain

See [multiple trusted domains](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php#setting-trusted-domains) for configuration options

----

### [Nextcloud snap `config.php` configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php) 
