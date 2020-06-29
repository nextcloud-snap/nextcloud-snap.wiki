Sorry you're in this situation! Don't worry though, the snap is designed with this scenario in mind, and this page will walk you through what you need to do.

There are a few reasons you might be reading this. The most common one is that the snap makes it really easy to skip major versions when updating, which is sadly not supported by Nextcloud. Another possibility is that an automatic update was applied and the new version removed or broke a feature on which you were relying.

Snaps were designed to have a robust upgrade story. In the case of the Nextcloud snap, every time it refreshes (updates), it takes a snapshot of the database and other version-specific things (not the raw data though, e.g. pictures and documents) and holds them alongside the old revision of the snap. Then it runs all the database migrations and stuff in the new revision. If you skipped major versions, these migrations will fail, leading to a broken Nextcloud. Thankfully, all you need to do is say "yeah this revision of Nextcloud is broken, please get me back to where I was, with the snapshot of the database etc. from before those migrations were run." In snap parlance, that's called a "revert", and it looks like this:

    $ sudo snap revert nextcloud

With that command, you should be back up and running right at the moment _before_ you tried to refresh in the first place.