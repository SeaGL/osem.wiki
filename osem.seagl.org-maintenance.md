## OSEM upgrade

Here's how to upgrade [Open Source Event Manager](http://osem.io) on osem.seagl.org.

1. create a local test environment
1. load the prod dataset into test
1. perform upgrades on test

## Server upgrade

Here's how to upgrade the underlying Ubuntu 14.04 LTS operating system of osem.seagl.org.

1. `sudo sh -c (apt-get update && apt-get -y dist-upgrade && apt-get -y autoremove --purge && reboot)`