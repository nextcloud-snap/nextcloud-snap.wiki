# FAQ's

## **Q: My Nextcloud snap stopped working after an update. What can I do?**

[What to do if an update breaks my Nextcloud](https://github.com/nextcloud-snap/nextcloud-snap/wiki/What-do-I-do-if-an-update-breaks-Nextcloud%3F)

----

## **Q: My Nextcloud snap shows security & setup warnings. What can I do?**

### Imagick PHP module not enabled

This warning is **only** a warning. It appears when the themeing app is activated in Nextcloud-snap. 
It appears as though the themeing app works fine without the Imagik PHP module enabled, but this may differ from system to system.

![grafik](https://user-images.githubusercontent.com/54933878/222382272-e264ee39-f632-464a-a112-1d4d2f816afa.png)

The Nextcloud snap does not ship the Imagick PHP module as imagick is a security concern.

> Imagick is a security concern, and as such isn't enabled on purpose. You see this warning if you enable the theming app, because the theming app uses it to generate favicons. As a result, that particular feature (favicon generation) isn't possible while using the snap.
----

## **Q: My Nextcloud snap `cron` fails after update. What can I do?**

`sudo nextcloud.occ background:cron`

----

## **Q: How to connect to local or external media?**
## **Q: How to connect to USB media device?**
## **Q: What permissions should external media have?**

### Snap confinement in Nextcloud snap 

[Snap confinement](https://snapcraft.io/docs/snap-confinement) is an **Ubuntu security feature**. This is the reason [Nextcloud-snap is not supported on non-**Ubuntu** distributions](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Why-Ubuntu-is-the-only-supported-distro). So unless you allow the Nextcloud snap to **access** [**removable media**](https://github.com/nextcloud-snap/nextcloud-snap#removable-media) in `/mnt` or `/media` you will not be able to access any other directory outside of the confinement on **Ubuntu**, regardless of permissions. 

> INFO: 
> 
>This has nothing to do with permissions. It's not a permissions issue, it's a *confinement* issue. The Linux kernel won't allow the snap to touch your home directory or any other directory outside of the confinement
>

----

## Connect removable media

The interface providing the ability to access removable media is not automatically connected upon install, so if you'd like to use external storage (or otherwise use a device in /media or /mnt for data), you need to give the snap permission to access removable media by connecting that interface:

```
$ sudo snap connect nextcloud:removable-media

```
Removable media **must** be mounted to either `/media` or `/mnt` as **root** with **root** permissions and **connected** to Snap!

**Common error message** when media is not connected to Snap
```
Internal Server Error

The server encountered an internal error and was unable to complete your request.
Please contact the server administrator if this error reappears multiple times, please include the technical details below in your report.
More details can be found in the server log.
```
----

## **Q: How can I set default phone region in Nextcloud snap?**
### How to set default phone region

[Setting default phone region](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php#setting-default_phone_region)

----
## **Q: How can I connect my home directory in Nextcloud snap?**

In a self-hosted environment on **Ubuntu** where **SSH** is available on the local network, yet blocked externally (firewall/router), you can access any **local non-root** directory, such as your home directory by connecting to local server via SFTP using the [external storage app](https://docs.nextcloud.com/server/25/admin_manual/configuration_files/external_storage_configuration_gui.html#enabling-external-storage-support).

![grafik](https://user-images.githubusercontent.com/54933878/218519969-ff6ae69f-1f29-4f2a-b1c7-a5429cebdac1.png)
----

