# Configure Nextcloud snap

After install, assuming you and the device on which it was installed are on the same network, you should be able to reach the Nextcloud installation by visiting `<hostname>.local` in your browser. If your hostname is `localhost`  or `localhost.localdomain`, like on an Ubuntu Core device, `nextcloud.local` will be used instead.

Upon visiting the Nextcloud installation for the first time, you'll be prompted for an admin _username_ and _password_. After you provide that information you'll be logged in and able to create users, install apps, and upload files.

Note that Nextcloud snap includes a service that runs cron.php every 15 minutes, which will automatically change the cron admin setting to Cron for you.

The only thing we recommend you do up front is enable HTTPS. Nextcloud snap **includes** a **service** for **automated HTTPS encryption** using Lets Encrypt, or self-signed certificates. Run `nextcloud.enable-https -h` for more information.

* [Managing encryption](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-encryption) 

* [Port configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Port-configuration)

* [Putting Nextcloud snap behind a reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy)

* [Let NGINX proxy manager handle encryption](https://github.com/nextcloud-snap/nextcloud-snap/wiki/NGINX-proxy-manager)
----

## Enable HTTPS with Lets Encrypt 

Enable Lets Encrypt in Nextcloud snap:

`$ sudo nextcloud.enable-https lets-encrypt`

Enter email address and domain/subdomain to get your SSL certificate

## Removable media

Also note that the interface providing the ability to access removable media is not automatically connected upon install, so if you'd like to use external storage (or otherwise use a device in `/media` or `/mnt` for data), you need to give the snap permission to access removable media by connecting that interface:

`$ sudo snap connect nextcloud:removable-media`

Removable media can be any device (e.g. external-disk-partition, NFS-network mount, SSHFS-network mount etc.). 
The device should be available at system boot and mounted by `/etc/fstab`.

>**Tipp**: Ensure USB-boot is disabled in BIOS or use the `--nofail` option in `/etc/fstab` for headless boot, especially when connecting an external USB-device.
>
>**Tipp**: Its **not** recommended to use the "automount" directory `/media/$USER/`. Prefer creating a dedicated directory `/media/nextcloud/`

Removable media **must** be mounted to either `/media` or `/mnt` as **root** with **root** permissions and **connected** to Snap! 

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

## Cron interval configuration

By default the cron interval is 15 minutes.

To adjust it (say, 10 minutes) simply run:

    $ sudo snap set nextcloud nextcloud.cron-interval=10m

If you want to disable the cron completely, run:

    $ sudo snap set nextcloud nextcloud.cron-interval=-1

To reenable it again simply set the `nextcloud.cron-interval` snap variable to a value that isn't `-1`

See [Managing cron](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-cron) for more information.

## HTTP compression configuration

By default, the snap does not enable HTTP compression. To enable it, run:

    $ sudo snap set nextcloud http.compression=true

To disable it, run:

    $ sudo snap set nextcloud http.compression=false

## Adding trusted domains

By default, Nextcloud snap will accept HTTP requests addressed to localhost from the server itself. But when you're setting things up on a remote or virtual server (like an AWS EC2 instance). So you’ll need to tell Nextcloud to expect remote browser requests made to your IP address or domain name. Note how you assign a separate ID number (iterating values 0, 1, 2...) for each domain. See [multiple trusted domains](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php#setting-trusted-domains) for `config.php` configuration options

    $ nextcloud.occ config:system:set trusted_domains 0 --value=ipx.xxx.xxx.xxx
    $ nextcloud.occ config:system:set trusted_domains 1 --value=cloud.mydomain.com
    $ nextcloud.occ config:system:set trusted_domains 2 --value=cloud.myotherdomain.de

View trusted domains (iterating values 0, 1, 2...):

    $ sudo snap run nextcloud.occ config:system:get trusted_domains 0

Set trusted domains (iterating values 0, 1, 2...):

    $ sudo snap run nextcloud.occ config:system:set trusted_domains 0 --value=cloud.mydomain.com

See [Nextcloud snap `config.php` configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php) for more information.

## FQDN for Nextcloud snap VM or container

when running Nextcloud snap in a VM or container it is advisable to define FQDN for the VM or container.

* set FQDN in `/etc/hosts` in Nextcloud snap VM or container

edit `/etc/hosts` with your favorite editor as root `$ sudo nano /etc/hosts` and add second line:
```
127.0.0.1       localhost
127.0.1.1       your.domain.xyz SERVERNAME

## The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
or per command:
```
$ sudo sed -i '2i\127.0.1.1 your.domain.xyz SERVERNAME\' /etc/hosts
```

