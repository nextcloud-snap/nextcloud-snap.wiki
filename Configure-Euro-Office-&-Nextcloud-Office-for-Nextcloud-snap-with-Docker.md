# Configure Euro‐Office & Nextcloud Office for Nextcloud snap with Docker

> [!NOTE]
>**Be aware, this how to is as-is and is not supported by the Nextcloud snap team!**

* official documentation
https://help.nextcloud.com/t/how-to-install-euro-office-in-nextcloud/246445

This example will require [Docker](https://www.docker.com/) and a [Reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy) for the Euro-Office document server.

Install Docker on host. Create a DNS for subdomain like `eurooffice.mydomain.tld`. Create a proxy host for HTTP & WSS (Websockets Support) for port `8890` on reverse proxy pointing to that host and get the domain name encrypted.


<img width="1160" height="808" alt="grafik" src="https://github.com/user-attachments/assets/2822f1a8-6df7-4dac-a953-9cde3313e9a5" />


> [!IMPORTANT]
> make sure you have a long `JWT_SECRET` (**min. 24 chars**, better **32 chars**) for each service!
>
> ### Create a random 32 character password with `openssl` for each service;
> Make sure you create a long `JWT_SECRET` (min. 24 chars, better 32 chars) **for each service**! 
> Note down the `JWT_SECRET` as you will need them for creating the Docker stack and for configuring Nextcloud Office.
> * issue command in host shell
>```bash
>openssl rand -hex 32
>```
>
> ![grafik](https://github.com/user-attachments/assets/ba52530d-ed98-4857-a224-fb969be28a8d)

## Docker stack

```
services:
    euro-office:
        container_name: euro-office
        image: ghcr.io/euro-office/documentserver:latest
        restart: unless-stopped
        environment:
            - JWT_ENABLED=true
            - JWT_SECRET=9316adec2dd1c83cdab77777d75424e2fd000957h386ba45k92e6860g1713403
        ports:
            - 8890:80
        volumes:
            - euro-office_data:/var/lib/euro-office
            - euro-office_config:/etc/euro-office
            - euro-office_logs:/var/log/euro-office
            - ./custom-fonts:/usr/share/fonts/custom
        tty: true
        stdin_open: true

volumes:
    euro-office_data:
    euro-office_config:
    euro-office_logs:
```

## Install Nextcloud Office connector on Nextcloud snap

* Install "Nextcloud Office" from app store in Nextcloud

or

* issue in commandline:
```
sudo nextcloud.occ app:enable eurooffice
```
## configure Nextcloud Office in Nextcloud

* enter your documentserver URL `https://eurooffice.mydomain.tld`
* enter secret key (JWT_SECRET as defined in docker stack `9316adec2dd1c83cdab77777d75424e2fd000957h386ba45k92e6860g1713403`)

<img width="618" height="391" alt="grafik" src="https://github.com/user-attachments/assets/9bec60fc-afb7-4e4b-b568-4cf9a10b70c0" />

