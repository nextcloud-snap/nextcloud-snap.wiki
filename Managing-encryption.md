# Managing encryption

Enable HTTPS via self-signed certificates, Let's Encrypt, or custom certificates. HTTP will redirect to HTTPS. Non-custom certificates will automatically be kept up-to-date. See `nextcloud.enable-https -h` for more information. Note that it requires `sudo`.

## HTTP/HTTPS port configuration

By default, the snap will listen on port 80. If you enable HTTPS, it will listen
on both 80 and 443, and HTTP traffic will be redirected to HTTPS. But perhaps
you're [putting the snap behind a reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy) of some kind, in which case you probably
want to change those ports.

If you'd like to change the HTTP port (say, to port 81), run:

    $ sudo snap set nextcloud ports.http=81

To change the HTTPS port (say, to port 444), run:

    $ sudo snap set nextcloud ports.https=444

Note that, assuming HTTPS is enabled, this will cause HTTP traffic to be
redirected to port 444. You can specify both of these simultaneously as well:

    $ sudo snap set nextcloud ports.http=81 ports.https=444

**Note:** Let's Encrypt will expect that Nextcloud is exposed on ports 80 and
443. If you change ports and _don't_ put Nextcloud behind a proxy such that
ports 80 and 443 are sent to Nextcloud for that domain name, Let's Encrypt will
be unable to verify ownership of your domain and will not grant certificates.

**Also note:** Nextcloud's automatic hostname detection can fail when behind
a proxy; you might notice it redirecting incorrectly. If this happens, override
the automatic detection (including the port if necessary), e.g.:

    $ sudo nextcloud.occ config:system:set overwritehost --value="example.com:81"

## Enable Lets Encrypt in Nextcloud snap

```
sudo nextcloud.enable-https lets-encrypt
```

Enter email address and domain/subdomain.
If you need to setup multiple domains then seperate them with a comma.

## Disable Lets Encrypt in Nextcloud snap

```
sudo nextcloud.disable-https lets-encrypt
```

## Disable renew service in Nextcloud snap
Due to a snapd [issue](https://forum.snapcraft.io/t/cant-mask-or-disable-snap-services-why-etc-systemd-instead-of-lib-systemd/33385) it may be necessary to disable the renewal-service manually.

`sudo snap stop --disable $SERVICE`

Example:

`sudo snap stop --disable nextcloud.renew-certs`

### Check renew service in Nextcloud snap

Renew service `renew-certs.service` is automated in Nextcloud-snap.

Check renewal by issuing:

```
sudo journalctl -u snap.nextcloud.renew-certs.service
```

## Self signed certificate in Nextcloud snap

Enable self signed certificate:

```
sudo /snap/bin/nextcloud.enable-https self-signed
```

## Change Nextcloud Lets Encrypt Domain

1. Disable Lets Encrypt
2. Remove all current Certificates
3. Get new Certificates

* **disable HTTPS** (this just removes a symlink, it doesn’t remove any certs):

```
$ sudo nextcloud.disable-https
```

* **remove all/any certificates** that are there (this includes self-signed certs, Let’s Encrypt certs, everything). Make sure you get this command right, you don’t want to delete anything else in the current/ dir:

```
$ sudo rm -rf /var/snap/nextcloud/current/certs
```

* pretend you’re **enabling HTTPS** for the first time, using only the domains you want:

```
$ sudo nextcloud.enable-https lets-encrypt
```

## LetsEncrypt Log

View letsencrypt log in Netxtcloud-snap:

```
sudo cat /var/snap/nextcloud/current/certs/certbot/logs/letsencrypt.log
```

## Reverse proxy and Lets Encrypt 

[Putting Nextcloud-snap behind a reverse proxy](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Putting-the-snap-behind-a-reverse-proxy) 

