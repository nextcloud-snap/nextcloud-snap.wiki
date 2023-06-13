# Configure Nextcloud-snap

After install, assuming you and the device on which it was installed are on the same network, you should be able to reach the Nextcloud installation by visiting `<hostname>.local` in your browser. If your hostname is `localhost`  or `localhost.localdomain`, like on an Ubuntu Core device, `nextcloud.local` will be used instead.

Upon visiting the Nextcloud installation for the first time, you'll be prompted for an admin _username_ and _password_. After you provide that information you'll be logged in and able to create users, install apps, and upload files.

The official Nextcloud-snap is designed to offer a fully production-ready instance of Nextcloud with minimal setup and maintenance (it updates automatically). If you aren't a web developer and don't need to tweak Nextcloud like one, the snap will probably work perfectly for you. The only thing we recommend you do up front is [enable HTTPS](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-Lets-Encrypt#enable-lets-encrypt-in-nextcloud-snap). Run `nextcloud.enable-https -h` for more information.

Note that this snap includes a service that runs cron.php every 15 minutes, which will automatically change the cron admin setting to Cron for you.

## Removable media

Also note that the interface providing the ability to access removable media is not automatically connected upon install, so if you'd like to use external storage (or otherwise use a device in `/media` or `/mnt` for data), you need to give the snap permission to access removable media by connecting that interface:

`$ sudo snap connect nextcloud:removable-media`

## System monitoring

The System application requires a bit more access to the system than the snap uses by default (e.g. the ability to monitor network hardware, etc.). If you'd like to utilize those features, you'll need to connect the interface that allows that kind of access:

`$ sudo snap connect nextcloud:network-observe`

## Lets Encrypt 

Enable LetsEncrypt for Nextcloud-snap:

`$ sudo nextcloud.enable-https lets-encrypt`

Enter email address and domain/subdomain to get your SSL certificate

[Port configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Port-configuration)

[Managing Lets Encrypt](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-Lets-Encrypt)
