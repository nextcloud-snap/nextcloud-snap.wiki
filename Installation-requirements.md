You have decided to set up Nextcloud snap as a safe home for your data, **that's great!**

Nextcloud snap is designed to be easy to install and simple to maintain. The ideal Nextcloud snap is an "install and forget" Nextcloud instance that works on most architectures and updates itself without needing administrative skills. Combining Nextcloud with snapd makes it a perfect fit for IoT or scalable environments. Snapd is a secure and robust technology which the Nextcloud snap team has embraced.  

> [!NOTE]
> The snap is nice for getting up and running quickly with minimal space, and will work great if you're happy not messing with it. It's a quality, optimized LAMP stack that will scale just as well as a "normal" Nextcloud installation; it's made for production. Since it's a snap you also get the benefit of automatic updates and the ability to rollback without worrying about needing to take a snapshot, etc.
>
> However, the snap is very opinionated. Don't want to use Apache? Sorry, the snap uses it. Don't want to use MySQL? Sorry, that's what the snap uses. Something other than PHP whatever-we're-using? We picked the version we feel gives the best results. In other words, it's not very tinker-friendly. We don't do this to be mean, we do this so that we can reliably update it without your needing to worry about it.

Before getting started be aware of what you expect from your Nextcloud instance and what system requirements have to be met to fulfil your needs. There are various aspects you might consider;
+ number of users
+ storage & space requirements
+ power consuption & efficiency
+ network & connectivity
+ backup & redundancy
+ etc. ...

Plan your setup. Do some research, read the [docs](https://github.com/nextcloud-snap/nextcloud-snap) and the [Wiki](https://github.com/nextcloud-snap/nextcloud-snap/wiki).

## Hardware
Whether you plan to run Nextcloud snap on a bare-metal server, a virtual server, a virtual machine, in a container or on a desktop PC, a notebook PC, a mini PC or on a single board computer like Raspberry Pi, you'll be up and running in no time.

The folks at Ubuntu have made it really easy to [install Ubuntu](https://ubuntu.com/download/server) on almost any hardware out there.

## Operating system
Since [snaps](https://ubuntu.com/core/services/guide/snaps-intro) are Ubuntu-centric, its no surprise that Nextcloud snap was designed to run on Ubuntu and the reason why [Ubuntu is the only supported distribution](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Why-Ubuntu-is-the-only-supported-distro) for Nextcloud snap.

* [Ubuntu Server](https://ubuntu.com/download/server) for most hardware
* [Ubuntu IoT](https://ubuntu.com/download/iot) for Raspberry Pi

## Network
Assuming a network where the host running Nextcloud snap acquires a static local IPv4 address from DHCP/router and the required ports 80 and 443 are enabled and internet facing for that IPv4 address, the routers public IPv4 address must be available via DNS (**D**omain **N**ame **S**ystem) request.

- [x] static local IPv4 address from DHCP/router
- [x] internet facing Ports 80 and 443 for local IPv4 address 
- [X] DNS entry pointing to routers public IPv4 address

> [!NOTE]
> [**CG-NAT**](https://en.wikipedia.org/wiki/Carrier-grade_NAT) or *CGN* (**C**arrier **G**rade **N**etwork **A**ddress **T**ranslation) commonly known as [*DSLite*](https://en.wikipedia.org/wiki/Dual-Stack_Lite) (**D**ual **S**tack **L**ite) does not make a public IPv4 address available and is not supported! Contact your ISP or do some research for alternative IPv6 to IPv4 routing.

## Domain name and DNS
While some folks own a TLD (**T**op **L**evel **D**omain) and will probably have a subdomain pointing to the host like `cloud.mydomain.com`, others may require a [DNS provider](https://en.wikipedia.org/wiki/Domain_Name_System) or [DDNS provider](https://en.wikipedia.org/wiki/Dynamic_DNS) for a *domain name* like `cloud.mydomain.mydnsprovider.xyz` pointing to their routers public IPv4 address. That will be the domain name required by the client to reach your Nextcloud instance.

There are plenty [DNS providers](https://en.wikipedia.org/wiki/List_of_managed_DNS_providers) out there to choose from. Some come at a fee, some are free. Often you will have a choice of domain names, sometimes you have to take what is available. Do some research and make the right choice for you.

A DNS entry pointing to your public IPv4 address is a requirement for an SSL Certificate for HTTPS encryption. 

Continue with [**installation**](https://github.com/nextcloud-snap/nextcloud-snap/wiki/install-Nextcloud-snap)
**
