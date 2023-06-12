# FAQ's

## Nextcloud-snap security & setup warning

### Imagick PHP module not enabled

This warning is **only** a warning. It appears when the themeing app is activated in Nextcloud-snap. 
It appears as though the themeing app works fine without the Imagik PHP module enabled, but this may differ from system to system.

![grafik](https://user-images.githubusercontent.com/54933878/222382272-e264ee39-f632-464a-a112-1d4d2f816afa.png)

The Nextcloud-snap does not ship the Imagick PHP module as imagick is a security concern.

> I'm afraid imagick is a security concern, and as such isn't enabled on purpose. You see this warning if you enable the theming app, because the theming app uses it to generate favicons. As a result, that particular feature (favicon generation) isn't possible while using the snap.
----

## Snap confinement in Nextcloud-snap 

[Snap confinement](https://snapcraft.io/docs/snap-confinement) is an **Ubuntu security feature**. This is the reason [Nextcloud-snap is not supported on non-**Ubuntu** distributions](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Why-Ubuntu-is-the-only-supported-distro). So unless you allow the Nextcloud snap to **access** [**removable media**](https://github.com/nextcloud-snap/nextcloud-snap#removable-media) in `/mnt` or `/media` you will not be able to access any other directory outside of the confinement on **Ubuntu**. 

> @kyrofa
> INFO: 
> 
>This has nothing to do with permissions. It's not a permissions issue, it's a *confinement* issue. The Linux kernel won't allow the snap to touch your home directory or any other directory outside of the confinement
>
Snap confinement is a great security feature on **Ubuntu**, but what can you do to access your home directory from within your self-hosted [Nextcloud-snap](https://github.com/nextcloud-snap/nextcloud-snap) instance?

### Bypass Snap confinement with SSH

#### SFTP to the rescue

In a self-hosted environment on **Ubuntu** where SSH is available on the local network, yet blocked externally (firewall/router), you can bypass Snap confinement in [Nextcloud-snap](https://github.com/nextcloud-snap/nextcloud-snap) by connecting to local servers via SFTP using [external storage app](https://docs.nextcloud.com/server/25/admin_manual/configuration_files/external_storage_configuration_gui.html#enabling-external-storage-support) to access any **local non-root** directory, such as your home directory.

![grafik](https://user-images.githubusercontent.com/54933878/218519969-ff6ae69f-1f29-4f2a-b1c7-a5429cebdac1.png)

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

**NB.**
> Any of: KVM | Qemu | Boch, VMWare ESXi, LXD | LXC, Xen, Hyper-V (WSL, Multipass), VirtualBox, z/VM, Docker. All Nodes in the cluster have to be subscribed to the service in order to benefit from the unlimited VM support

## Alternative

**Unattended upgrades**

----
