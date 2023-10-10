# NGINX Proxy Manager 

Let NGINX proxy manager handĺe encryption and certificate management for Nextcloud snap.
This setup will assume that SSL termination and certificate management is handled by NGINX proxy manager.

The Nextcloud snap encryption and certificate renewal services may be [disabled](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-services#disable-nextcloud-snap-service). 

* Stop and disable encryption:

`sudo nextcloud.disable-https lets-encrypt`

* Stop and disable certificate renewal service:

`sudo snap stop --disable nextcloud.renew-certs`

----
## Proxy options

* [Putting Nextcloud snap behind a reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy)
* [Hosts and FQDN](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Hosts-and-FQDN-for-Nextcloud-snap)

### NGINX proxy manager settings

#### Add a new *Proxy Host* 

![grafik](https://user-images.githubusercontent.com/54933878/219947858-9756dc45-1c29-4145-b8c4-cc080b4147d1.png)

**Cache Assets** (optional)

----
#### Get *SSL Certificate* for domain/subdomain

![grafik](https://user-images.githubusercontent.com/54933878/219947921-f4373ba0-3e3b-4f35-92e5-d894da396a1e.png)

----
#### *Advanced* settings for Nextcloud snap

![grafik](https://user-images.githubusercontent.com/54933878/219947752-5886d1a8-c7e0-4a82-9e31-7b72ba865b3f.png)

**Setting required!!**

copy & paste in advanced settings
```
location = /.well-known/carddav {return 301 $scheme://$host:$server_port/remote.php/dav;}
location = /.well-known/caldav {return 301 $scheme://$host:$server_port/remote.php/dav;}
```
### Configure Nextcloud-snap for reverse proxy

edit the config.php by hand:

```
sudo nano /var/snap/nextcloud/current/nextcloud/config/config.php. 
```
add the following lines:

```
  'trusted_proxies' => 
  array (
    0 => 'your.nginx.proxy.ip',
   ),
  
```
----
## Proxy options

* [Putting Nextcloud snap behind a reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy)
* [Hosts and FQDN](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Hosts-and-FQDN-for-Nextcloud-snap)