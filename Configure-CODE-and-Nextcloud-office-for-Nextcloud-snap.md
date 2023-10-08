# Configure Collabora Online - Built-in CODE Server and Nextcloud office on Nextcloud snap

> This shows a configuration tested on a fresh Ubuntu Server 22.04 LTS in two scenarios:
> - The Nextcloud Server handles SSL itself can be access directly via https and port forwarding. No proxy server is in-between.
> - Between Nextcloud Server and Internet is a Proxy Server that handles SSL and redirects only http to the Nextcloud Sever.

> Step 1 to 3 are best practice for each Nextcloud Server matching the scenarios above and will help improving performance for Next loud itself and Nextcloud Apps, while Nextckoud Office is just an example.

 1. **Install missing packages on Host**:   
```
sudo apt install fontconfig glibc-source

```
 2. **Set Hosts**: `/etc/hosts = localhost`. It may be necessary to **disable** [FQDN](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Hosts-and-FQDN-for-Nextcloud-snap) if enabled.

```
127.0.0.1       localhost

## The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
 3. **Set [config-php](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php)** adding the following line to your configuration: 
```
'overwrite.cli.url' => 'https://your.sexy.domain.com',
```

 4. **Configure CODE & Office**: \
These steps (in below sequence) are required to reset a previous Nextcloud Office setup and ensures a fresh/new Nextcloud Office configuration.

  * 4.1 **disable CODE**: `sudo nextcloud.occ app:disable richdocumentscode`
  * 4.2 **disable Office**: `sudo nextcloud.occ app:disable richdocuments`
  * 4.3 **delete old configs**: `sudo nextcloud.occ config:app:delete richdocuments public_wopi_url`
  * 4.4 **delete old configs**: `sudo nextcloud.occ config:app:delete richdocuments wopi_url`
  * 4.5 **enable Office**: `sudo nextcloud.occ app:enable richdocuments`
  * 4.6 **enable CODE**: `sudo nextcloud.occ app:enable richdocumentscode`

You should get a green check if you've followed the above sequence. 

![grafik](https://github.com/nextcloud-snap/nextcloud-snap/assets/54933878/c89e641d-ec54-4081-8e2d-7841b3b86072)
