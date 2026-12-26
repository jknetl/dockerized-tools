# CouchDB (Obsidian Self-hosted LiveSync)

Single-node Apache CouchDB 3.x configured as the backend for **Obsidian Self-hosted LiveSync**.

- **Endpoint:** `https://couchdb.knetl.net`
- **Web UI (Fauxton):** `https://couchdb.knetl.net/_utils/`

## Architecture

- **Container:** `couchdb` (`couchdb:3.5.4`) on the shared external `ingress` network.
- **No published host ports:** CouchDB is reachable only via `http://couchdb:5984` over `ingress` (through `nginx-proxy-manager`). Verify with `ss -ltnp | grep 5984` returning nothing.
- **Read-only config:** `./local.ini` is bind-mounted read-only at `/opt/couchdb/etc/local.d/10-livesync.ini:ro` (before `docker.ini` so CouchDB hashes `[admins]` and writes runtime state to `docker.ini` without mutating the git-tracked file).
- **Hardening & limits:** runs as non-root `5984:5984` with `no-new-privileges:true`, `NET_RAW` dropped, `mem_limit: 1g`, `cpus: 1.0`, healthcheck on `/_up`.

## Storage

Persistent database files live at `STORAGE_DIR=/home/docker/couchdb` (mounted to `/opt/couchdb/data`).
The official `couchdb` image runs as UID/GID `5984`, so the host directory must be owned by `5984:5984`.

## Installation

1. Create the persistent data directory (owned by CouchDB's UID/GID `5984`):
   ```sh
   sudo mkdir -p /home/docker/couchdb
   sudo chown -R 5984:5984 /home/docker/couchdb
   ```
2. Create the gitignored `.env.secrets` file with a strong password (`chmod 600`):
   ```sh
   (
     umask 077
     PASS="$(openssl rand -base64 32 | tr -d '/+=' | head -c 32)"
     printf 'COUCHDB_PASSWORD=%s\n' "$PASS" > .env.secrets
   )
   ```
3. Validate and start the stack:
   ```sh
   docker compose config
   docker compose pull && docker compose up -d
   docker compose ps
   ```
4. Verify no host port is published and check reachability over the `ingress` network:
   - Host port check (expect no output):
     ```sh
     ss -ltnp | grep 5984
     ```
   - Unauthenticated check over `ingress` (expect `HTTP/1.1 401 Unauthorized` because `require_valid_user = true`):
     ```sh
     docker run --rm --network ingress curlimages/curl -i -s \
       http://couchdb:5984/_up | head -n 1
     ```
   - Authenticated check inside the container (expect `{"seeds":{},"status":"ok"}`):
     ```sh
     docker compose exec couchdb sh -c '
       curl -fsS -u "$COUCHDB_USER:$COUCHDB_PASSWORD" \
         http://127.0.0.1:5984/_up
       echo
     '
     ```
5. Initialize CouchDB system databases (runs inside the container so credentials stay out of host shell history; `412 file_exists` is harmless on re-runs):
   ```sh
   docker compose exec couchdb sh -c '
     for db in _users _replicator _global_changes; do
       curl -s -X PUT -u "$COUCHDB_USER:$COUCHDB_PASSWORD" \
         "http://127.0.0.1:5984/$db"
       echo
     done
   '
   ```
6. Verify unauthenticated access is rejected (`401 Unauthorized`) over `ingress`:
   ```sh
   docker run --rm --network ingress curlimages/curl -i -s \
     http://couchdb:5984/_users | head -n 1
   ```
7. Create your vault database(s) and least-privilege user in the [Vault databases & least-privilege users](#vault-databases--least-privilege-users) section below.

## Vault databases & least-privilege users

CouchDB 3.x defaults every newly created database to `admin_only` (`{"members":{"roles":["_admin"]},"admins":{"roles":["_admin"]}}`), so each non-admin user can be granted access exclusively to the database(s) you assign without being able to read or write any other databases.

**Run the commands below from `avo/couchdb/`** (`cd avo/couchdb`; compatible with both zsh and bash). Each step prompts for the database name(s) and username—if you run them in the same shell session, later steps default to the values you entered earlier.

### 1. Create database(s)

Creates one or more databases (`412 file_exists` is harmless on re-runs; database names must be lowercase letters, digits, or `_$()+-/`):

```sh
printf "Database name(s), space-separated (e.g. obsidian-main): "
read -r DB_NAMES
if [ -n "$DB_NAMES" ]; then
  docker compose exec -e DB_NAMES="$DB_NAMES" couchdb sh -c '
    for db in $DB_NAMES; do
      curl -s -X PUT -u "$COUCHDB_USER:$COUCHDB_PASSWORD" \
        "http://127.0.0.1:5984/$db"
      echo
    done
  '
else
  echo "Aborted: empty database name"
fi
```

### 2. Create a user in `_users`

Prompts silently for the password so it stays out of shell history (use an alphanumeric password, e.g. from `openssl rand -base64 32 | tr -d '/+=' | head -c 32`, and save it in your password manager):

```sh
printf "CouchDB username (e.g. obsidian-main-vault): "
read -r DB_USER
printf "Password for CouchDB user '%s': " "$DB_USER"
stty -echo; read -r DB_PASS; stty echo; echo
if [ -n "$DB_USER" ] && [ -n "$DB_PASS" ]; then
  printf '{"name":"%s","password":"%s","roles":[],"type":"user"}' \
    "$DB_USER" "$DB_PASS" | \
    docker compose exec -T -e DB_USER="$DB_USER" couchdb sh -c '
      curl -fsS -X PUT -u "$COUCHDB_USER:$COUCHDB_PASSWORD" \
        -H "Content-Type: application/json" \
        --data-binary @- \
        "http://127.0.0.1:5984/_users/org.couchdb.user:$DB_USER"
      echo
    '
else
  echo "Aborted: username and password are required"
fi
unset DB_PASS
```

*(CouchDB automatically hashes the password on save.)*

### 3. Grant user access to database(s)

Sets `_security` on each listed database so only the chosen user (and server `_admin`s) can access it:

```sh
printf "CouchDB username [%s]: " "${DB_USER:-}"
read -r INPUT_USER
DB_USER="${INPUT_USER:-$DB_USER}"

printf "Database name(s), space-separated [%s]: " "${DB_NAMES:-}"
read -r INPUT_DBS
DB_NAMES="${INPUT_DBS:-$DB_NAMES}"

if [ -n "$DB_USER" ] && [ -n "$DB_NAMES" ]; then
  docker compose exec \
    -e DB_USER="$DB_USER" -e DB_NAMES="$DB_NAMES" couchdb sh -c '
    ADMINS="\"admins\":{\"names\":[],\"roles\":[\"_admin\"]}"
    MEMBERS="\"members\":{\"names\":[\"$DB_USER\"],"
    MEMBERS="$MEMBERS\"roles\":[\"_admin\"]}"
    for db in $DB_NAMES; do
      curl -fsS -X PUT -u "$COUCHDB_USER:$COUCHDB_PASSWORD" \
        -H "Content-Type: application/json" \
        -d "{$ADMINS,$MEMBERS}" \
        "http://127.0.0.1:5984/$db/_security"
      echo
    done
  '
else
  echo "Aborted: username and database name(s) are required"
fi
```

*(Note: this replaces `members.names` on each listed database. To grant multiple users access to the same database, either add them in Fauxton at `https://couchdb.knetl.net/_utils/` under **Database → Permissions → Members → Users**, or include all usernames in the `members.names` JSON array.)*

### 4. Verify isolation

```sh
printf "CouchDB username [%s]: " "${DB_USER:-}"
read -r INPUT_USER
DB_USER="${INPUT_USER:-$DB_USER}"

DEFAULT_DB="${DB_NAMES%% *}"
printf "Database name to test [%s]: " "$DEFAULT_DB"
read -r INPUT_DB
DB_NAME="${INPUT_DB:-$DEFAULT_DB}"

printf "Password for '%s': " "$DB_USER"
stty -echo; read -r DB_PASS; stty echo; echo

if [ -n "$DB_USER" ] && [ -n "$DB_NAME" ] && [ -n "$DB_PASS" ]; then
  echo "Target DB (expect 200 OK with db_name):"
  curl -s -u "$DB_USER:$DB_PASS" \
    "https://couchdb.knetl.net/$DB_NAME"
  echo

  echo "Other DB (expect HTTP/2 401):"
  curl -i -s -u "$DB_USER:$DB_PASS" \
    "https://couchdb.knetl.net/_global_changes" | head -n 1

  echo "Server config (expect HTTP/2 401):"
  curl -i -s -u "$DB_USER:$DB_PASS" \
    "https://couchdb.knetl.net/_node/_local/_config" | head -n 1
else
  echo "Aborted: username, database name, and password are required"
fi
unset DB_PASS
```

### 5. Delete a user (if needed)

```sh
printf "CouchDB username to delete: "
read -r USER_TO_DELETE
if [ -n "$USER_TO_DELETE" ]; then
  docker compose exec \
    -e USER_TO_DELETE="$USER_TO_DELETE" couchdb sh -c '
    BASE="http://127.0.0.1:5984/_users/org.couchdb.user"
    URL="$BASE:$USER_TO_DELETE"
    REV=$(curl -fsSI -u "$COUCHDB_USER:$COUCHDB_PASSWORD" "$URL" | \
      awk -F\" "/^[Ee][Tt]ag:/ {print \$2}")
    curl -fsS -X DELETE -u "$COUCHDB_USER:$COUCHDB_PASSWORD" \
      "$URL?rev=$REV"
    echo
  '
else
  echo "Aborted: empty username"
fi
```

> **Note for LiveSync setup:** Use your dedicated database user (not `admin`) in Obsidian Self-hosted LiveSync. LiveSync's optional server-config **Check / Fix** button requires server admin, so skip **Fix** (server config is already managed read-only via `local.ini`). If a future LiveSync feature ever requires `_design/*` doc writes, you can add the username to `admins.names` on `<database>/_security` — that grants database-only admin on that single DB and still grants no cross-DB or server-admin access.

## Rotating the admin password

`docker compose restart` is **not** enough because it neither reloads `.env.secrets` nor resets `/opt/couchdb/etc/local.d/docker.ini`. Recreate the container instead (data in `/home/docker/couchdb` is preserved):

```sh
(
  umask 077
  PASS="$(openssl rand -base64 32 | tr -d '/+=' | head -c 32)"
  printf 'COUCHDB_PASSWORD=%s\n' "$PASS" > .env.secrets
)
docker compose up -d --force-recreate
docker compose ps
```

## Reverse proxy (nginx-proxy-manager)

Add a Proxy Host at `http://192.168.2.9:81`:
- **Domain:** `couchdb.knetl.net`
- **Scheme / Forward Hostname / Forward Port:** `http` / `couchdb` / `5984`
- **Websockets Support:** Enabled
- **Block Common Exploits:** Disabled (LiveSync document IDs can contain special characters that trigger 403s)
- **SSL:** Let's Encrypt certificate, **Force SSL**, **HTTP/2 Support**, **HSTS**
- **Advanced** (required for LiveSync long-polling `_changes` feed and large attachments; do **not** add duplicate CORS headers in NPM since CouchDB sends exact CORS headers via `local.ini`):
  ```nginx
  client_max_body_size 100M;
  proxy_buffering off;
  proxy_request_buffering off;
  proxy_read_timeout 300s;
  proxy_send_timeout 300s;
  ```

## Backups

Persistent CouchDB data lives under `/home/docker/couchdb`. Ad-hoc snapshots should be stored outside this repository (though `avo/couchdb/couchdb_data_backup_*` is gitignored).

Example cold snapshot (stops CouchDB briefly for a consistent copy):
```sh
docker compose stop couchdb
sudo tar -czf \
  "/home/docker/storage/couchdb_backup_$(date +%Y%m%d).tar.gz" \
  -C /home/docker couchdb
docker compose start couchdb
```

## Upgrade

1. Bump the pinned `couchdb` image tag in `avo/couchdb/compose.yaml` (never use `latest`) and commit to `dockerized-tools`.
2. Pull the repo on `avo` and apply:
   ```sh
   cd avo/couchdb
   docker compose pull && docker compose up -d
   docker compose ps
   ```
