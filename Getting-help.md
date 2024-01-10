# Getting Help

There are a plenty possibilities why your Nextcloud instance has suddenly stopped working. If you're lucky the [logs](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Managing-logs) could help figure out a probable cause. Depending on the scenario there is a good chance someone in the community has had a similar issue somewhere and knows how to resolve it. It all depends on how you ask the community for assistance. Demanding immediate support is not going to get you very far and you're sure to be ignored.

Most importantly don't panic! Relax, take a deep breath and consider your options carefully. Write down everything that comes to mind like steps taken, changes made recently etc. and then structure that information. Do the basics, check the logs and try to get a grasp of the situation. 

If you've come this far, then you're on the right track!

* Recollect and list steps taken 
* Ensure nothing was missed:
  * Check [Requirements](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Installation-requirements)
  * Consult [Wiki](https://github.com/nextcloud-snap/nextcloud-snap/wiki)
  * Check [configuration](https://github.com/nextcloud-snap/nextcloud-snap/wiki/configure-Nextcloud-snap)
  * Check [FAQ's](https://github.com/nextcloud-snap/nextcloud-snap/wiki/FAQ's)
  * Check if similar [issues](https://github.com/nextcloud-snap/nextcloud-snap/issues) have been reported
  * Having an issue with a **third party app**? Log an issue against the app.
* [**Run the debugging script**](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Issue-Debugging-Scripts#debugging-script) before raising an issue
* [**Create an issue**](https://github.com/nextcloud-snap/nextcloud-snap/issues) and complete the bug report (the more information the better)

## Disaster recovery

Depending on the type of failure, there is a good chance of recovering your raw data. By default all the stuff you care about is in the `/var/snap/nextcloud` directory. So just copy the entire directory to another another drive (or machine). In the worst case you lose your database, but at least you'll preserve your raw data. Your raw data can be found in `/var/snap/nextcloud/common/nextcloud/data` if you haven't changed your data directory.

Not having a backup makes a bad situation worse. There is nothing anyone can do if you don't backup your data. You are responsible for your data! A good backup strategy will enable data recovery in the case of disaster. So depending on your backup frequency and how often you practice restoring your backup, you'll have a good chance of system recovery within a couple of hours with limited data loss. See [backup, restore & migrate](https://github.com/nextcloud-snap/nextcloud-snap/wiki/Backup-and-Restore) Nextcloud snap.