# How to configure collabora CODE with docker for Nextcloud snap

This example will require [Docker](https://www.docker.com/) and a [Reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy) for the CODE server.

Install Docker on host. Create a DNS for subdomain like `myoffice.mydomain.tld`. Create a proxy host for port 9980 on reverse proxy pointing to that host and get the domain name encrypted.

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
> `- dictionaries` add or remove dictionaries comma seperated
>
> WOPI is not necessary when defining aliasgroups
>


## Collabora Docker options (multiple nextcloud clients)

Each `aliasgroup` represents the allowed "client" domain, which will prevent unregistered clients from accessing the CODE server making WOPI clients obsolete. WOPI clients are registered per IP which makes it difficult if clients have dynamic/changing IP's. Thus using aliasgroups resolves the issue of allowed WOPI client IP's.

> [!TIP]
> disable the `- domain=` environment (by commenting `#`) when using `- aliasgroup=`, enable `- aliasgroup` by uncommenting `#`
>
> be aware of the domain formatting conventions when defining WOPI clients using `\\` as separator before `.`

```
# - domain=cloud.mydomain.tld  # Replace with your actual domain # disable when using aliasgroups
- aliasgroup1=https://cloud.mydomain.tld:443,https://cloud\\.mydomain\\.tld:443
- aliasgroup2=https://cloud.otherdomain.tld:443,https://cloud\\.otherdomain\\.tld:443
- aliasgroup3=https://cloud.somedomain.tld:443,https://cloud\\.somedomain\\.tld:443
```

## Dictionaries

```
-e ‘dictionaries=de_DE,en_GB,en_US’
```

Nextcloud Office Statistics and Admin interface:

```
https://myoffice.mydomain.tld/browser/dist/admin/admin.html
```

----

## How to install and configure Collabora Online on a separate server for Nextcloud Snap

https://github.com/yannicklescure/wiki-md/blob/main/nextcloud/install-configure-collabora-online-nextcloud-snap-server.md