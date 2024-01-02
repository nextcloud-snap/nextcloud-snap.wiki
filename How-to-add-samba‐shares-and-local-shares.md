## Add samba-shares and local shares to Nextcloud snap as external-storage

----

Due to [Snap confinement](https://snapcraft.io/docs/snap-confinement), adding samba-shares, network-shares and local-shares such as network storage, USB devices and other external storage requires careful configuration.

### Removable media

Removable media can be any device (e.g. external-disk-partition, NFS-network mount, SSHFS-network mount etc.). The device should be available at system boot and mounted in `/etc/fstab` on host.

Also note that the interface providing the ability to access removable media is not automatically connected upon Nextcloud snap installation, so if you'd like to use external storage (or otherwise use a device in `/media` for data), you need to give Nextcloud snap permission to access removable media by connecting that interface:

```
sudo snap connect nextcloud:removable-media
```
### External-storage app

Ensure that the external-storage app is installed in your Nextcloud instance. Refer to your Nextcloud manual for installing apps in your Nextcloud instance.

### Configure samba on host

Samba should be correctly installed and configured on the host running Nextcloud snap. Both SMB and CIFS file sharing protocol should be installed on the host. Refer to your distribution documentation for information. Similarly sharing protocols such as sshfs, davfs etc. may be required.

----

### Mount-directory

Removable media **must** be mounted to either `/media` or `/mnt` as **root** with **root** permissions and **connected** to Snap! 

>**Tipp**: Ensure USB-boot is disabled in BIOS or use the `--nofail` option in `/etc/fstab` for headless boot, especially when connecting an external USB-device.
>
>**Tipp**: Its **not** recommended to use the "automount" directory `/media/$USER/`. Prefer creating a dedicated directory `/media/nextcloud/` or `/mnt/nextcloud/` and mounting the dedicated directory in `/etc/fstab`.

Mount device or share in `/etc/fstab`

The mount point should be in **/media/** or **/mnt/** in order to be available for nextcloud-snap. Refer to your distribution documentation for editing important files with root privileges.

**Other shares:**

**sshfs** -- please ensure that **sshfs** FUSE-Module is correctly installed on the host and refer to the distribution documentation for mounting in `/etc/fstab`.  
**davfs** -- please ensure that **davfs** and/or davfs2 is correctly installed on the host and refer to the distribution documentation for mounting in `/etc/fstab`.  
**sftp/ftps** -- please ensure that **FTP**/s and/or **SSH** is correctly installed on the host and refer to the distribution documentation for mounting in `/etc/fstab`.

### Configure nextcloud external-storage-app

In order to make the above devices or shares available for Nextcloud users or groups the external-device or network-share must be added in **Settings --> External Storage**. Please also refer to your nextcloud manual.

1. Enter a name in the field **Folder-name** or path to folder in nextcloud e.g. */Documents/Foldername*.
2. For storage type select **Local**.
3. For authentication select **none** or enter user or network authentication. Note: authentication is not necessary for **fstab** mounts as root (please refer to **fstab** documentation)
4. For configuration enter the path to mount point e.g. **/media/DEVICENAME** or **/media/LINKNAME** etc. Please see above.
5. User and group permissions as well as read/write permissions may be configured in the options menu in external-storage app.
6. Mount options may be configured in the options menu in external-storage app.

----

## Connect home directory in Nextcloud snap

In a self-hosted environment on **Ubuntu** where **SSH** is available on the local network, yet blocked externally (firewall/router), you can access any **local non-root** directory, such as your home directory by connecting to local server via SFTP using the [external storage app](https://docs.nextcloud.com/server/25/admin_manual/configuration_files/external_storage_configuration_gui.html#enabling-external-storage-support).

<img src="https://user-images.githubusercontent.com/54933878/218519969-ff6ae69f-1f29-4f2a-b1c7-a5429cebdac1.png" width=50% height=50%>

----
