# Configure CODE and Nextcloud office on Nextcloud snap

 1. **Install missing packages on Host**:   `sudo apt install fontconfig glibc-source`

 2. **Set Hosts**: `/etc/hosts = localhost`

 3. **Set [config-php](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Configure-config.php)**: `config.php = 'overwrite.cli.url' => 'https://your.sexy.domain.com',`

 4. **Configure CODE & Office**:
  * 4.1  `sudo nextcloud.occ app:disable richdocumentscode`
  * 4.2  `sudo nextcloud.occ app:disable richdocuments`
  * 4.3  `sudo nextcloud.occ config:app:delete richdocuments public_wopi_url`
  * 4.4  `sudo nextcloud.occ config:app:delete richdocuments wopi_url`
  * 4.5  `sudo nextcloud.occ app:enable richdocuments`
  * 4.6  `sudo nextcloud.occ app:enable richdocumentscode`