This snap makes the following channels available:

| Channel | Description|
|---------|------------|
| stable | The latest stable release of Nextcloud (**recommended**)<br />(Note that this may not be the latest version of Nextcloud available, but the latest version deemed stable enough for the snap's default channel.)|
| candidate | Release candidates of the snap (not Nextcloud) |
| beta | Trunk of development in the snap |
| edge | Daily build of upstream Nextcloud's master branch<br />(what's coming in the next major release?) |
| 17/edge | Experimental builds of v17 |
| 16/stable | The latest v16 stable release of Nextcloud |
| 16/edge | Daily build of upstream Nextcloud's stable16 branch<br />(what's coming in the next v16 release?) |
| 15/stable | The latest v15 stable release of Nextcloud |
| 15/edge | Daily build of upstream Nextcloud's stable15 branch<br />(what's coming in the next v15 release?) |

**Note that the only channels that receive significant testing and support are the ones that contain "stable" in their name.** The others are only here both for your convenience and so we can run tests against what's coming so we're made aware of any regressions coming from upstream.

You can install any of these with:

    $ sudo snap install nextcloud --channel=<channel>

Or, if you already have the snap installed, you can switch channels with:

    $ sudo snap refresh nextcloud --channel=<channel>