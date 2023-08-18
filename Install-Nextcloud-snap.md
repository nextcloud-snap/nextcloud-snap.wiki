# Install Nextcloud snap

[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-white.svg)](https://snapcraft.io/nextcloud)

Type the following in your terminal:
```
sudo snap install nextcloud
```
By default the latest stable Nextcloud snap release will be installed and it will automatically update to subsequent stable releases, but there are [other releases available as well](https://github.com/nextcloud/nextcloud-snap/wiki/Release-strategy).

After installation, Nextcloud will start automatically.  Assuming you and the device on which it was installed are on the same network, you should be able to reach the Nextcloud installation by visiting `<hostname>.local` or the IP address of the instance in your browser. If your hostname is `localhost`  or `localhost.localdomain`, like on an Ubuntu Core device, `nextcloud.local` will be used instead. 

## First start

Upon visiting the Nextcloud installation for the first time, you will be prompted to enter an admin _username_ and _password_ before Nextcloud is initialised. This may take a while depending on the device.

<p align="center" width="100%">
    <img width="50%" src="https://github.com/nextcloud-snap/nextcloud-snap/assets/54933878/16d5586e-8ddc-4201-ad30-fd09d7bba3d5" alt="first start">
</p>

After you provide that information you will be logged in and able to install apps, create users, and upload files.

## Recommended apps

During the initialisation procedure you will be prompted to install **recommended apps**. As some recommended third party apps, such as **Collabora Online - Built-in CODE Server** are not [compatible with Nextcloud snap](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's#q-nextcloud-office-is-not-working-in-nextcloud-snap-what-can-i-do), we recommend skipping this step and installing your favourite apps later.

<p align="center" width="100%">
    <img width="50%" src="https://github.com/nextcloud-snap/nextcloud-snap/assets/54933878/16c78b43-23c0-4ca9-990d-133fd7a5ad60" alt="skip apps">
</p>

Skipping **recommended apps** will display the following message which can safely be ignored to return to Nextcloud.

<p align="center" width="100%">
    <img width="50%" src="https://github.com/nextcloud-snap/nextcloud-snap/assets/54933878/86b54a2e-80bc-4ad0-ab3d-70e53ab6b70a" alt="skip apps">
</p>

See [Configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-Nextcloud-snap) and regain control over your data.
