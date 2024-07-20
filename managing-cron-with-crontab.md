# Managing cron 

[The complete cron job guide](https://cronitor.io/guides/cron-jobs?utm_source=crontabguru&utm_campaign=cron_reference&utm_content=21)

## view root crontab on host 
```bash
sudo crontab -l
```
## edit root crontab on host 
```bash
sudo crontab-e
```
## add root cronjob as root 
```bash
* * * * * nextcloud.occ preview:generate-all -vvv
```
## add root cronjob as user 
```bash
* * * * * su <USER> /home/<USER>/path/to/script.sh
```
see https://crontab.guru/ for required schedule expression
