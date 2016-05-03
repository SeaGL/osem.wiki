## OSEM upgrade

Here's how to upgrade [Open Source Event Manager](http://osem.io) on osem.seagl.org.

1. Create a local test environment.
    1. _FIXME: is there already a test env on osem.seagl.org?_
1. Load the prod dataset into test.
    1. `mysqldump` the prod db, load into test env
1. Perform upgrades on test.
    1. _FIXME: likely similar to prod_
1. Backup prod database.
    1. Run `/root/backup_mysql_to_owncloud.py`.
    1. Note: prod _code_ should all be committed to source control. _FIXME: where/how are prod secrets backed up? What about other files on disk? Is the whole VM snapshotted?_
1. Perform upgrades on prod.
    1. _FIXME: what branch is prod on?_
    1. _FIXME: use a special branch just for ready-for-prod code, e.g. `stable`._
    1. `cd ~ubuntu/osem/`
    1. `git pull --ff-only`
    1. `RAILS_ENV=production bundle exec rake assets:precompile`
    1. `sudo service apache2 restart`
    1. `sudo tail -f /var/log/apache2/error.log`

## Server upgrade

Here's how to upgrade the underlying Ubuntu 14.04 LTS operating system of osem.seagl.org.

1. `sudo sh -c (apt-get update && apt-get -y dist-upgrade && apt-get -y autoremove --purge && reboot)`

## Security

- [x] regular upgrades
- [ ] separate user accounts
- [x] fail2ban
- [x] software firewall
- [ ] provision with ansible
- [ ] Let's Encrypt

## Firewall

Show firewall with `sudo ufw status`. Add holes like `sudo ufw allow 80`. Close holes like `sudo ufw delete allow 80`.