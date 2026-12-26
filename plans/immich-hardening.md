# Plan: Harden Public Immich Deployment

## 1. Current Baseline & Goal

The existing Immich stack (`avo/immich/`) already has a solid container baseline:
- No published host ports (only reachable via reverse proxy).
- `backend` network is `internal: true` (Postgres + Valkey isolated from egress).
- All containers run non-root (`IMMICH_UID:IMMICH_GID`) with `no-new-privileges:true` and `NET_RAW` dropped.
- DB password passed via Docker secret (`db_password.secrets`, mode `0600`, gitignored).
- Pinned versions/digests and CPU/memory limits on all services.

**Goal:** Close the remaining internet-facing, lateral-movement, container-isolation, and backup/auth gaps for `photos.knetl.net` while preserving repository conventions from [CLAUDE.md](../CLAUDE.md) and keeping the stack cleanly compatible with the planned Pangolin/Traefik migration in [pangolin-migration.md](pangolin-migration.md).

---

## 2. Target Security Posture

| Layer | Current | Target |
|---|---|---|
| **Authentication** | Password-only local accounts | OIDC with MFA/Passkeys (or private via Olm VPN + read-only public share proxy); password login disabled; separate admin vs. daily user |
| **Edge / Reverse Proxy** | NPM with Force SSL + HSTS, no rate limit, buffered uploads (`50000M`) | Rate-limited `/api/auth/login` + Fail2ban/CrowdSec, `proxy_request_buffering off`, security headers, `IMMICH_TRUSTED_PROXIES` pinned |
| **Network Segmentation** | Shared flat `ingress` with WordPress/Nextcloud/Gitea/CouchDB; ML on egress-capable `default` | Dedicated `immich_proxy` network (NPM/Traefik ↔ `immich_server` only); `ml` network `internal: true` after model download |
| **Container Isolation** | `cap_drop: [NET_RAW]`, writable rootfs, no `pids_limit`, no log rotation, full `/dev/dri` | `cap_drop: [ALL]`, `read_only: true` + bounded `tmpfs`, `pids_limit`, JSON log rotation, `/dev/dri/renderD128` + `render` group only |
| **Identity & Secrets** | Shared UID `1000:1000` (same as host user & Gitea); unauthenticated Valkey; `.env` loaded into ML | Dedicated UID/GID (`10001:10001`); Valkey password via Docker secret (`redis_password.secrets`); minimal env on ML |
| **Backups** | DB dumps inside RW `/data/backups` | Pull-based / append-only off-host backups immune to `immich_server` compromise |

---

## 3. Execution Phases

### Phase 1 — Reverse Proxy & Edge Protections (Zero Downtime, Immediate Impact)

Apply these in Nginx Proxy Manager (and mirror them into Traefik middlewares if/when executing [pangolin-migration.md](pangolin-migration.md)):

1. **Fix upload buffering DoS & add security headers** in the `photos.knetl.net` Proxy Host → **Advanced** tab:
   ```nginx
   # Stream large uploads instead of buffering up to 50 GB onto NPM's disk
   client_max_body_size 50000M;
   proxy_request_buffering off;
   proxy_read_timeout 600s;
   proxy_send_timeout 600s;
   send_timeout 600s;

   # Security headers (keep Force SSL + HSTS enabled in the SSL tab)
   add_header X-Content-Type-Options "nosniff" always;
   add_header X-Frame-Options "SAMEORIGIN" always;
   add_header Referrer-Policy "strict-origin-when-cross-origin" always;
   add_header Permissions-Policy "geolocation=(), microphone=(), camera=()" always;
   ```
   *(Do not add `proxy_cookie_path` flags — Immich manages its own cookie attributes and duplicate flags break login.)*

2. **Rate-limit login attempts** by defining an Nginx `limit_req_zone` (e.g., in NPM's `/data/nginx/custom/http_top.conf`):
   ```nginx
   limit_req_zone $binary_remote_addr zone=immich_login:10m rate=5r/m;
   ```
   And applying it in the Proxy Host → **Custom Locations** (or Advanced) for `/api/auth/login`:
   ```nginx
   location = /api/auth/login {
       limit_req zone=immich_login burst=5 nodelay;
       limit_req_status 429;
       include conf.d/include/proxy.conf;
       proxy_pass http://immich_server:2283;
   }
   ```

3. **Enable brute-force banning on the host (`avo`)** with **Fail2ban** or **CrowdSec** watching `/home/docker/nginx-proxy-manager/data/logs/proxy-host-*_access.log`:
   - Match `POST /api/auth/login` returning `400`/`401` (e.g., `maxretry = 5`, `findtime = 10m`, `bantime = 1h`).
   - Optionally also watch `/api/shared-links` for brute-forcing of password-protected share links.

4. **Verify NPM admin port `81` is never exposed externally:**
   - Confirm router forwards only `80/tcp` and `443/tcp` to `192.168.2.9` (never `81`).
   - Restrict `81/tcp` on `avo`'s host firewall (UFW/nftables) to LAN/admin IPs only.

5. **Pin `IMMICH_TRUSTED_PROXIES`** in `avo/immich/.env`:
   - Find the proxy network subnet:
     ```bash
     docker network inspect immich_proxy --format '{{range .IPAM.Config}}{{.Subnet}}{{end}}'
     ```
     *(Use `ingress` temporarily until Phase 2 creates `immich_proxy`.)*
   - Add to `avo/immich/.env`:
     ```env
     IMMICH_TRUSTED_PROXIES=<proxy_network_subnet>
     ```

---

### Phase 2 — Network Segmentation (Eliminate Lateral Movement & Egress)

Prevent a compromise of WordPress or another `ingress` app from reaching `immich_server:2283` directly, and cut unnecessary outbound egress from ML.

1. **Create a dedicated proxy network for Immich:**
   ```bash
   docker network create immich_proxy
   ```
   - Attach `nginx-proxy-manager` in `avo/nginx-proxy-manager/docker-compose.yml` to both `ingress` (for remaining stacks) and `immich_proxy` (external).
   - Switch `immich-server` in `avo/immich/compose.yaml` from `ingress` to `immich_proxy`.
   - *(Optional long-term: apply the same per-stack proxy network pattern to `wordpress-penta`, `nextcloud`, `gitea`, and `couchdb`.)*

2. **Isolate `immich-machine-learning` on an `internal: true` network:**
   - Once the desired CLIP / facial-recognition models are cached in `/home/docker/immich/model-cache`, replace the egress-capable `default` network with:
     ```yaml
     networks:
       ml:
         internal: true
       backend:
         internal: true
       immich_proxy:
         name: immich_proxy
         external: true
     ```
   - Connect `immich-machine-learning` only to `ml`, and `immich-server` to `backend`, `ml`, and `immich_proxy`.
   - When changing ML models later, temporarily remove `internal: true` on `ml` (or attach an egress network) while models download, then restore it.
   - *(Optional: if `immich-server` does not need outbound internet for OIDC/SMTP/version checks, `immich_proxy` itself can also be created with `--internal` so `immich_server` has zero direct internet egress.)*

---

### Phase 3 — Container, Secrets & UID Hardening (`avo/immich/`)

Update `avo/immich/compose.yaml`, `avo/immich/.env`, and add `avo/immich/redis_password.secrets` (+ `.example`).

1. **Create a dedicated Redis (Valkey) secret** following repo conventions:
   - Add `avo/immich/redis_password.secrets.example` (committed placeholder).
   - Generate `avo/immich/redis_password.secrets` (gitignored by `**/*.secrets`):
     ```bash
     (umask 077; openssl rand -hex 32 | tr -d '\n' > avo/immich/redis_password.secrets)
     ```

2. **Migrate from shared UID `1000:1000` to a dedicated UID/GID (e.g., `10001:10001`):**
   - Stop the stack before changing ownership:
     ```bash
     cd avo/immich && docker compose down
     ```
   - Update `IMMICH_UID=10001` and `IMMICH_GID=10001` in `avo/immich/.env`.
   - Re-own host storage and secret files:
     ```bash
     sudo chown -R 10001:10001 /home/docker/immich
     sudo chmod 750 /home/docker/immich
     sudo chown 10001:10001 avo/immich/db_password.secrets avo/immich/redis_password.secrets
     sudo chmod 600 avo/immich/db_password.secrets avo/immich/redis_password.secrets
     ```
   - *(Note: if your local user needs to read/edit the `.secrets` files without `sudo`, keep ownership `jknetl:10001` with `chmod 640` instead of `10001:10001` `0600`.)*

3. **Harden `avo/immich/compose.yaml`:**
   - Upgrade `x-hardening`:
     - `cap_drop: [ALL]` (replaces `NET_RAW`).
     - `read_only: true`.
     - `pids_limit: 256` (override to `100` on `redis` and `database`).
     - `logging` with `max-size: "10m"` and `max-file: "3"`.
   - Add bounded `tmpfs` mounts:
     - `immich-server`: `/tmp:rw,noexec,nosuid,size=512m` (add `IMMICH_REVERSE_GEOCODING_DUMP_DIRECTORY=/tmp` if needed).
     - `immich-machine-learning`: `/tmp:rw,noexec,nosuid,size=512m`.
     - `redis`: `/tmp:rw,noexec,nosuid,size=64m`.
     - `database`: `/tmp:rw,noexec,nosuid,size=128m` and `/var/run/postgresql:rw,noexec,nosuid,size=16m`.
   - Narrow QuickSync device mapping on `immich-server`:
     - Change `devices: [/dev/dri:/dev/dri]` → `devices: [/dev/dri/renderD128:/dev/dri/renderD128]`.
     - Remove group `"44"` (`video`), keeping only `"106"` (`render`).
   - Authenticate Valkey (`redis`) using the Docker secret:
     - Mount `redis_password` secret into both `redis` and `immich-server`.
     - Pass `REDIS_PASSWORD_FILE=/run/secrets/redis_password` to `immich-server`.
     - Start `redis` with:
       ```yaml
       command:
         - sh
         - -c
         - 'exec valkey-server --requirepass "$$(cat /run/secrets/redis_password)"'
       healthcheck:
         test: ["CMD-SHELL", 'REDISCLI_AUTH="$$(cat /run/secrets/redis_password)" valkey-cli ping | grep -q PONG || exit 1']
       ```
   - Reduce env exposure on `immich-machine-learning`:
     - Replace `env_file: [.env]` with only `environment: [TZ=${TZ}]`.
   - Update `depends_on` on `immich-server` to wait on `condition: service_healthy` for `redis` and `database`.

4. **Validate and start:**
   ```bash
   cd avo/immich
   docker compose config
   docker compose up -d
   docker compose ps
   docker compose logs --tail=100
   ```

---

### Phase 4 — Authentication & Application Hardening

1. **Choose the long-term auth/exposure model:**
   - **Option A (Recommended if keeping `photos.knetl.net` public):** Deploy a lightweight OIDC provider with Passkeys/MFA (e.g., **Pocket ID** or **Authelia**), configure OAuth/OIDC in Immich (`Administration → Settings → OAuth Authentication`), verify both Web and Mobile app login, then **disable Password Login**.
   - **Option B (Minimum attack surface, pairs with [pangolin-migration.md](pangolin-migration.md)):** Move `photos.knetl.net` behind **Olm WireGuard VPN** (no public login endpoint) and, if anonymous album sharing is needed, deploy a read-only `immich-public-proxy` on a separate hostname (e.g., `share.knetl.net`).
2. **Separate Admin vs. Daily User:** Create a dedicated admin account used only for settings/maintenance; use a regular non-admin account for daily web and mobile syncing.
3. **Audit Immich Admin Settings:**
   - Set per-user storage quotas.
   - Require passwords and expiration dates on public share links; disable public uploads on share links unless explicitly required.
   - Audit existing API keys and restrict each to the minimum required scopes.
   - Subscribe to Immich GitHub releases/security advisories so security patches are applied promptly.

---

### Phase 5 — Ransomware-Resistant Backups

Because Immich writes DB dumps to `/home/docker/immich/library/backups` and `immich_server` mounts `/home/docker/immich/library` **read-write**, a compromised `immich_server` container can delete or encrypt both originals and DB dumps.

1. Set up **pull-based or append-only off-host backups** (e.g., Restic/Borg with append-only remote repo, or ZFS/Btrfs read-only snapshots replicated off `avo`) covering `/home/docker/immich/library`.
2. Ensure the Immich UID (`10001`) has **no access** to the backup credentials or destination.
3. Periodically test a restore of a DB dump from `library/backups` into a scratch container.

---

### Phase 6 — Documentation & Repo Hygiene

1. Update [avo/immich/README.md](../avo/immich/README.md) with:
   - The new `immich_proxy` + `ml` networks, UID `10001`, `redis_password.secrets`, and updated NPM snippet (`proxy_request_buffering off`, security headers, rate limiting).
   - Updated checklists reflecting OIDC/Fail2ban and off-host backups.
2. Update [CLAUDE.md](../CLAUDE.md) if moving away from the single shared `ingress` network.
3. If this repository is (or may become) public, audit git history to ensure no `*.secrets` files were ever committed and consider redacting real domain names from `README.md`.

---

## 4. Verification Checklist

- [ ] `docker compose ps` shows all 4 containers `healthy` with `read_only: true`, `cap_drop: [ALL]`, and UID `10001:10001`.
- [ ] `ss -ltnp | grep -E '2283|3003|5432|6379'` on `avo` returns nothing.
- [ ] Intel QuickSync video transcoding succeeds using `/dev/dri/renderD128` alone (test by re-transcoding a short video and inspecting `immich_server` logs).
- [ ] Face recognition / smart search still works with `ml` set to `internal: true`.
- [ ] Unauthenticated `valkey-cli ping` fails (`NOAUTH`), while `immich_server` connects cleanly.
- [ ] From another container on `ingress` (e.g., `wordpress-penta`), `immich_server:2283` is **unreachable**.
- [ ] `curl -I https://photos.knetl.net` returns HSTS, `X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, and `Permissions-Policy`.
- [ ] Rapid failed `POST /api/auth/login` requests trigger HTTP `429` (Nginx rate limit) and Fail2ban/CrowdSec ban; Immich logs show the real client IP (not Docker gateway IP).
- [ ] Large video upload from the mobile app succeeds with `proxy_request_buffering off;` and does not spike NPM disk usage.
- [ ] OIDC + MFA/Passkey login works on Web + Mobile, and native password login is disabled (or Immich is reachable only over VPN).

---

## 5. Rollback Plan

- **Phase 1 (NPM):** Remove the added lines from the Proxy Host Advanced tab / Custom Locations and reload NPM.
- **Phase 2 (Networks):** Re-add `ingress` to `immich-server` and remove `internal: true` from `ml` in `avo/immich/compose.yaml`, then run `docker compose up -d`.
- **Phase 3 (Compose / UID):**
  - If `read_only: true`, `cap_drop: [ALL]`, or `/dev/dri/renderD128` breaks a specific service, revert only that directive via `git checkout avo/immich/compose.yaml` and `docker compose up -d`.
  - If UID migration causes permission errors, stop the stack (`docker compose down`), restore `IMMICH_UID=1000` / `IMMICH_GID=1000`, and run `sudo chown -R 1000:1000 /home/docker/immich avo/immich/db_password.secrets`.
