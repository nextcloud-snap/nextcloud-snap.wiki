Sorry you're in this situation! Don't worry though, the snap is designed with this scenario in mind, and this page will walk you through what you need to do.

There are a few reasons you might be reading this. The most common one is that the snap makes it really easy to skip major versions when updating, which is sadly not supported by Nextcloud. Another possibility is that an automatic update was applied and the new version removed or broke a feature on which you were relying.

First of all, let's get you back up and running. Snaps were designed to have a robust upgrade story. In the case of the Nextcloud snap, every time it refreshes (updates), it takes a snapshot of the database and other version-specific things (not the raw data though, e.g. pictures and documents) and holds them alongside the old revision of the snap. Then it runs all the database migrations and stuff in the new revision. If you skipped major versions, these migrations will fail, leading to a broken Nextcloud. Thankfully, all you need to do is say "yeah this revision of Nextcloud is broken, please get me back to where I was, with the snapshot of the database etc. from before those migrations were run." In snap parlance, that's called a "revert", and it looks like this:

    $ sudo snap revert nextcloud

With that command, you should be back up and running right at the moment _before_ the refresh happened. If that revision was broken in some way, you should [log an issue](https://github.com/nextcloud/nextcloud-snap/issues/new/choose). At this point, your next step depends on why you're here.

### My install was automatically updated (not to another major Nextcloud version) and broke in some way

Make sure you log the above-referenced issue, let's talk about it. Until then, rest assured that, because you reverted away from the broken update, it won't try to refresh to it again. However, if _another_ update is released it will try to refresh to _it_, so make sure to let us know if something is busted.

### My install was automatically updated to the next major Nextcloud version and that major version is broken in some way

Again, make sure you log an issue. Now that you've reverted, though, you should switch tracks for now to make sure Nextcloud doesn't try to update to that major version again until the breakage has been fixed. Let's say the major version that works is v18, and the one that's broken is v19. You just reverted from the broken v19 to the working v18 again. In order to make sure you stay on v18 until v19 is fixed, switch away from the stable channel to the major-version-specific track. In the case of this example, that's `18`:

    $ sudo snap refresh nextcloud --channel=18