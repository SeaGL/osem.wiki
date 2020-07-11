## OSEM upgrade

Here's how to upgrade [Open Source Event Manager](http://osem.io) on osem.seagl.org.

1. Create a local test environment.
    1. _FIXME: is there already a test env on osem.seagl.org?_
1. Load the prod dataset into test.
    1. `mysqldump` the prod db, load into test env
1. Perform upgrades on test.
    1. _FIXME: likely similar to prod_
1. Backup prod database.
    1. Run `/root/backup_mysql_to_gdrive.py`.
    1. Note: prod _code_ should all be committed to source control. _FIXME: where/how are prod secrets backed up? What about other files on disk? Is the whole VM snapshotted?_

## Deploy to Production

### Set up deployment

Production uses [Mina] to manage deployments. Mina is provided as a Ruby gem. Install it locally on your computer via either `bundle install`, or more minimally:

```console
$ grep 'mina' 'Gemfile.lock'
    mina (0.3.8)
$ gem install mina --version '0.3.8'
```

### Deploy current master branch to production

1. From your local computer's checkout of OSEM, run:

    ```bash
    mina deploy --verbose
    ```

1. SSH to `osem.seagl.org` and run:

    ```bash
    cd '/srv/www/osem/current'
    RAILS_ENV='production' ./bin/delayed_job start
    ```

1. Check for any errors:

    ```bash
    tail --follow '/var/log/apache2/error.log'
    ```

## Server upgrade

Here's how to upgrade the underlying Ubuntu 16.04.4 LTS operating system of osem.seagl.org.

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

[mina]: https://github.com/mina-deploy/mina