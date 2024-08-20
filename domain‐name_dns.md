# Domain name and DNS
While some folks own a TLD (**T**op **L**evel **D**omain) and will probably have a subdomain pointing to the host like `cloud.mydomain.com`, others may require a [DDNS provider](https://en.wikipedia.org/wiki/Dynamic_DNS) for a *domain name* like `cloud.mydomain.mydnsprovider.xyz` pointing to their routers public IPv4 address. Thus [DNS](https://en.wikipedia.org/wiki/Domain_Name_System) (**D**omain **N**ame **S**ystem) resolves a "human readable domain name" to your public IPv4 address. That will be the domain name required by the client to reach your Nextcloud instance.

There are plenty [DDNS providers](https://en.wikipedia.org/wiki/Dynamic_DNS) out there to choose from. Some come at a fee, some are free. Often you will have a choice of domain names, sometimes you have to take what is available. Do some research and make the right choice for you.

A DNS entry pointing to your public IPv4 address is a requirement for an SSL Certificate for HTTPS encryption. 

Continue with [**installation**](https://github.com/nextcloud-snap/nextcloud-snap/wiki/install-Nextcloud-snap)