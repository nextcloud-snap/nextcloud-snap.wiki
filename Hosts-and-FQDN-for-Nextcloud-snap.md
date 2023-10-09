## FQDN for Nextcloud snap on internet facing device

Setting FQDN (fully qualified domain name) is **best practice** and is **optional** on self-hosted internet facing Nextcloud snap instance and may improve site response. 

* Discover hostname: 
  - issue command `$ hostnamectl` or `$ hostname`

* Set or change hostname: 
  - issue command `$ hostnamectl set-hostname NEW-HOSTNAME`

* Set FQDN: 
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

## FQDN for Nextcloud snap on internet facing VM or container

Setting FQDN (fully qualified domain name) is **best practice** and may be required on some hosted VM's or containers, but **optional** on self-hosted VM's or containers running Nextcloud snap instance and may improve site response. 

* Set FQDN: 
  - edit `/etc/hosts` in VM or container using your favourite editor as root `$ sudo nano /etc/hosts` and add second line replacing `<your.domain.xyz>` and `<hostname>` with your own **domain name** and **hostname**:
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

## FQDN for Nextcloud snap behind reverse proxy

Setting FQDN (fully qualified domain name) is **best practice** and is **optional** on self-hosted Nextcloud snap instances running on VM or container behind reverse proxy and may improve site response. 

* Set FQDN with proxy: 
  - edit `/etc/hosts` in VM or container using your favourite editor as root `$ sudo nano /etc/hosts` and add second line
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
----
#### Optional settings

> **Local DNS or Pihole** \
> Add your Nextcloud snap server IP and hostname to `/etc/hosts` on **DNS** or **Pihole** to improve local site responce. 


