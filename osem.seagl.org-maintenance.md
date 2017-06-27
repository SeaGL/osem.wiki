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

## Deploy to Production

### Setup deployment

Production uses the mina util to manage deployments. mina is provided as a ruby gem. Install it locally on your computer via `gem install mina`

### Deploy current master branch to production

1. From your local computer's checkout of osem, run `mina deploy -v`
1. ssh to `osem.seagl.org` and run `cd /srv/www/osem/current; RAILS_ENV=production bin/delayed_job start`
1. `tail -f /var/log/apache2/error.log` for any errors post deploy

## Server upgrade

Here's how to upgrade the underlying Ubuntu 14.04 LTS operating system of osem.seagl.org.

1. `sudo sh -c (apt-get update && apt-get -y dist-upgrade && apt-get -y autoremove --purge && reboot)`

## Security

- [x] regular upgrades
- [x] separate user accounts
- [x] fail2ban
- [x] software firewall
- [ ] provision with ansible
- [ ] Let's Encrypt

## Firewall

Show firewall with `sudo ufw status`. Add holes like `sudo ufw allow 80`. Close holes like `sudo ufw delete allow 80`.