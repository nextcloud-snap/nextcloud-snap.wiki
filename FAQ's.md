# FAQ's

## [What to do if an update breaks my Nextcloud](https://github.com/nextcloud-snap/nextcloud-snap/wiki/What-do-I-do-if-an-update-breaks-Nextcloud%3F)

----

## Nextcloud snap security & setup warning

### Imagick PHP module not enabled

This warning is **only** a warning. It appears when the themeing app is activated in Nextcloud-snap. 
It appears as though the themeing app works fine without the Imagik PHP module enabled, but this may differ from system to system.

![grafik](https://user-images.githubusercontent.com/54933878/222382272-e264ee39-f632-464a-a112-1d4d2f816afa.png)

The Nextcloud snap does not ship the Imagick PHP module as imagick is a security concern.

> Imagick is a security concern, and as such isn't enabled on purpose. You see this warning if you enable the theming app, because the theming app uses it to generate favicons. As a result, that particular feature (favicon generation) isn't possible while using the snap.
----

## Cron fails after update

`sudo nextcloud.occ background:cron`

----

## Snap confinement in Nextcloud snap 

[Snap confinement](https://snapcraft.io/docs/snap-confinement) is an **Ubuntu security feature**. This is the reason [Nextcloud-snap is not supported on non-**Ubuntu** distributions](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Why-Ubuntu-is-the-only-supported-distro). So unless you allow the Nextcloud snap to **access** [**removable media**](https://github.com/nextcloud-snap/nextcloud-snap#removable-media) in `/mnt` or `/media` you will not be able to access any other directory outside of the confinement on **Ubuntu**. 

> INFO: 
> 
>This has nothing to do with permissions. It's not a permissions issue, it's a *confinement* issue. The Linux kernel won't allow the snap to touch your home directory or any other directory outside of the confinement
>

----

## Ubuntu Pro

[**Ubuntu Pro**](https://ubuntu.com/pricing/pro) is a great service if you have an [Ubuntu One](https://login.ubuntu.com) account already anyway.

![grafik](https://user-images.githubusercontent.com/54933878/226614459-a7c86f96-56dc-4143-8f53-8da933db4adc.png)


### advantages and opinions:

 * 5 free subscriptions for private use --> (*included in [Ubuntu One](https://login.ubuntu.com)*)
 * 10 years support instead of 5 for 'Universe' and 'Main' --> (*personally I'd upgrade LTS nonetheless*)
 * peace of mind
 * easy to set up and manage
 * "Kernel Livepatch" - not required! --> *(sic. @kyrofa: some knowledgable people don't agree that this is an advantage!)*

> INFO:
>
> Any of: KVM | Qemu | Boch, VMWare ESXi, LXD | LXC, Xen, Hyper-V (WSL, Multipass), VirtualBox, z/VM, Docker. All Nodes in the cluster have to be subscribed to the service in order to benefit from the unlimited VM support

#### Alternative option

[**Unattended upgrades**](https://help.ubuntu.com/community/AutomaticSecurityUpdates)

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
## How can I set default phone region

[Setting default phone region](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php#setting-default_phone_region)

----


