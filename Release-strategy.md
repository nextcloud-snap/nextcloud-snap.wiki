This snap makes the following channels available:

| Channel | Description|
|---------|------------|
| latest/stable | The latest stable release of Nextcloud (**recommended**)<br />(Note that this may not be the latest version of Nextcloud available, but the latest version deemed stable enough for the snap's default channel.)|
| latest/candidate | Release candidates of the snap (not Nextcloud) |
| latest/beta | Trunk of development in the snap |
| latest/edge | Daily build of upstream Nextcloud's master branch<br />(what's coming in the next major release?) |
| 19/edge | Daily build of upstream Nextcloud's stable19 branch<br />(what's coming in the next v19 release?) |
| 18/stable | The latest v18 stable release of Nextcloud |
| 18/edge | Daily build of upstream Nextcloud's stable18 branch<br />(what's coming in the next v18 release?) |
| 17/stable | The latest v17 stable release of Nextcloud |
| 17/edge | Daily build of upstream Nextcloud's stable17 branch<br />(what's coming in the next v17 release?) |

**Note that the only channels that receive significant testing and support are the ones that contain "stable" in their name.** The others are only here both for your convenience and so we can run tests against what's coming so we're made aware of any regressions coming from upstream.

You can install any of these with:

    $ sudo snap install nextcloud --channel=<channel>

Or, if you already have the snap installed, you can switch channels with:

    $ sudo snap refresh nextcloud --channel=<channel>