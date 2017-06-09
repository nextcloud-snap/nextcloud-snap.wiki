# Attach the output of the following script to the issue (it's pre-formatted):

```
#!/bin/sh

print_info()
{
        echo "### Status"
        echo "\`\`\`"
        systemctl status --no-pager "snap.nextcloud.$1.service"
        echo "\`\`\`"

        echo "### Journal"
        echo "\`\`\`"
        journalctl --no-pager -n100 -u "snap.nextcloud.$1.service"
        echo "\`\`\`"
}

echo "## Apache"
print_info "apache"

echo "## PHP"
print_info "php-fpm"

echo "## MySQL"
print_info "mysql"

echo "## Redis"
print_info "redis-server"

echo "## mDNS Publisher"
print_info "mdns-publisher"

echo "## Certificate Renewer"
print_info "renew-certs"

echo "## Nextcloud Cron"
print_info "nextcloud-cron"
```

# Modify read-only squashfs snaps via overlayfs

To be able to do so, you need to install the overlay snap:
```
sudo snap install overlay
```

Note: The documentation is available in the snap info:
```
snap info overlay
```

Then run (remember to not use the `current` symlink):
```
sudo /snap/overlay/current/overlay /snap/nextcloud/<revision>
```

And now the snap can be edited.