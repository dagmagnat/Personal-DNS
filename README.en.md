[Русский](README.md) · [**English**](README.en.md)

<p align="center"><img src="assets/personal-dns-banner.png" alt="Personal DNS — DoH / DoT" width="1000"></p>

# Personal DNS

A standalone personal DNS resolver based on AdGuard Home, with DNS-over-HTTPS and DNS-over-TLS. Project versions belong in releases, not the product name. This is not a VPN, an authoritative DNS server or a fully independent recursive resolver: by default it forwards requests to Quad9/Cloudflare over HTTPS.

## Requirements

- Debian 12/13 or Ubuntu 22.04/24.04, systemd, root/sudo, public IPv4.
- Suggested starting point: 1 CPU, 1 GB RAM, 5 GB disk; capacity depends on load.
- A domain such as `dns.example.com`, and a wildcard certificate for it and `*.dns.example.com`.
- Automatic certificates: Cloudflare DNS hosting and a zone-restricted API Token with Zone/DNS/Edit permissions. Do not use a Global API Key. Other DNS providers require your own trusted fullchain/private-key PEM files and an external renewal process.

The installer does not stop existing proxies, alter the host firewall/system resolver or take port 80. Port 853 must be free. HTTPS uses the first free port among 443/8443/9443.

## Install

```bash
sudo -i
apt-get update
apt-get install -y git
git clone https://github.com/dagmagnat/Personal-DNS.git
cd Personal-DNS
bash install.sh --lang en
```

Review the source before running as root. Alternatively copy the full project to the VPS and run its installer locally. Piping install.sh into Bash is not supported: it requires the neighboring dnsctl.py file.

Enter your DNS domain, VPS public IPv4, certificate mode (1 Cloudflare, 2 existing PEM), email/token or fullchain/key paths, and optional ad blocking. Confirm with `YES`. Generated credentials are private. The AdGuard Home default for new installs is pinned to v0.107.80, and downloaded images are stored by digest. Existing installations are not upgraded automatically to this version or the newer 1.0 branch.

Russian is the default. `--lang en` or `--lang ru` selects the command language; installation saves the preference and sets the initial AdGuard Home language. A command override does not change the saved preference. Docker/Certbot retain their own output language.

## DNS records and firewall

For the `example.com` zone add:

| Type | Name | Value | Cloudflare proxy |
|---|---|---|---|
| A | dns | VPS IPv4 | DNS only |
| A | *.dns | same IPv4 | DNS only |

Records are not created automatically. Do not add AAAA: this stack only publishes IPv4 listeners. DNS-01 certificates do not require ports 80/443 to be free.

Allow inbound TCP 853 and the selected HTTPS port in your hosting firewall. Keep SSH available. Do not expose port 53, the admin UI or UDP services. Docker can bypass some UFW rules; publication is restricted in Compose itself.

```bash
sudo dnsctl --lang en doctor
sudo dnsctl --lang en info
```

Doctor sends DNS requests over DoH/DoT, validates TLS and rejects unknown clients. Also test from an external device: local success does not prove inbound hosting firewall access.

## Connect devices

Use the actual values printed by `dnsctl info`:

- Android Private DNS hostname: `CLIENT_ID.dns.example.com`, without a scheme or port.
- DoH: `https://dns.example.com/dns-query/CLIENT_ID`.
- When HTTPS uses a different port: `https://dns.example.com:8443/dns-query/CLIENT_ID` (use the printed port).
- DoT in compatible clients: `tls://CLIENT_ID.dns.example.com`.

A DoH URL cannot go into an IP-only DNS field. Legacy routers need a local DoH/DoT client or another VPN-based arrangement. DNS alone does not bypass IP blocking or guarantee access to a website.

## Admin access

Run the SSH tunnel command printed by `dnsctl info` on your computer, keep SSH open, and visit `http://127.0.0.1:18080`. Username is `admin`; the initial password is printed in info. Adjust the SSH user/port if necessary.

The admin port is not publicly published. The tunnel points to the internal container IP; rerun info after recreating containers. If you change the password in AdGuard Home, the original stored password is outdated. Do not change allowed_clients, TLS paths or ports without understanding the access restrictions.

## Commands

| Command | Purpose |
|---|---|
| `sudo dnsctl` | Short menu |
| `sudo dnsctl info` | Private endpoints, tunnel and initial credentials |
| `sudo dnsctl status` | Container status |
| `sudo dnsctl doctor` | DNS, TLS and access checks |
| `sudo dnsctl logs` | Recent logs; redact secrets before sharing |
| `sudo dnsctl start` / `stop` / `restart` | Control this stack |
| `sudo dnsctl backup` | Full secret-bearing archive; briefly stops DNS |
| `sudo dnsctl resume` | Resume an incomplete installation |
| `sudo dnsctl renew` | Cloudflare certificate renewal check |
| `sudo dnsctl certificates` | Validate/deploy renewed PEM files and restart DNS |

Cloudflare renewal is checked twice daily via `personal-dns-renew.timer`. Only this stack is restarted after renewal. For external PEM files, use `dnsctl certificates` in your ACME deploy hook and keep the same source paths.

Backups are `/opt/personal-dns-backup-*.tar.gz`, including credentials, keys and Cloudflare tokens. Keep them encrypted and outside GitHub. Automated restore and application upgrades are not implemented; reinstall refuses to overwrite an existing stack. Copying source files does not update the installed runtime.

## Security and limits

Client IDs are secret capability addresses, not device-bound authentication. DoT names may be visible through DNS/SNI. For strict isolation, put DNS inside a VPN. This is intended for small personal deployments.

Unknown DoH paths return 404. Only the generated Client ID is allowed; plain DNS, QUIC and public admin are not published. Rate limits do not protect against volumetric DDoS. DNS query logs/statistics default to off. Upstream services can see the queries forwarded to them.

IPv6 listeners, multi-user management, automatic ID rotation and DoQ are not implemented. Upstream reachability depends on your VPS network and providers.

## Updates and validation

`git pull --ff-only` updates source only, not installed containers. Existing image digests are retained. Before changing images manually, back up and review upstream migration notes. AdGuard Home 1.0 is a separate migration; this wrapper does not enable it automatically.

Unit tests and the disposable Docker smoke test run in GitHub Actions. Smoke checks configuration, DoH/DoT and unknown-client rejection with a test certificate; it does not prove real ACME issuance or your external network path.

Old repository URLs redirect to the new name. Existing clones can update origin:

```bash
git remote set-url origin https://github.com/dagmagnat/Personal-DNS.git
```

## Sources

[AdGuard Home configuration](https://adguard-dns.io/kb/adguard-home/configuration/) · [Client IDs](https://adguard-dns.io/kb/adguard-home/clients/) · [AdGuard Home releases](https://github.com/AdguardTeam/AdGuardHome/releases) · [Cloudflare DNS-01](https://certbot-dns-cloudflare.readthedocs.io/en/stable/)

AdGuard Home, nginx, Certbot and Docker are third-party projects with their own licenses. This wrapper is not an official AdGuard or Cloudflare product.
