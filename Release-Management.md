:construction: This page is still under construction. :construction:

We try to automate as much of our release management process as possible, but that's a journey, and there's still manual work needed. This document serves as a reference for understanding both what manual work is needed, as well as the entire automated system should anything need to be updated in the future.

# Systems involved

Our release management process relies heavily on the following systems:

- [**Launchpad**](https://launchpad.net/nextcloud-snap): The snap builder
  - A number of snap packages are setup in Launchpad to build if its underlying git branch changes
- **GitHub Actions**: Our CI system
  - Runs tests against each pull request
  - Syncs git changes to Launchpad, which spins up new snap builds depending on branch
  - Runs a number of scheduled jobs:
    - Daily: Modify `develop` branch such that it'll pull Nextcloud from a development branch, and push to Launchpad branches to spin daily builds
    - Daily: Run tests against the daily snaps, so we're aware of inbound breakage coming from upstream