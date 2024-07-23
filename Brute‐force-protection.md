# Brute-force protection

Nextcloud features brute-force protection which will block an ip-address or disable a user after too many failed login attempts. 

See [Brute-force settings app](https://apps.nextcloud.com/apps/bruteforcesettings)

See [Nextcloud documentation](https://docs.nextcloud.com/server/latest/admin_manual/configuration_server/bruteforce_configuration.html)

## Unblock / reset an ip-address

issue command on host:
```
sudo nextcloud.occ security:bruteforce:reset <ip-address>
```

or 

## Re-enable a disabled user  

issue command on host:
```
sudo nextcloud.occ user:enable <name of user>
```
