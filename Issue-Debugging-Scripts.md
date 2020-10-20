# Paste in the output of the following script to the issue (it's pre-formatted, please don't make them attachments):

```
#!/bin/sh

print_info()
{
        echo "### Status"
        echo "\`\`\`"
        sudo systemctl status --no-pager "snap.nextcloud.$1.service"
        echo "\`\`\`"

        echo "### Journal"
        echo "\`\`\`"
        sudo journalctl --no-pager -n100 -u "snap.nextcloud.$1.service"
        echo "\`\`\`"
}

start_section()
{
        echo "<details>"
        echo "  <summary>$1</summary>"
        echo "  <p>"
        echo ""
}

end_section()
{
        echo "  </p>"
        echo "</details>"
        echo ""
}

start_section "Apache"
print_info "apache"
echo "### Error log"
echo "\`\`\`"
sudo cat /var/snap/nextcloud/current/logs/apache_errors.log
echo "\`\`\`"
end_section

start_section "PHP"
print_info "php-fpm"
echo "### Error log"
echo "\`\`\`"
sudo cat /var/snap/nextcloud/current/logs/php-fpm_errors.log
echo "\`\`\`"
end_section

start_section "MySQL"
print_info "mysql"
echo "### Error log"
echo "\`\`\`"
sudo cat /var/snap/nextcloud/current/logs/mysql_errors.log
echo "\`\`\`"
end_section

start_section "Redis"
print_info "redis-server"
end_section

start_section "mDNS Publisher"
print_info "mdns-publisher"
end_section

start_section "Certificate Renewer"
print_info "renew-certs"
end_section

start_section "Nextcloud Cron"
print_info "nextcloud-cron"
end_section

start_section "Nextcloud Fixer"
print_info "nextcloud-fixer"
end_section

start_section "Nextcloud configuration"
echo "\`\`\`"
sudo nextcloud.occ config:list
echo "\`\`\`"
end_section

start_section "snap version"
echo "\`\`\`"
snap version
echo "\`\`\`"
end_section

start_section "nextcloud version"
echo "\`\`\`"
snap list nextcloud --all
echo "\`\`\`"
end_section

start_section "nextcloud interfaces"
echo "\`\`\`"
snap connections nextcloud
echo "\`\`\`"
end_section
```

## Eh? How do I do that?

Create a new file:

    $ touch script

Open that file in a text editor and paste in the above. Now make the file executable:

    $ chmod a+x script

Finally, run it (it may prompt for your password so it can obtain the logs):

    $ ./script