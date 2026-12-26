# Plan: Replace Nginx Proxy Manager with Pangolin (with Tunneling)

## 1. Locked-In Architecture Decisions

- **Topology:** **All-in-one on `avo` (`192.168.2.9`)** — Pangolin + Gerbil + Traefik on `avo`, no VPS. Router forwards `80/tcp`, `443/tcp`, `51820/udp`, and `21820/udp` to `192.168.2.9`.
- **Plain Reverse Proxy:** Local Site on `avo` talking to existing stacks over the external `ingress` Docker network (direct drop-in replacement for NPM; LAN traffic stays local).
- **Non-Public / Tunnel Features to Enable:**
  - **Badger SSO** — auth-gated HTTPS subdomains (login / 2FA / PIN / IP rules) for browser-accessible internal web apps.
  - **Olm / Pangolin Client VPN (Private Resources)** — encrypted WireGuard access to private services with no public HTTP endpoint.
  - *(Deferred / Optional)* **`Newt` site-to-site tunnels** — not needed now; can be added later without changing the core stack.
- **TLS Certificates (`HTTP-01`):** Use Let's Encrypt **`HTTP-01`** challenge on port `80/tcp` (already forwarded to `192.168.2.9`), keeping Pangolin completely unblocked with existing `web4u.cz` DNS. *(Optional / independent)* Switch Traefik to Cloudflare `DNS-01` later per [cloudflare-dns-tls-migration.md](cloudflare-dns-tls-migration.md) if wildcard (`*.knetl.net`) or private/LAN-only TLS certificates are needed.

---

## 2. Target Repository Layout (Following `CLAUDE.md`)

```text
avo/pangolin/
├── compose.yaml              # pangolin + gerbil + traefik (network_mode: service:gerbil)
├── .env                      # committed: STORAGE_DIR=/home/docker/pangolin, pinned image tags
├── config/
│   ├── config.yml.example    # committed template for Pangolin config (domain, email, flags)
│   ├── traefik_config.yml    # Traefik static config (entrypoints 80/443, Badger plugin, HTTP-01 ACME)
│   └── dynamic_config.yml    # Traefik dynamic config (TLS defaults, Pangolin dashboard router)
└── README.md                 # host dir setup, router ports, cutover & rollback steps
```

Key conventions preserved from [CLAUDE.md](../CLAUDE.md):
- Explicit pinned image versions in `.env` (no `:latest`).
- Persistent state bind-mounted under `/home/docker/pangolin` via `$STORAGE_DIR`.
- Gerbil/Traefik binds `192.168.2.9:80`, `192.168.2.9:443`, `192.168.2.9:51820/udp`, `192.168.2.9:21820/udp`.
- Connected to the existing external `ingress` Docker network so Traefik reaches `nextcloud`, `immich_server`, `gitea`, `wordpress-penta`, etc. by container/service name with no published host ports.

---

## 3. Execution Steps

### Phase 1 — Audit NPM & Prepare DNS Record
1. Export or document every Proxy Host, Stream, Access List, and SSL cert currently configured in `avo/nginx-proxy-manager`.
2. Note any **Advanced** custom Nginx snippets (especially for `nextcloud`, `immich`, `gitea`, `wordpress-penta`) so equivalent Traefik middlewares or headers are prepared before cutover.
3. Add a `pangolin.knetl.net` `A`/`AAAA` record at `web4u.cz` (or Cloudflare if already migrated) pointing to your public IP (and LAN split-DNS if you use one).

### Phase 2 — Build `avo/pangolin/` Stack (No Downtime Yet)
1. Create `avo/pangolin/` with `compose.yaml`, `.env`, `config/`, and `README.md`.
2. Prepare `/home/docker/pangolin` on `avo` and populate the gitignored `config/config.yml` from `config/config.yml.example`.
3. Validate with `docker compose config` and pull images (`docker compose pull`) while NPM is still running.
4. Forward `51820/udp` and `21820/udp` on the router to `192.168.2.9` (ports `80/tcp` and `443/tcp` are already forwarded to `192.168.2.9` for NPM).

### Phase 3 — Cutover from NPM to Pangolin
1. Stop NPM: `cd avo/nginx-proxy-manager && docker compose down` (leave `/home/docker/nginx-proxy-manager` intact for instant rollback).
2. Start Pangolin: `cd avo/pangolin && docker compose up -d` and verify healthy startup (`docker compose logs -f`).
3. Complete initial admin setup at `https://pangolin.knetl.net`.
4. Create the **Local Site** for `avo`.
5. Recreate each existing NPM proxy host as a **Public Resource** targeting the container on `ingress`:
   - Leave Pangolin SSO **disabled** for apps with native auth / mobile apps (`nextcloud`, `immich`, `gitea`, `wordpress-penta`).
   - Apply any needed Traefik middlewares (headers, body size limits, redirects).

### Phase 4 — Enable Badger SSO & Olm VPN Private Resources
- **Private Resources (`Olm`):** Create a Private Resource for your non-public service (no public DNS/HTTP route), install the Pangolin/Olm client on your laptop/phone, and verify encrypted access.
- **Badger SSO:** Enable Pangolin authentication (SSO + 2FA / PIN / IP rules) on any browser-accessible web UI you want gated behind login.
- *(Optional later)* **`Newt`:** Can be added anytime in the future if you want to pull in a second remote host/network.
- *(Optional later)* **Cloudflare `DNS-01` TLS:** Independent of this migration — follow [cloudflare-dns-tls-migration.md](cloudflare-dns-tls-migration.md) anytime to switch Traefik from `HTTP-01` to Cloudflare `DNS-01` (enables `*.knetl.net` wildcards and private/LAN-only certs).

### Phase 5 — Verification & Rollback Plan
- **Verify:**
  - TLS certificates issued and valid for all domains.
  - WebSockets working (Immich, Portainer, etc.).
  - Nextcloud web UI, sync client, CalDAV/CardDAV, and large file uploads.
  - Immich web + mobile app uploads.
  - Gitea web UI + SSH (`2222`).
  - Private tunneled service reachable *only* via tunnel/auth and unreachable publicly.
- **Instant Rollback (if anything blocks cutover):**
  ```bash
  cd avo/pangolin && docker compose down
  cd ../nginx-proxy-manager && docker compose up -d
  ```

### Phase 6 — Cleanup (After Soak Period)
1. Update [CLAUDE.md](../CLAUDE.md) to reflect `avo/pangolin` replacing `avo/nginx-proxy-manager`.
2. Archive or remove `avo/nginx-proxy-manager` once Pangolin has run cleanly for a week or two.
