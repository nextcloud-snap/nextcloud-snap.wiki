# Database, Apps and Files maintenance

at times it may be nesessary to tidy up files, apps and the database in your Nextcloud snap.
Especially when some third party app has caused issues with the snap and left a "mess" behind. 
These commands in sequence will free up space and shrink the database, see [comment](https://github.com/nextcloud-snap/nextcloud-snap/issues/2758#issuecomment-2143605231)


## rescan and cleanup  

### 1. repair database tree
```bash
sudo nextcloud.occ files:repair-tree
```

### 2. rescan files for all users
```bash
sudo nextcloud.occ files:scan --all
```

### 3. rescan appdata
```bash
sudo nextcloud.occ files:scan-app-data
```

### 4. cleanup orphaned entries
```bash
sudo nextcloud.occ files:cleanup
```

> [!TIP]
> Create a bash script and run all maintenance actions. This could be automated with `crontab`. This is **optional** and **not** a **recommendation**!! As Nextcloud has its own maintenance routines.
> ```bash
>#!/bin/bash
>echo "SCRIPT TO MAKE NEXTCLOUD FILE SCAN NEW EXTERNAL STORAGE AND PERFORM SOME MAINTENANCE";
>echo "1. RESCAN CHANGES AND CLEANUP";
>sudo nextcloud.occ files:repair-tree -n -vvv;
>sudo nextcloud.occ files:scan --all -n -vvv;
>sudo nextcloud.occ files:scan-app-data -n -vvv;
>sudo nextcloud.occ files:cleanup -n -vvv;
>```


> [!NOTE]
>An example is the preview generator app which may be installed to generate previews for all sorts of media files. 
Installing the app and generating previews gobbles up space and slows down system increasing CPU load. In such a 
case, the "cached" files may need to be removed from the system drive to free up space. You can safely delete
the `/var/snap/nextcloud/common/nextcloud/data/appdata_occredxxxx/preview/` directory **after uninstalling** the app. 
Default file previews will be regenerated without the need of the preview generator app taking up much less disk space.

> [!IMPORTANT]
> Be patient, regenerating default previews may take a while depending on resources and when external media needs to be scanned!

# Database, clear undo history

Nextcloud Snap MySQL keeps an 'undo' history ('temp_undo_00x.ibu') which may grow over time and gobble up disk space. The MySQL undo files in `/var/snap/nextcloud/current/mysql` may needed clearing too... if they seem to be too big.

> [!WARNING]
> This is like doing open heart surgery... so be **safe** and **backup** your database!
> ```
> sudo nextcloud.export -d
> ```

> [!CAUTION]
> Access the database with the mysql client:
> ```bash 
> sudo nextcloud.mysql-client
>```
>
> and run the below commands
> 
> ```bash
> use nextcloud;
> 
> CREATE UNDO TABLESPACE temp_undo_003 ADD DATAFILE 'temp_undo_003.ibu';
> 
> ALTER UNDO TABLESPACE innodb_undo_001 SET INACTIVE;
> SELECT NAME, STATE FROM INFORMATION_SCHEMA.INNODB_TABLESPACES WHERE NAME = 'innodb_undo_001';
> ALTER UNDO TABLESPACE innodb_undo_001 SET ACTIVE;
> 
> ALTER UNDO TABLESPACE innodb_undo_002 SET INACTIVE;
> SELECT NAME, STATE FROM INFORMATION_SCHEMA.INNODB_TABLESPACES WHERE NAME = 'innodb_undo_002';
> ALTER UNDO TABLESPACE innodb_undo_002 SET ACTIVE;
> 
> ALTER UNDO TABLESPACE temp_undo_003 SET INACTIVE;
> DROP UNDO TABLESPACE temp_undo_003;
> ```



