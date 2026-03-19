# Change Nextcloud snap temporary upload directory 

Running the snap on limited resources, it may be necessary to move the temporary upload directory to an external drive.

https://github.com/nextcloud-snap/nextcloud-snap/issues/2962

> Usually there is a folder `/var/snap/nextcloud/common/nextcloud/tmp`.
But because my root (system) is on a very small SSD (doesn't like so many write operations), and the folder belongs to it.
I just created a `/tmp` folder on my data drive, where all the nextcloud data is stored.
> 
> In `/var/snap/nextcloud/common/nextcloud/` I renamed the folder to tmp to _tmp.
And then i created a softlink to my data drive.
>
> `ln -s /media/nextcloud/tmp tmp`
>
> NOTE: `/media/nextcloud/` is my HDD drive