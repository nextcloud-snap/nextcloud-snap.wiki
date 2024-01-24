## FQDN for Nextcloud snap on internet facing instance

Setting FQDN (fully qualified domain name) is **best practice** and is **optional** on self-hosted internet facing Nextcloud snap instance and may improve site response. 

* Discover hostname: 
  - issue command 

``` 
hostnamectl
```
or 
``` 
hostname
``` 

* Set or change hostname: 
  - issue command 
```
 hostnamectl set-hostname NEW-HOSTNAME
```

* Set FQDN on internet facing device: 
  - edit `/etc/hosts` on internet facing host using your favourite editor as root `$ sudo nano /etc/hosts` and add second line replacing `<your.domain.xyz>` and `<hostname>` with your own **domain name** and **hostname**:
```
127.0.0.1       localhost
127.0.1.1       your.domain.xyz hostname

## The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

## FQDN for Nextcloud snap instance on internet facing vm or container

Setting FQDN (fully qualified domain name) is **best practice** and may be required on some hosted vm's or containers, but **optional** on self-hosted vm's or containers running Nextcloud snap instance and may improve site response. 

* Discover hostname: 
  - issue command 
```
 hostnamectl
```
 or 
```
 hostname
```

* Set or change hostname: 
  - issue command 
``` 
hostnamectl set-hostname NEW-HOSTNAME
```

* Set FQDN on internet facing vm or container: 
  - edit `/etc/hosts` in vm or container using your favourite editor as root `$ sudo nano /etc/hosts` and add second line replacing `<your.domain.xyz>` and `<hostname>` with your own **domain name** and **hostname**:
```
127.0.0.1       localhost
127.0.1.1       your.domain.xyz hostname

## The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

## FQDN for Nextcloud snap instance, vm or container behind reverse proxy with termination

Setting FQDN (fully qualified domain name) is **best practice** and is **optional** on self-hosted Nextcloud snap instances running on vm or container behind reverse proxy **with termination** and may improve site response. 

* Discover hostname: 
  - issue command 
```
 hostnamectl
``` 
 or 
```
 hostname
```

* Set or change hostname: 
  - issue command 
``` 
hostnamectl set-hostname NEW-HOSTNAME
```

* Set FQDN on instance behind reverse proxy **with** termination: 
  - edit `/etc/hosts` in vm or container using your favourite editor as root `$ sudo nano /etc/hosts` and add second line
 replacing `<your.reverse.proxy.ip> <your.domain.xyz>` and `<hostname>` with your own **domain name** and **hostname**:

```
127.0.0.1       localhost
your.reverse.proxy.ip       your.domain.xyz hostname

## The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```

## FQDN for Nextcloud snap instance, vm or container behind "pass through" reverse proxy without termination 

Setting FQDN (fully qualified domain name) is **best practice** and is **optional** on self-hosted Nextcloud snap instances running on vm or container behind **pass through** reverse proxy **without** termination and may improve site response.  

* Discover hostname: 
  - issue command 
```
 hostnamectl
``` 
 or 
```
 hostname
```

* Set or change hostname: 
  - issue command 
```
 hostnamectl set-hostname NEW-HOSTNAME
```

* Set FQDN on instance behind **pass through** reverse proxy **without** termination: 
  - edit `/etc/hosts` in vm or container using your favourite editor as root `$ sudo nano /etc/hosts` and add second line replacing `<your.domain.xyz>` and `<hostname>` with your own **domain name** and **hostname**:
```
127.0.0.1       localhost
127.0.1.1       your.domain.xyz hostname

## The following lines are desirable for IPv6 capable hosts
::1     ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
## Trusted proxies in Nextcloud snap
 * Set [**trusted proxies**](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php#setting-trusted-proxies) in [config-php](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php) if your Nextcloud snap instance is behind a [reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy#nginx-optional-custom-path-location-for-reverse-proxy). 
```
  'trusted_proxies' => 
  array (
    0 => 'your.reverse.proxy.ip',
    1 => 'your.other.proxy.ip',
   ),
```
or issue command on host (iterating values 0, 1, 2...):

    sudo nextcloud.occ config:system:set trusted_proxies 0 --value="your.reverse.proxy.ip"

## Setting overwrite parameters

[Nextcloud overwrite parameters](https://docs.nextcloud.com/server/27/admin_manual/configuration_server/reverse_proxy_configuration.html#overwrite-parameters) such as `overwriteprotocol` and `overwritehost` are two configs that absolutely depend on your reverse proxy setup.
 
Be aware that some devices require an additional setting in `config.php` if your Nextcloud snap instance is behind a [reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy#nginx-optional-custom-path-location-for-reverse-proxy).

For internet facing Nextcloud snap that handles encryption itself or a pass-through reverse proxy is present it shouldn't be necessary to set `overwriteprotocol` and `overwritehost`. 

edit `config.php` and add skeleton directory path
```
    'overwriteprotocol' => 'https',
```
```
    'overwritehost' => 'mydomain.com',
```

or issue command:

```
sudo nextcloud.occ config:system:set overwriteprotocol --value="https"

```

```
sudo nextcloud.occ config:system:set overwritehost --value="my.domain.com"

```

## Local DNS

Make your Nextcloud snap instance known to your local DNS or Pihole by adding the instance IP and hostname to `/etc/hosts` on local DNS. This may improve site response as well as local up/download in your local network.

----
**Tipp**
> Be aware of differences between reverse proxy configurations where;
* the reverse proxy **manages** encryption and **handles termination** (see [instance behind reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Hosts-and-FQDN-for-Nextcloud-snap#fqdn-for-nextcloud-snap-instance-behind-reverse-proxy)) and ([letting reverse proxy handle encryption](https://github.com/nextcloud-snap/nextcloud-snap/wiki/NGINX-proxy-manager))
* the reverse proxy **passes through** encryption **without termination** (see [internet facing vm or container](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Hosts-and-FQDN-for-Nextcloud-snap#fqdn-for-nextcloud-snap-instance-on-internet-facing-vm-or-container)) and ([putting Nextcloud snap behind a reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy))
> Be aware of port configuration:
* See [HTTP and HTTPS port configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Port-configuration#http-and-https-port-configuration)

