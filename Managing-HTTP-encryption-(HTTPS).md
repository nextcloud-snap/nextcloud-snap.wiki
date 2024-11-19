# Lets Encrypt

Nextcloud snap includes a service for automated HTTPS encryption using Lets Encrypt, self-signed certificates, or custom certificates. 

Enable HTTPS via Lets Encrypt. HTTP will redirect to HTTPS. Non-custom certificates will automatically be kept up-to-date. See `nextcloud.enable-https -h` for more information. Note that this requires `sudo` or root privileges.

Run `nextcloud.enable-https -h` for more information:
+ issue command in host shell

```
sudo nextcloud.enable-https -h
```
![grafik](https://github.com/nextcloud-snap/nextcloud-snap/assets/54933878/59bee2ab-92fe-479d-a97f-6d192d1d8419)

## Enable Lets Encrypt in Nextcloud snap:
+ issue command in host shell

```
sudo nextcloud.enable-https lets-encrypt
```

> [!TIP]
> Read the resulting response carefully and ensure the requirements are met.
> 
> ![grafik](https://github.com/user-attachments/assets/01d50359-fa8c-40fa-8033-547bfd652457)
> 
> - [x] [domain name and DNS](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Installation-requirements#domain-name-and-dns)
> - [x] [network requirements](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Installation-requirements#network)

Enter valid email address and domain/subdomain.
If you need to setup multiple domains then separate the domains/subdomains with a comma.

## Lets Encrypt failed after entering incorrect data.

If you've tried to encrypt your Nextcloud snap with Lets Encrypt and something went wrong after entering incorrect data, you'll need to correct that data. 

You may run into a `... permission error` because only root may overwrite the data. 

Simply switch user to root `sudo -i` and try entering the correct data as root `# nextcloud.enable-https lets-encrypt`. 

If that doesn't work, you'll need to [start from scratch](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-HTTP-encryption-(HTTPS)#change-lets-encrypt-domain----lets-encrypt-from-scratch).

## Disable Lets Encrypt in Nextcloud snap

```
sudo nextcloud.disable-https lets-encrypt
```

## Disable renew service in Nextcloud snap

Due to a snapd [issue](https://forum.snapcraft.io/t/cant-mask-or-disable-snap-services-why-etc-systemd-instead-of-lib-systemd/33385) it may be necessary to disable the renewal-service manually.
```
sudo snap stop --disable $SERVICE
```

Example:
```
sudo snap stop --disable nextcloud.renew-certs
```

## Check renew service in Nextcloud snap

Renew service `renew-certs.service` is automated in Nextcloud-snap.

Check renewal by issuing:

```
sudo journalctl -u snap.nextcloud.renew-certs.service
```

## Self signed certificate in Nextcloud snap

Enable self signed certificate:

```
sudo nextcloud.enable-https self-signed
```

## Change Lets Encrypt domain -- Lets Encrypt from scratch

1. Disable Lets Encrypt
2. Remove all current Certificates
3. Get new Certificates

* **disable HTTPS** (this just removes a symlink, it doesn’t remove any certificates):

```
sudo nextcloud.disable-https
```

* **remove all/any certificates** that are there (this includes self-signed certs, Let’s Encrypt certificates, everything). Make sure you get this command right, you don’t want to delete anything else in the current/ directory:

```
sudo rm -rf /var/snap/nextcloud/current/certs
```

* add required empty directories:

```
sudo mkdir -p /var/snap/nextcloud/current/certs/certbot
```

* pretend you’re **enabling HTTPS** for the first time, using only the domains you want:

```
sudo nextcloud.enable-https lets-encrypt
```

> [!NOTE]
> You may run into a `... permission error` because only root may overwrite the data. 
>
> Switch to root by issuing; `sudo -i` and try entering the correct data as root `# nextcloud.enable-https lets-encrypt`. 

## Lets Encrypt Log

View Lets Encrypt log in Netxtcloud snap:

```
sudo cat /var/snap/nextcloud/current/certs/certbot/logs/letsencrypt.log
```
----
## Troubleshooting "Multi-Perspective Validation & Geoblocking"

suddenly Lets Encrypt renewal requests fail with errors:

![grafik](https://github.com/user-attachments/assets/a26edfd5-8518-4156-bc41-7d5dfa0928af)

see [Lets Encrypt Multi-Perspective Validation & Geoblocking](https://community.letsencrypt.org/t/multi-perspective-validation-geoblocking-faq/218158)

check firewall and allow validation from disallowed IP's (e.g. NL & GB)

----
- [HTTP/HTTPS port configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Port-configuration)
- [Putting Nextcloud snap behind a reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy)
- [Let NGINX proxy manager handle encryption](https://github.com/nextcloud-snap/nextcloud-snap/wiki/NGINX-proxy-manager)