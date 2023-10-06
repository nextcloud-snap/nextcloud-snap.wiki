# FAQ's

## **Q: Nextcloud snap stopped working after an update. What can I do?**

See [What to do if an update breaks my Nextcloud](https://github.com/nextcloud-snap/nextcloud-snap/wiki/What-do-I-do-if-an-update-breaks-Nextcloud%3F)

> First of all, let's get you back up and running. Snaps were designed to have a robust upgrade story. In the case of the Nextcloud snap, every time it refreshes (updates), it takes a snapshot of the database and other version-specific things (not the raw data though, e.g. pictures and documents) and holds them alongside the old revision of the snap.

    sudo snap revert nextcloud

With that command, you should be back up and running right at the moment before the refresh happened.

----

## **Q: Nextcloud snap shows security & setup warnings. What can I do?**

### Imagick PHP module not enabled

This warning is **only** a warning. It appears when the themeing app is activated in Nextcloud snap. 
It appears as though the themeing app works fine without the Imagik PHP module enabled, but this may differ from system to system.

![grafik](https://user-images.githubusercontent.com/54933878/222382272-e264ee39-f632-464a-a112-1d4d2f816afa.png)

The Nextcloud snap does not ship the Imagick PHP module as imagick is a security concern.

> Imagick is a security concern, and as such isn't enabled on purpose. You see this warning if you enable the theming app, because the theming app uses it to generate favicons. As a result, that particular feature (favicon generation) isn't possible while using the snap.

----
## **Q: Nextcloud snap is not working because of **third party app** incompatibility. What can I do?**

> Some **third party apps** are incompatible with Nextcloud snap. We do not maintain these apps and thus we can't fix anything within them to make them work, nor do we have the manpower to do so. If you're having issues with a **third party app**, please log an issue against the app itself.

First check your [logs](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-logs) to discover which **third party app** is causing an issue. Then disable the app in the Nextcloud Apps interface. If your Nextcloud interface is not available or your Nextcloud is in "Maintenance mode", you can disable apps in the [management console](https://github.com/nextcloud-snap/nextcloud-snap/wiki/OCC-management-console) or command line:

  * list apps: 
```
   sudo nextcloud.occ app:list
```
  * disable apps: 
```
   sudo nextcloud.occ app:disable appname
```
  * remove apps:
```   
   sudo nextcloud.occ app:remove appname
```

**Known incompatible third party apps:**

* [Recognize](https://apps.nextcloud.com/apps/recognize)
    `sudo nextcloud.occ app:disable recognize`
   * **INFO**: Recognize app path to `node.js` is reset by the app after an Nextcloud snap update. The admin would need to configure the path to be `/var/snap/nextcloud/current/nextcloud/extra-apps/recognize/bin/node`.
   * **Workaroud**: uninstall Recognize app before an update and reinstall after update -- if the Snap will not start after update, [revert](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-Nextcloud-snap-with-Snap#revert-nextcloud-snap) and remove Recognize, then [update manually](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-Nextcloud-snap-with-Snap#update-nextcloud-snap) and reinstall Recognize

* [Collabora Online - Built-in CODE Server](https://apps.nextcloud.com/apps/richdocumentscode)
   * **INFO**: Ensure you have [all required libraries](https://github.com/CollaboraOnline/richdocumentscode#system-requirements) installed: `sudo apt-get update && sudo apt-get install fontconfig glibc-source -y`
   * If this doesn't work:
      * Remove **richdocumentscode** `sudo nextcloud.occ app:disable richdocumentscode`
      * Remove **richdocumernts** `sudo nextcloud.occ app:disable richdocuments `

* [Preview generator](https://apps.nextcloud.com/apps/previewgenerator)
  * Remove **previewgenerator**  `sudo nextcloud.occ app:disable previewgenerator`

* [Memories](https://apps.nextcloud.com/apps/memories)
  * Remove **memories**  `sudo nextcloud.occ app:disable memories`
----
## **Q: Nextcloud-Office is not working in Nextcloud snap. What can I do?**

**Collabora Online - Built-in CODE Server** is a **third party app** needed for editing **Nextcloud-Office** documents online and are incompatible with Nextcloud snap.

> Some **third party apps** are incompatible with Nextcloud snap. We do not maintain these apps and thus we can't fix anything within them to make them work, nor do we have the manpower to do so. If you're having issues with a **third party app**, please log an issue against the app itself.

First check your [logs](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-logs) to discover references to `richdocumentscode` or `richdocuments` which is causing an issue. Then disable the apps in the Nextcloud Apps interface. If your Nextcloud interface is not available or your Nextcloud is in "Maintenance mode", you can disable apps in the [management console](https://github.com/nextcloud-snap/nextcloud-snap/wiki/OCC-management-console) or command line, see above.

The following lines may appear in the [log](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-logs) referring to an error in `richdocumentscode` and/or `richdocuments` and in some cases Nextcloud snap may stop working all together with an exception:
```
"exception":{"Exception":"GuzzleHttp\\Exception\\ConnectException"
```
To get Nextcloud snap back up and running, remove **Nextcloud office** and **Collabora Online - Built-in CODE Server** apps in the Nextcloud interface or enter the following command in the shell of your instance:

* Remove **richdocumentscode** 
```
 sudo nextcloud.occ app:disable richdocumentscode
```

and

* Remove **richdocumernts** 
```
sudo nextcloud.occ app:disable richdocuments 
```

----
## **Q: Nextcloud snap is in **maintenance mode**. What can I do?**

Disable maintenance mode:

    sudo nextcloud.occ maintenance:mode --off
----
## **Q: Nextcloud snap `cron` fails after update. What can I do?**

See [Managing cron](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-cron)

    sudo nextcloud.occ background:cron

----
## **Q: What permissions should external media have?**

See [Snap confinement](https://snapcraft.io/docs/snap-confinement)

[Removable media](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-Nextcloud-snap#removable-media) **must** be mounted to either `/media` or `/mnt` as **root** with **root** permissions and **connected** to Snap!

The interface providing the ability to access removable media is not automatically connected upon install, so if you'd like to use external storage (or otherwise use a device in /media or /mnt for data), you need to give the snap permission to access removable media by connecting that interface:

    sudo snap connect nextcloud:removable-media

----

## **Q: How can I connect local or external media?**

See [Connect external media](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-Nextcloud-snap#removable-media)

    sudo snap connect nextcloud:removable-media

----

## **Q: How can I connect a USB media device?**

See [Connect to USB device](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-Nextcloud-snap#removable-media)

    sudo snap connect nextcloud:removable-media

----

## **Q: How can I set default phone region in Nextcloud snap?**
### How to set default phone region

See [Setting default phone region](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php#setting-default_phone_region)

----

## **Q: Explain Snap confinement**

[Snap confinement](https://snapcraft.io/docs/snap-confinement) is an **Ubuntu security feature**. This is the reason [Nextcloud snap is not supported on non-**Ubuntu** distributions](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Why-Ubuntu-is-the-only-supported-distro). So unless you allow the Nextcloud snap to access [removable media](https://github.com/nextcloud-snap/nextcloud-snap#removable-media) in `/mnt` or `/media` you will not be able to access any other directory outside of the confinement on Ubuntu.

----

## **Q: How can I connect my home directory in Nextcloud snap?**

In a self-hosted environment on **Ubuntu** where **SSH** is available on the local network, yet blocked externally (firewall/router), you can access any **local non-root** directory, such as your home directory by connecting to local server via SFTP using the [external storage app](https://docs.nextcloud.com/server/25/admin_manual/configuration_files/external_storage_configuration_gui.html#enabling-external-storage-support).

![grafik](https://user-images.githubusercontent.com/54933878/218519969-ff6ae69f-1f29-4f2a-b1c7-a5429cebdac1.png)

----

## **Q: How to install Files HPB (Client Push)?**

You can follow the [official manual install instructions](https://github.com/nextcloud/notify_push#manual-setup) to setup Client Push.

> You need to **open and fordward a new port** (by default 7867). The connection will be only **unencrypted**. \
For Client Push you normally would need to setup a Reverse Proxy. Due technical limitations of the Snap environment it is not possible at the moment. The snap team is behind to find a good solution for including Client Push into the Nextcloud Snap by default without opening a Port + encrypted connection via SSL. See https://github.com/nextcloud-snap/nextcloud-snap/issues/1655

### Installation

To illustrate the installation process, the steps are simplified here:
1.  Use [`systemd`](https://github.com/nextcloud/notify_push#systemd) as installation method. Ensure use the "Snap configuration (click to expand)" method and replace the placeholders as mentioned.
2. [Enable the service](https://github.com/nextcloud/notify_push#starting-the-service)
3. Install the Nextcloud app "Client Push"
4. Via OCC setup Client Push using the following command and issue with Enter: `sudo nextcloud.occ notify_push:setup http://cloud.example.com:7867`

### Error: "XX.YY.ZZ.TT is not a trusted proxy!"

You have two options here:

#### Set local DNS entry via hosts file

*--> recommended for private users and dynamic DNS*

1. Open your hosts file via `sudo nano /etc/hosts`.
2. Follow [this steps](https://github.com/scubamuc/scubamuc.github.io/blob/scubamuc/wiki-md/NEXTCLOUD.snap--set_FQDN.md#set-fqdn-for-nextcloud-snap).

#### Set IP as trusted proxy

*--> recommended if you have a Static IP*

1. Open your config.php file via `sudo nano /var/snap/nextcloud/current/nextcloud/config/config.php`
2. Add a new trusted proxy entry there. See the [official documentation](https://docs.nextcloud.com/server/stable/admin_manual/configuration_server/reverse_proxy_configuration.html#defining-trusted-proxies).