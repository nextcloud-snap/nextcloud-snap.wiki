This snap makes the following channels available:

| Channel | Description|
|---------|------------|
| stable | The latest stable release of Nextcloud (**recommended**)<br />(Note that this may not be the latest version of Nextcloud available, but the latest version deemed stable enough for the snap's default channel.)|
| candidate | Release candidates of the snap (not Nextcloud) |
| beta | Trunk of development in the snap |
| edge | Daily build of upstream Nextcloud's master branch<br />(what's coming in the next major release?) |
| 16/candidate | Release candidates of upstream Nextcloud v16 |
| 16/edge | Daily build of upstream Nextcloud's stable16 branch<br />(what's coming in the next v16 release?) |
| 15/stable | The latest v15 stable release of Nextcloud |
| 15/edge | Daily build of upstream Nextcloud's stable15 branch<br />(what's coming in the next v15 release?) |
| 14/stable | The latest v14 stable release of Nextcloud |
| 14/edge | Daily build of upstream Nextcloud's stable14 branch<br />(what's coming in the next v14 release?) |

Note that the only channels that receive significant testing and support are the ones that contain "stable" in their name.

You can install any of these with:

    $ sudo snap install nextcloud --channel=<channel>

Or, if you already have the snap installed, you can switch channels with:

    $ sudo snap refresh nextcloud --channel=<channel>