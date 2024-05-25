# Installation requirements

You have decided to set up your own Nextcloud snap as a safe and secure home for your data, **that's great!**

Before getting started be aware of what you expect from your Nextcloud instance and what system requirements have to be met to fulfil your needs. There are various aspects you might consider;
+ number of users
+ storage & space requirements
+ power consuption & efficiency
+ network & connectivity
+ backup & redundancy
+ etc. ...

Plan your setup. Do some research, read the [docs](https://github.com/nextcloud-snap/nextcloud-snap) and the [Wiki](https://github.com/nextcloud-snap/nextcloud-snap/wiki).

## Hardware

Whether you're planning to run your Nextcloud snap on a bare metal server, a virtual server, a virtual machine, in a container or on a desktop PC, a notebook PC, a mini PC or on a single board computer like Raspberry Pi, you'll be up and running in no time.

The folks at Ubuntu have made it really easy to [install Ubuntu](https://ubuntu.com/download/server) on almost any hardware out there.

## Operating system

Since [snaps](https://ubuntu.com/core/services/guide/snaps-intro) are Ubuntu-centric, its no surprise that Nextcloud snap was designed to run on Ubuntu and the reason why [Ubuntu is the only supported distribution](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Why-Ubuntu-is-the-only-supported-distro) for Nextcloud snap.

The Nextcloud snap is designed to offer a fully production-ready instance of Nextcloud with minimal setup and maintenance (it updates automatically). If you aren't a web developer and don't need to tweak Nextcloud like one, Nextcloud snap will probably work perfectly for you.

* [Ubuntu Server](https://ubuntu.com/download/server) for most hardware
* [Ubuntu IoT](https://ubuntu.com/download/iot) for Raspberry Pi

## Network
Assuming a home network where the host running Nextcloud snap acquires a static **IPv4** address from DHCP/router and the required ports **80** and **443** are enabled and internet facing, 
the routers public **IPv4** address must be available via DNS (**D**omain **N**ame **S**ystem) request. 

+ static host **IPv4** from DHCP/router
+ enabled Ports **80** and **443** for **IPv4** address
+ DNS entry pointing to public **IPv4** address

## Domain name and DNS
While some folks own a TLD (**T**op **L**evel **D**omain) and will create a subdomain pointing to the host, like `cloud.mydomain.com`, other folks may need a [DDNS provider](https://en.wikipedia.org/wiki/Dynamic_DNS) or [DNS provider](https://en.wikipedia.org/wiki/Domain_Name_System) to acquire a *domain name* pointing to the routers public **IPv4** address like `cloud.mydomain.mydnsprovider.xyz`. That will be the address you enter into the browser to reach your Nextcloud instance.

There are plenty [DNS providers](https://en.wikipedia.org/wiki/List_of_managed_DNS_providers) out there to choose from. Some come at a price, some are free. Often you will have a choice of domain names, sometimes you have to take what is available. Do some research and make the right choice for you.

A DNS entry pointing to your public **IPv4** address is a requirement for an SSL Certificate for HTTPS encryption. 

Continue with [**installation**](https://github.com/nextcloud-snap/nextcloud-snap/wiki/install-Nextcloud-snap)

