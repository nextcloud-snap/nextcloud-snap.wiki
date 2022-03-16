This snap makes the following channels available:

| Channel | Description|
|---------|------------|
| latest/stable | The latest stable release of Nextcloud (**recommended**)<br />(Note that this may not be the latest version of Nextcloud available, but the latest version deemed stable enough for the snap's default channel.)|
| latest/candidate | Release candidates of the snap (not Nextcloud) |
| latest/beta | Trunk of development in the snap |
| latest/edge | Daily build of upstream Nextcloud's master branch<br />(what's coming in the next major release?) |
| 23/stable | The latest v23 stable release of Nextcloud |
| 22/stable | The latest v22 stable release of Nextcloud |
| 22/edge | Daily build of upstream Nextcloud's stable22 branch<br />(what's coming in the next v22 release?) |
| 21/stable | The latest v21 stable release of Nextcloud |
| 21/edge | Daily build of upstream Nextcloud's stable21 branch<br />(what's coming in the next v21 release?) |

**Note that the only channels that receive significant testing and support are the ones that contain "stable" in their name.** The others are only here both for your convenience and so we can run tests against what's coming so we're made aware of any regressions coming from upstream.

You can install any of these with:

    $ sudo snap install nextcloud --channel=<channel>

Or, if you already have the snap installed, you can switch channels with:

    $ sudo snap refresh nextcloud --channel=<channel>