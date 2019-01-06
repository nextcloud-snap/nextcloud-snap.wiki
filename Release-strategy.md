This snap makes the following channels available:

| Channel | Description|
|---------|------------|
| stable | The latest stable release of Nextcloud (**recommended**) |
| candidate | Release candidates of the snap (not Nextcloud) |
| beta | Trunk of development in the snap |
| edge | Daily build of upstream Nextcloud's master branch<br />(what's coming in the next major release?) |
| 15/candidate | Release candidates of the snap running Nextcloud v15 |
| 15/edge | Daily build of upstream Nextcloud's stable15 branch<br />(what's coming in the next v15 release?) |
| 14/candidate | Release candidates of the snap running Nextcloud v14 |
| 14/edge | Daily build of upstream Nextcloud's stable14 branch<br />(what's coming in the next v14 release?) |
| 13/stable | The latest v13 stable release of Nextcloud |
| 13/edge | Daily build of upstream Nextcloud's stable13 branch<br />(what's coming in the next v13 release?) |
| 12/stable | The latest v12 stable release of Nextcloud |
| 12/edge | Daily build of upstream Nextcloud's stable12 branch<br />(what's coming in the next v12 release?) |

You can install any of these with:

    $ sudo snap install nextcloud --channel=<channel>

Or, if you already have the snap installed, you can switch channels with:

    $ sudo snap refresh nextcloud --channel=<channel>