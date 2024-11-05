# How to configure collabora CODE with Docker for Nextcloud snap

This example will require [Docker](https://www.docker.com/) and a [Reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy) for the CODE server.

Install Docker on host. Create a DNS for subdomain `office.mydomain.tld`. Create a proxy host for port 9980 on reverse proxy pointing to that host and get the domain name encrypted.

## Docker Stack:

```
name: 'code'

services:
  collabora:
    image: collabora/code
    container_name: collabora
    environment:
      - domain=cloud.mydomain.tld  # Replace with your actual domain # disable when using aliasgroups
      # - aliasgroup1=https://cloud.mydomain.tld:443,https://cloud\\.mydomain\\.tld:443 # enable for aliasgroup1
      # - aliasgroup2=https://cloud.otherdomain.tld:443,https://cloud\\.otherdomain\\.tld:443 # enable for aliasgroup2
      # - aliasgroup3=https://cloud.somedomain.tld:443,https://cloud\\.somedomain\\.tld:443 # enable for aliasgroup3
      - username=admin
      - password=********         # Replace with a strong password
      - extra_params=--o:ssl.enable=true
      - dictionaries=en_US,de_DE
    ports:
      - "9980:9980"
    restart: always
```
> [!TIP]
> `- domain` automatic for first/single domain
>
> `- aliasgroup` iterating 1,2,3 for multiple domains IMPORTANT: keep `\\`
>
> `- dictionaries` add or remove dictionaries
>
> WOPI is not necessary when defining aliasgroups
>


## Collabora Docker options (multiple nextcloud clients)

```
- aliasgroup1=https://cloud.mydomain.tld:443,https://cloud\\.mydomain\\.tld:443
- aliasgroup2=https://cloud.otherdomain.tld:443,https://cloud\\.otherdomain\\.tld:443
- aliasgroup3=https://cloud.somedomain.tld:443,https://cloud\\.somedomain\\.tld:443
```

## Dictionaries

```
-e ‘dictionaries=eu de_DE en_GB’
```

Nextcloud Office Statistics and Admin interface:

```
https://office.mydomain.dedyn.io/browser/dist/admin/admin.html
```