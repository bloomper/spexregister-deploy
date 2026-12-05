# Spexregister Deploy

Docker Compose setup for running Spexregister (server, web, MySQL) on a single host. Cloudflare is used on staging
only: staging is published through a Cloudflare Tunnel, so that host needs no open inbound ports and no reverse proxy
(`cloudflared` dials out to Cloudflare, which terminates TLS and forwards each public hostname to a container).
Production uses no Cloudflare and sits behind its own reverse proxy (see *Production*).

Keycloak runs from [fgv-infra-deploy][1] on the same host, because Nyuppsättning logs in through the same realm.
Set it up first.

```
Staging:
Browser ──https──▶ Cloudflare ──tunnel──▶ cloudflared ─┬─▶ spexregister-web:3000   (WEB_HOST)
                                                       └─▶ spexregister-api:8080   (API_HOST)

spexregister-web ──http──▶ spexregister-api:8080 ──▶ spexregister-mysql
spexregister-web ──http──▶ umami-server:3000                       (network fgv-<DEPLOY_ENV>)
                           spexregister-api ──http──▶ keycloak-server:8080   (same network)
fgv-revival-deploy's revival-api ──http──▶ spexregister-api:8080     (same network)
```

The web talks to the API over this project's default network. The API also joins the network `fgv-<DEPLOY_ENV>`,
which `fgv-infra-deploy` creates, to reach Keycloak's signing keys and admin API and, on staging, Mailpit.
Nyuppsättning's server reads spex from the API there as `spexregister-api`. The web joins it too, to forward its visitor
statistics to Umami in `fgv-infra-deploy` as `umami-server`. Browsers and the web reach Keycloak at its
public `KEYCLOAK_HOST`. The API hostname publishes the whole API (GraphQL, MCP and `/docs`) for other applications
and MCP clients.

Every service is named after its application and role, as in `fgv-infra-deploy` and `fgv-revival-deploy`, so
names on the shared network say where they come from.

## Files

| File                          | Purpose                                                                    |
|-------------------------------|----------------------------------------------------------------------------|
| `compose.yaml`                | Services shared by every environment, configured entirely from `.env`      |
| `compose.tunnel.yaml`         | `cloudflared` connector for the Cloudflare Tunnel, staging only            |
| `staging.env.example`         | Template for `.env` on the staging host                                    |
| `production.env.example`      | Template for `.env` on the production host                                 |
| `bin/init-secrets.sh`         | Generates random secrets into `secrets/` and copies the client secrets from `fgv-infra-deploy` (never overwrites existing ones) |
| `bin/backup-db.sh`            | Dumps the database into `backups/`, pruning dumps older than 14 days       |

`COMPOSE_FILE` in `.env` selects the overlays, so plain `docker compose ...` commands work on each host.

Every service runs from a published image, so the host needs only this repo:

| `.env` variable  | Image                          | Source repo            |
|------------------|--------------------------------|------------------------|
| `API_IMAGE`      | `bloomper/spexregister-server` | `spexregister-server`  |
| `WEB_IMAGE`      | `bloomper/spexregister-web`    | `spexregister-web`     |

## 1. Host

Set up the host and Keycloak as [fgv-infra-deploy][1] describes. Keycloak must be running before the first start
below.

## 2. Cloudflare (staging only)

Only staging uses Cloudflare. On production, skip this section and point `WEB_HOST` and `API_HOST` at production's
reverse proxy (see *Production*).

Staging's DNS must be hosted on Cloudflare. Use single-level subdomains such as
`register-staging.example.org`. A name like `api.register.example.org` is two levels deep, and the free
Universal SSL certificate doesn't cover it.

1. Networking → Tunnels → *Create a tunnel* → Cloudflared. Name it e.g. `fgv-spexregister-staging`.
   Keycloak has its own tunnel.
2. Copy the token from the install command (the long string after `--token`).
3. On the tunnel's **Routes** tab, select *Add route* → *Published application* once for each row below.
   Enter the hostname as subdomain plus domain, and the service in **Service URL**. Cloudflare creates the
   DNS records itself.

   | Hostname     | Service URL                     |
   |--------------|---------------------------------|
   | `WEB_HOST`   | `http://spexregister-web:3000`  |
   | `API_HOST`   | `http://spexregister-api:8080`  |

4. Restrict who can reach staging with Cloudflare Access. See *Cloudflare Access* below. Production has no Access.

### Cloudflare Access

Access puts a Cloudflare login in front of a hostname or path before any request reaches the tunnel. The one-time
setup of Zero Trust is described in `fgv-infra-deploy`'s README.

**Applications:** go to **Zero Trust → Access controls → Applications → Add an application → Self-hosted**.
An application with no policy denies everyone.

| Application            | Destinations                                | Allow policy                          |
|------------------------|---------------------------------------------|---------------------------------------|
| Spexregister staging   | `WEB_HOST`                                  | *Emails*: testers, or *Emails ending in*: a domain |

Leave `API_HOST` unprotected: other applications and MCP clients can't complete an Access login, and the API already
requires a Keycloak token.

Testers then go through two logins: the Access PIN for `WEB_HOST`, then their Keycloak user.

## 3. Checkout and configuration

```shell
git clone https://github.com/bloomper/spexregister-deploy.git
cd spexregister-deploy

cp staging.env.example .env               # set the hostnames and email addresses
bin/init-secrets.sh                       # copies the client secrets from ../fgv-infra-deploy
nano secrets/cloudflared.env              # staging only: TUNNEL_TOKEN=<token from step 2>
mkdir -p data/api/log_data data/api/index_data data/api/impex_data
sudo chown -R 1000:1000 data/api
```

`bin/init-secrets.sh` copies the `fgv-admin`, `fgv-spexregister` and `fgv-spexregister-service` client secrets from
`fgv-infra-deploy/secrets/clients/`, next to this checkout or one level further up. Set `INFRA_DEPLOY` to its path if it
is elsewhere.

For visitor statistics, add a website for `WEB_HOST` in `fgv-infra-deploy`'s Umami (see *Umami* in its README) and
put its ID in `UMAMI_WEBSITE_ID`. The web serves Umami's tracker as `/stats/script.js` and forwards events from
`/stats/api/send`, so browsers only talk to `WEB_HOST`. Leave the ID empty to send nothing.

`SPEXIPEDIA_WEB_URL`, `MEMBERSHIP_WEB_URL`, `REVIVAL_WEB_URL`, `SPEXIFY_WEB_URL`, `SPEXFLIX_WEB_URL`, `SPEXGRAM_WEB_URL` and
`ARCHIVE_WEB_URL` are the other applications' web addresses. The web's header lists each one that is set, and that the
user can open, in its application switcher. Leave one empty to leave it out.

Spex, revivals, spex categories, tasks, task categories and characters are maintained in Spexipedia. The API keeps a
copy, read from Spexipedia's change feed as the `fgv-spexregister-service` client: when Spexipedia announces a change, and
every five minutes. Spexipedia's API must be up, and on the `fgv` network as `spexipedia-api`, before the sample data
can be imported (the import waits up to ten minutes for it). Set `SPEXIPEDIA_GRAPHQL_URL` to reach it elsewhere. The
admin page *Underhåll* shows how far the copy has got.

FGV memberships are kept in Medlemskap (`fgv-membership`). The API keeps a read-only copy, read from Medlemskap's change
feed as `fgv-spexregister-service` the same way: when Medlemskap announces a change, and every five minutes. Medlemskap's
API must be on the `fgv` network as `membership-api`; set `MEMBERSHIP_GRAPHQL_URL` and `MEMBERSHIP_API_URL` to reach it
elsewhere. When a spexare is deleted, the API tells Medlemskap, which keeps the memberships and payments as bookkeeping
records. `MEMBERSHIP_WEB_URL` is where the web links a member to Medlemskap. The admin page *Underhåll* shows how far
this copy has got too.

The API accepts tokens only from the Keycloak clients in `API_SECURITY_AUTHORIZED_PARTIES` (see `compose.yaml` for the
default list); others get `401`. To migrate from Spexregister 1.x (`spexregister-migration`), set it in `.env` to the
default list plus `fgv-spexregister-migration`, and set `API_IMPORT_SAMPLE_DATA=false`, as the sample data would
otherwise replace the migrated data at the next start. Then `docker compose up -d spexregister-api`. Remove the
`API_SECURITY_AUTHORIZED_PARTIES` line again when the migration is done.

The `spexregister-api` container runs as user and group 1000, so it needs to own `data/api`. Create the directories
before the first start: Docker would otherwise create them owned by root, and the container couldn't write to them.

## 4. First start

```shell
docker compose up -d
docker compose logs -f spexregister-api   # sample data import takes a while
```

With `API_IMPORT_SAMPLE_DATA=true` the API replaces all data on every start; it never changes Keycloak. The sample
users (`admin@fgv.nu`, `editor@fgv.nu`, `user@fgv.nu` and the members `member01@fgv.nu` to `member50@fgv.nu`) are
`fgv-infra-deploy`'s: run its `bin/seed-users.sh` once, which also holds their password. The import links the members
to sample spexare.

## Updating

```shell
git pull
docker compose pull
docker compose up -d --remove-orphans
```

Containers whose image changed are recreated, and containers of services that were removed from `compose.yaml` are
deleted. When an update adds a secret or a variable, compare `.env` with the example file, then run
`bin/init-secrets.sh` again. It doesn't overwrite existing secrets.

Keycloak and its realm are updated with `fgv-infra-deploy`.

## Mail

The `spexregister-api` service sends removal requests from users to `ADMIN_NOTIFICATION_RECIPIENTS`. Staging sends
it to Mailpit, run by `fgv-infra-deploy` as `mailpit` on the shared network. For a real relay, set these in
`.env` and restart `spexregister-api`. Keycloak's own mail settings are in `fgv-infra-deploy`:

| Variable        | Purpose                                                                  |
|-----------------|--------------------------------------------------------------------------|
| `SMTP_HOST`     | SMTP server                                                              |
| `SMTP_PORT`     | Usually `587` with STARTTLS, `465` with implicit TLS, `25` without       |
| `SMTP_AUTH`     | `true` to log in with `SMTP_USER` and the password in `secrets/SMTP_PASSWORD` |
| `SMTP_USER`     | SMTP user                                                                |
| `SMTP_STARTTLS` | `true` to upgrade the connection with STARTTLS                           |
| `SMTP_SSL`      | `true` to connect with implicit TLS                                      |
| `MAIL_FROM`     | Sender address                                                           |

`bin/init-secrets.sh` creates `secrets/SMTP_PASSWORD` empty. Write the password into it without a trailing
newline, e.g. `printf '%s' '<password>' > secrets/SMTP_PASSWORD`.

## Map

The spexare map gets its positions from the addresses, looked up with [Nominatim](https://nominatim.org), by default
OpenStreetMap's free public instance. The API sends each spexare's chosen address (street, postal code, city, country)
there, so it is off unless `API_GEOCODING_ENABLED=true`. Its [usage policy](https://operations.osmfoundation.org/policies/nominatim/)
asks for a contact address, set in `API_GEOCODING_EMAIL`, and at most one request a second, which the API keeps to.

The `geocode-addresses` job runs every hour and looks up at most 300 spexare whose address is new or changed, so the
first runs take a day or so to place everyone. An administrator can start it by hand under *Administration →
Maintenance*. `API_GEOCODING_URL` points it at another Nominatim, such as a self-hosted one. Staging keeps it off,
since its sample addresses are made up.

The map tiles load from `tile.openstreetmap.org` in the browser, under OpenStreetMap's
[tile usage policy](https://operations.osmfoundation.org/policies/tiles/).

## Data and backups

| Location                    | Contents                                   | Backup                                  |
|-----------------------------|--------------------------------------------|-----------------------------------------|
| volume `mysql_data`         | Application database                       | `bin/backup-db.sh`                      |
| `data/api/impex_data`       | Import and export files                    | copy the directory                      |
| `data/api/log_data`         | Application logs                           | not needed                              |
| `data/api/index_data`       | Search index, rebuilt from the database    | not needed                              |

The databases stay in named volumes: copying the files of a running MySQL server doesn't give a consistent
backup. `bin/backup-db.sh` uses `mysqldump --single-transaction` instead, which is consistent without stopping
anything. Run it nightly from the host user's crontab (`crontab -e`):

```
30 2 * * * /home/<user>/spexregister-deploy/bin/backup-db.sh >> /home/<user>/spexregister-deploy/backups/backup.log 2>&1
```

`BACKUP_KEEP_DAYS` sets how many days of dumps to keep (default 14). Copy `backups/` off the host as well, e.g.
with `rclone` or `rsync`; a backup on the same disk doesn't survive losing the disk.

To restore a dump:

```shell
gunzip -c backups/<timestamp>/spexregister-mysql.sql.gz | docker compose exec -T spexregister-mysql \
  sh -c 'MYSQL_PWD=$(cat /run/secrets/MYSQL_ROOT_PASSWORD) mysql -uroot "$MYSQL_DATABASE"'
```

Apart from the app's own files in `data/api/log_data`, every service logs to the console only; read it with
`docker compose logs -f <service>`. Each service keeps at most 5 × 10 MB of console output (`x-logging` in the
compose files), so logs can't fill the disk.

To force a new search index, either run the GraphQL mutation `indexSpexare` or call `POST /api/admin/index/spexare`
as an administrator, or stop `spexregister-api`, empty `data/api/index_data` and start it again; it rebuilds an
empty index on startup.

## Resetting staging data

```shell
docker compose down -v                    # removes the database volume
rm -rf data/api                           # index, logs, import and export files
```

Then repeat *First start*. With `API_IMPORT_SAMPLE_DATA=true` the sample data import also replaces the Keycloak
users. To reset the realm as well, see `fgv-infra-deploy`. The secrets in `secrets/` and the dumps in `backups/`
are kept.

## Memory

Every application shares the host, so the Java processes have memory limits and MySQL is kept small. The API's Java heap
is half of its memory limit and uses the serial garbage collector, which suits small heaps and gives memory back. An
`OutOfMemoryError` ends the process and Docker starts it again, so look for restarts (`docker compose ps`) and raise the
limit if they happen. MySQL runs without the Performance Schema and the binary log (backups use `mysqldump`), which
halves its memory.

| Variable | Default | Purpose |
|---|---|---|
| `API_MEMORY` | `1g` | The API's memory limit |
| `MYSQL_BUFFER_POOL_SIZE` | `128M` | InnoDB's buffer pool; raise it when the database outgrows it |

## Production

Staging and production use the same `compose.yaml`; they differ only in `.env`:

- `.env` copied from `production.env.example`: `DEPLOY_ENV=production`, `API_IMPORT_SAMPLE_DATA=false`,
  `API_SEED_AUDIT_DATA=false` and a real SMTP relay instead of Mailpit (see *Mail*; the values in the example are
  placeholders)
- no sample users: `fgv-infra-deploy`'s `bin/seed-users.sh` refuses to run on production
- `API_SEED_AUDIT_DATA=true` once the migrated data is in place and corrected, followed by
  `docker compose up -d spexregister-api`. That gives every existing row a baseline revision. The app seeds only while the
  change log is empty, so the flag can stay on afterwards
- `bin/backup-db.sh` scheduled in cron, with `backups/` copied to off-host storage
- `API_IMAGE` and `WEB_IMAGE` pinned to release versions, e.g.
  `bloomper/spexregister-server:2.0.0`, instead of `develop`, so that an update happens only when `.env` changes
- no Cloudflare: `COMPOSE_FILE` leaves out `compose.tunnel.yaml`, `secrets/cloudflared.env` stays empty, and there
  is no Cloudflare Access. Production sits behind its own reverse proxy, which terminates TLS and forwards `WEB_HOST`
  to `spexregister-web:3000` and `API_HOST` to `spexregister-api:8080` (the table in section 2)

## Troubleshooting

| Symptom                                           | Cause                                                       |
|---------------------------------------------------|-------------------------------------------------------------|
| `network fgv-<DEPLOY_ENV> declared as external, but could not be found` | `fgv-infra-deploy` isn't running, or uses another `DEPLOY_ENV` |
| Login ends with "Invalid parameter: redirect_uri" | `SPEXREGISTER_WEB_HOST` in `fgv-infra-deploy` doesn't match `WEB_HOST` |
| Login fails with `invalid_client` in the web's log | `secrets/KEYCLOAK_CLIENT_SECRET` differs from the realm; run `fgv-infra-deploy/bin/configure-keycloak.sh` |

## Image tags

CI in each source repo publishes its image with these tags:

| Trigger              | Tags                                   |
|----------------------|----------------------------------------|
| push to `develop`    | `develop`, `sha-<commit>`              |
| push of tag `vX.Y.Z` | `X.Y.Z`, `latest`, `sha-<commit>`      |

To release, set the version in that repo (`build.gradle` in `spexregister-server`, `package.json` in
`spexregister-web`) to `X.Y.Z`, merge to `main`, then tag and push:

```shell
git tag vX.Y.Z && git push origin vX.Y.Z
```

The build fails if the tag doesn't match the version or if `X.Y.Z` is already on Docker Hub, so release tags
are never overwritten.

[1]: https://github.com/bloomper/fgv-infra-deploy
