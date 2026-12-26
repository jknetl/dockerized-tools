# Plan: Migrate `knetl.net` DNS & ACME `DNS-01` TLS Certificates from `web4u.cz` to Cloudflare

## 1. Decision & Suitability Check

- **Decision:** Keep domain registration of `knetl.net` at `web4u.cz`, delegate authoritative DNS to **Cloudflare (Free plan, DNS-only)**, and use a scoped Cloudflare API token for automated Let's Encrypt **`DNS-01`** TLS certificates.
- **Independence:** This migration is **optional and independent** of [pangolin-migration.md](pangolin-migration.md) (which uses `HTTP-01` and is not blocked by DNS migration). You can run it before or after moving to Pangolin.
- **Why Cloudflare Free Fits Your Use Case:**
  - **1 domain (`knetl.net`), up to ~20 subdomains:** Cloudflare's Free plan allows **200 DNS records per zone** (plenty of headroom for 20+ subdomains plus `MX`/`TXT`/`SPF`/`DKIM`/`DMARC`/`CAA` records).
  - **Low request count (few users):** Authoritative DNS queries on the Free plan are **unlimited** at **$0/month** (no credit card required).
  - **DNS-only (grey cloud) mode:** All `A`/`AAAA`/`CNAME` records stay **DNS-only** (not proxied through Cloudflare CDN). This preserves:
    - Direct end-to-end Let's Encrypt TLS terminated on `avo`.
    - No 100 MB Cloudflare Free proxy upload cap (important for Nextcloud and Immich uploads).
    - Non-HTTP protocols working directly (Gitea SSH `2222`, WireGuard UDP `51820`/`21820` for Pangolin).
  - **First-class ACME `DNS-01` support:** Natively supported by both Nginx Proxy Manager (Certbot `dns-cloudflare`) and Traefik/Pangolin (`lego` `cloudflare`), enabling automated wildcard certs (`*.knetl.net`) and valid TLS for LAN-only / private hostnames without needing public port 80 for ACME.
- **No Registrar Transfer:** Keeping registration at `web4u.cz` avoids transfer fees, EPP auth codes, and the 60-day transfer lock.

---

## 2. Execution Steps

### Phase 1 — Audit `web4u.cz` DNS & Check Preconditions (Zero Downtime)
1. **Export/document every DNS record** currently configured in `web4u.cz` (*Klientská sekce -> Správa domén -> `knetl.net` -> Administrace -> DNS*):
   - Record all `A`, `AAAA`, `CNAME`, `MX`, `TXT` (including SPF, DKIM, DMARC, domain verifications), `SRV`, and `CAA` entries along with their TTLs.
   - Take a full screenshot or copy the raw table as a backup.
2. **Check DNSSEC status** before touching nameservers:
   ```bash
   dig +short DS knetl.net
   ```
   - **Critical:** If any `DS` record is returned (DNSSEC is enabled), disable DNSSEC for `knetl.net` in `web4u.cz` first and wait until `dig +short DS knetl.net` returns empty (up to 24 hours). Switching nameservers while an old `DS` record is published causes `SERVFAIL` resolution failures.
3. **Check for Dynamic DNS (DDNS):**
   - Note whether your router or a script on `avo` currently updates your public IP at `web4u.cz`. If so, plan to switch that updater to the Cloudflare API right after cutover.
4. *(Optional)* Lower DNS record TTLs at `web4u.cz` (e.g., to `300` seconds) a day ahead if you want faster cache turnover during cutover.

### Phase 2 — Configure `knetl.net` Zone in Cloudflare (Still Zero Downtime)
1. Create or log into your Cloudflare account and add `knetl.net` on the **Free** plan.
2. **Audit and import all DNS records manually** against your Phase 1 export:
   - Do **not** rely solely on Cloudflare's automatic DNS scan — it frequently misses uncommon subdomains and `TXT`/DKIM selectors.
   - Verify every single `A`, `AAAA`, `CNAME`, `MX`, `TXT`, `SRV`, and `CAA` record matches `web4u.cz` 1:1.
3. **Set Proxy status to `DNS only` (grey cloud)** on every `A`, `AAAA`, and `CNAME` record.
4. Note the two Cloudflare nameservers assigned to your zone (e.g., `<name1>.ns.cloudflare.com` and `<name2>.ns.cloudflare.com`).
5. **Pre-verify Cloudflare responses before switching nameservers** by querying Cloudflare directly and comparing with `web4u.cz`:
   ```bash
   # Compare root and key subdomains against both authoritative providers
   dig @ns.web4u.cz knetl.net A +short
   dig @<cf-ns1>.ns.cloudflare.com knetl.net A +short

   dig @ns.web4u.cz knetl.net MX +short
   dig @<cf-ns1>.ns.cloudflare.com knetl.net MX +short

   # Repeat for each active subdomain (nextcloud, immich, gitea, etc.)
   ```
   Only proceed to Phase 3 once every active record returns the exact same answer from Cloudflare as from `web4u.cz`.

### Phase 3 — Delegate Nameservers at `web4u.cz`
1. Log into the `web4u.cz` client portal -> **Správa domén** -> `knetl.net` -> **Změna technických údajů**.
2. Replace `ns.web4u.cz` and `ns2.web4u.cz` with the two Cloudflare nameservers assigned in Phase 2.
   - *(Note: `knetl.net` is a `.net` gTLD, so nameservers are configured directly rather than via a CZ.NIC NSSET.)*
   - Leave the old `web4u.cz` Online DNS records untouched for now so rollback remains instant.
3. Wait for delegation to propagate (typically 15 minutes to a few hours; up to 24 hours globally) and for Cloudflare to show `knetl.net` as **Active**.
4. Verify delegation and resolution:
   ```bash
   dig +short NS knetl.net @1.1.1.1
   dig +short NS knetl.net @8.8.8.8
   ```
5. *(If using DDNS)* Point your DDNS updater to Cloudflare's API.
6. *(Optional)* Once delegation is verified and stable, enable **DNSSEC** in Cloudflare (*DNS -> Settings -> DNSSEC*) and enter the generated `DS` record parameters at `web4u.cz`.

### Phase 4 — Create Scoped Cloudflare API Token & Migrate/Verify `DNS-01` TLS Certificates
> **Note on zero TLS downtime:** Existing Let's Encrypt `HTTP-01` certificates (in Nginx Proxy Manager or Traefik/Pangolin) remain valid across the DNS cutover because all `A`/`AAAA` records still resolve to the same IP.

1. In Cloudflare, go to **My Profile -> API Tokens -> Create Token -> Create Custom Token** (do **not** use the Global API Key):
   - **Token name:** e.g. `acme-dns01-knetl-net`
   - **Permissions:**
     - `Zone` -> `Zone` -> `Read`
     - `Zone` -> `DNS` -> `Edit`
   - **Zone Resources:**
     - `Include` -> `Specific zone` -> `knetl.net`
   - Save the generated token securely (e.g., in your password manager).
2. **Adopt `DNS-01` certificate issuance (depends on which reverse proxy is active):**
   - **If still on Nginx Proxy Manager:**
     1. In NPM -> **SSL Certificates -> Add SSL Certificate -> Let's Encrypt**.
     2. Enter `knetl.net` and `*.knetl.net` (or individual subdomains), toggle **Use a DNS Challenge**, select **Cloudflare**, and paste `dns_cloudflare_api_token = <TOKEN>`.
     3. Verify certificate issuance succeeds cleanly, then switch existing Proxy Hosts to the new `DNS-01` certificate and remove obsolete `HTTP-01` certs once verified.
   - **If already on Pangolin / Traefik:**
     1. Add `CF_DNS_API_TOKEN=<TOKEN>` to a gitignored `avo/pangolin/.env.secrets` (with `.env.secrets.example` committed) and pass it into the `traefik` service in `avo/pangolin/compose.yaml`.
     2. Switch Traefik's `certificatesResolvers` in `avo/pangolin/config/traefik_config.yml` from `httpChallenge` to `dnsChallenge` (`provider: cloudflare`).
     3. Recreate Traefik (`docker compose up -d`) and verify `DNS-01` certificate issuance in logs.

### Phase 5 — Verification & Rollback Plan
- **Verify:**
  - `dig +short NS knetl.net` returns only the two Cloudflare nameservers on public resolvers (`1.1.1.1`, `8.8.8.8`).
  - Every active subdomain resolves to the expected IP (no unintended Cloudflare proxy IPs — confirm IP is your own WAN IP).
  - Existing services (`nextcloud`, `immich`, `gitea`, `wordpress-penta`, etc.) load over HTTPS with valid TLS certificates.
  - Email delivery (if `knetl.net` handles email) works in both directions and SPF/DKIM/DMARC pass.
  - `DNS-01` certificate issuance (or token verification) succeeds cleanly.
- **Instant Rollback (if anything breaks):**
  1. If you enabled DNSSEC in Phase 3, remove the Cloudflare `DS` record at `web4u.cz` first and wait for DS expiry.
  2. In `web4u.cz` (*Změna technických údajů*), revert nameservers back to `ns.web4u.cz` and `ns2.web4u.cz`.
  3. Because the original `web4u.cz` Online DNS zone was left untouched, resolution reverts cleanly.

### Phase 6 — Cleanup (After 1–2 Week Soak Period)
1. Confirm renewal of at least one `DNS-01` certificate (or verify auto-renewal configuration) and confirm no stale updates target `web4u.cz`.
2. Clean up any obsolete `HTTP-01` certificates or old `web4u.cz` DDNS scripts once Cloudflare has run cleanly for a week or two.
