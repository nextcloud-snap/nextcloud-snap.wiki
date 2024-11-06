# High Performance Backend for Talk in Nextcloud snap with Docker

## Talk:HPB

This example will require [Docker](https://www.docker.com/) and a [Reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy) for the signalling server, forwarding and encrypting HTTP port 8181 to `https://signal.yourdomain.tld`

1. set reverse proxy to forward (http & WSS `Websockets support`) of endpoints ip:8181 to signal domain `https://signal.yourdomain.tld`
2. allow inbound bypass (on router/FW) for TURN on port 3478 (your.domain.tld:3478)  
   - no encryption necessary for TURN as this will be handled by encrypted Nextcloud snap

> [!TIP]
> make sure you have a long `secretpasswordkey` (min. 24 chars, better 32 chars)
>
>#### create a random 32 character password with `openssl` for each service;
> 
> * issue command in host shell
>```bash
>openssl rand -hex 32
>```
>
> ![grafik](https://github.com/user-attachments/assets/ba52530d-ed98-4857-a224-fb969be28a8d)
>
>
>1. TURN_SECRET
>
>```bash
>openssl rand -hex 32
>```
>
>2. SIGNALING_SECRET  
>
>```bash
>openssl rand -hex 32
>```
>
>3.  INTERNAL_SECRET
>
> * issue command in host shell
>```bash
>openssl rand -hex 32
>```
## create docker stack

```
name: 'hpb'

services:

  nc-talk:
    container_name: talk_hpb
    image: nextcloud/aio-talk:latest
    init: true
    ports:
      - 3478:3478/tcp
      - 3478:3478/udp
      - 8181:8081/tcp
    environment:
      - NC_DOMAIN=cloud.yourdomain.tld
      - TALK_HOST=signal.somedomain.tld
      - TURN_SECRET=78f11b6e0f6a6cabd4d402872fe81e977d48ceaae5f2f3b04b9f3b3283f000c5 #this must be a long password
      - SIGNALING_SECRET=d32a2258992a2abf3650cbdbceef42c197427a9f977757ede335c73aef9a5a14 #this must be a long password
      - TZ=Europe/Berlin
      - TALK_PORT=3478
      - INTERNAL_SECRET=8d26099c0669f62bf9aa80bff89721ba3a7a3eeb12b7e682337348a4f95f8eca #this must be a long password
    restart: unless-stopped
    read_only: true
    tmpfs:
      - /var/log/supervisord
      - /var/run/supervisord
      - /opt/eturnal/run
      - /conf
      - /tmp
```
## Example Nextcloud TURN configuration

![grafik](https://github.com/user-attachments/assets/abff3df2-a0fd-4a4f-aeae-ca6b4ad78cbe)

## Example Nextcloud HPB configuration

![grafik](https://github.com/user-attachments/assets/c657a323-2b9b-48a7-8a5d-6ccb66fa8703)

## Example NGINX proxy manager:

![grafik](https://github.com/user-attachments/assets/b4f55ad6-bfe9-4fde-8a9a-68b0320a73cc)


