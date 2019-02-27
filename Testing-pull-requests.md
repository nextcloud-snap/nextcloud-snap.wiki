:warning: **Anyone can create a pull request**. Make sure you trust the author and/or the changes made by the author before installing a snap automatically built from the pull request. :warning:

You want to help evaluate a pull request? That's awesome, we'd love your help!

Whenever someone creates (or pushes an update to) a pull request, a snap is automatically built and released into an ephemeral channel unique to that pull request. You can see that happening as part of the status checks for that pull request.

[[images/pr-snap-builder.png]]

You can test out the changes you see in the pull request by installing the snap from that channel:

    $ sudo snap install nextcloud --channel=beta/pr-<number>

Or, if you already have it installed:

    $ sudo snap refresh nextcloud --channel=beta/pr-<number>

It's **not recommended** to test out half-baked pull requests on running instances. If you disregard this warning, at least make sure to revert back to where you were once you've completed your testing:

    $ sudo snap revert nextcloud