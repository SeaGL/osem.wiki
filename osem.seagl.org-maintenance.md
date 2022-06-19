## Development environment

<details><summary>Prerequisites</summary>

  - [Docker Engine] and [Docker Compose]

</details>

<details><summary>Initialization</summary>

```bash
# Update base images
docker-compose pull

# Build the application image
docker-compose build --build-arg "CONTAINER_USERID=$UID" osem

# Initialize the database
docker-compose run --rm osem bundle exec rake db:setup
```

</details>

Run the test suite:

```bash
docker-compose run --rm osem bundle exec rspec
```

Start a development server:

```bash
docker-compose up
```

<details><summary>Cleanup</summary>

```bash
docker-compose down --rmi 'all' --volumes
```

</details>

## Updates to OSEM

Rebase `SeaGL:main` onto `openSUSE:master`.

## Deployment

<details><summary>Prerequisites</summary>

  - Your SSH public key added to our [Dokku] instance:

    ```bash
    dokku ssh-keys:add 'example_name' < 'example_key.pub'
    ```

  - A Git remote pointing to Dokku:

    ```bash
    git remote add 'production' 'dokku@dokku.seagl.org:osem'
    ```

  - For convenience, an alias to the remote Dokku CLI:

    ```bash
    alias dokku='ssh -t dokku@dokku.seagl.org'
    ```

</details>

<details><summary>Initialization</summary>

```bash
# Create the Dokku app
dokku apps:create 'osem'
dokku builder:set 'osem' selected 'herokuish'
dokku domains:set 'osem' 'osem.seagl.org'

# Configure Rails
dokku config:set 'osem' \
  RAILS_SERVE_STATIC_FILES='true' \
  SECRET_KEY_BASE="$(</dev/urandom tr -dc 'A-Za-z0-9' | head -c 64)"

# Configure the database connection
dokku config:set 'osem' \
  DATABASE_URL='mysql2://username:password@host:port/database' \
  OSEM_DB_ADAPTER='mysql2'

# Configure outgoing mail
dokku config:set 'osem' \
  OSEM_EMAIL_ADDRESS='…' \
  OSEM_SMTP_DOMAIN='…' \
  OSEM_SMTP_ADDRESS='…' \
  OSEM_SMTP_PORT='…' \
  OSEM_SMTP_AUTHENTICATION='…' \
  OSEM_SMTP_USERNAME='…' \
  OSEM_SMTP_PASSWORD='…'

# Configure OSEM
dokku config:set 'osem' \
  OSEM_NAME='SeaGL' \
  OSEM_HOSTNAME='osem.seagl.org'

# Initial deployment
git push 'production' 'main'
```

</details>

Deploy to production:

```bash
git push 'production' 'main'
```

Watch logs:

```bash
dokku logs --tail 'osem'
```


[Docker Compose]: https://docs.docker.com/compose/
[Docker Engine]: https://docs.docker.com/engine/
[Dokku]: https://dokku.com/