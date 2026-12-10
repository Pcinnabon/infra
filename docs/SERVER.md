# Server setup

How the server is prepared, step by step, so it can be rebuilt from scratch. It runs several projects, each on its own subdomain, behind one shared entry point. Addresses, the domain and secrets are not in the repository: they live in the provider's panel, the DNS settings and the administrator's password manager. Commands run from Windows PowerShell on the administrator's machine unless marked "on the server".

Each project documents its own deployment, data, backups and scheduled jobs in its repository; this document covers what the whole server shares.

| Project | Host name | Repository |
|---|---|---|
| Author's site | the bare domain (until it exists, a redirect to LifeBase) | — |
| LifeBase | `lifebase.` subdomain | [LifeBase](https://github.com/BeckDenis/LifeBase), its `docs/OPERATIONS.md` |

## 1. Server and domain

- **VPS:** OVHcloud VPS-1 (2 vCPU, 4 GB RAM, 40 GB NVMe, unlimited traffic), a datacenter in Europe, Ubuntu 26.04 LTS, no commitment. The provider's daily backup is included.
- **Domain and DNS:** registered with Cloudflare Registrar (sold at cost). `A` and `AAAA` records for the bare domain and for each project's subdomain point to the server and are **DNS only** (not proxied): the shared Caddy obtains the HTTPS certificates itself.
- Why one server and one domain: several small projects fit in 4 GB, subdomains cost nothing, and every project is its own Docker Compose project, so any of them can move to another server by copying its data and changing one DNS record.

## 2. SSH key and first login

1. A dedicated key with a passphrase (kept in a password manager):
   ```powershell
   ssh-keygen -t ed25519 -f "$HOME\.ssh\lifebase_server" -C "lifebase server"
   ```
2. Install the OS from the provider's panel with the public key (`lifebase_server.pub`) in the "public SSH key" field. The provider emails a one-time password for the `ubuntu` user; it is changed at the first login and kept only as a fallback for the provider's web console.
3. The Windows SSH agent holds the unlocked key, so tools can connect without retyping the passphrase (administrator PowerShell once, then a normal one):
   ```powershell
   Set-Service ssh-agent -StartupType Automatic; Start-Service ssh-agent
   ssh-add "$HOME\.ssh\lifebase_server"
   ```
4. Connect once by hand with the address the deployment scripts will use, to confirm the host key; scripts run SSH without questions and stop if the address is not in `~/.ssh/known_hosts`.

## 3. Updates

On the server:
```bash
sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get -y full-upgrade
sudo systemctl reboot   # when /var/run/reboot-required exists
```

## 4. SSH: keys only

`server/sshd-hardening.conf` goes to `/etc/ssh/sshd_config.d/00-hardening.conf` (the `00` prefix wins over the image's own files, because sshd uses the first value it reads): no passwords, no root login, only the `ubuntu` user, three attempts.
```bash
sudo sshd -t && sudo systemctl restart ssh
```
Check from a second terminal before closing the first one: a key login works, and `ssh -o PubkeyAuthentication=no ubuntu@<server>` is refused with `Permission denied (publickey)`.

Windows PowerShell 5.1 adds a byte order mark when it pipes text to `ssh`, and sshd rejects such a file. Copy files with `scp`, or pass them base64-encoded.

## 5. Firewall

On the server:
```bash
sudo apt-get install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit 22/tcp     # SSH; more than 6 connections in 30 seconds from one address are refused
sudo ufw allow 80/tcp     # HTTP: redirect to HTTPS and certificate challenges
sudo ufw allow 443/tcp    # HTTPS
sudo ufw allow 443/udp    # HTTP/3
sudo ufw --force enable
```
Docker publishes container ports through its own iptables rules, which bypass ufw. Only the shared Caddy publishes ports (80 and 443, open anyway); projects publish none. A published port in any `docker-compose.yml` is open to the internet regardless of ufw.

## 6. Automatic security updates

`server/20auto-upgrades` and `server/52unattended-reboot` go to `/etc/apt/apt.conf.d/`: security updates are installed daily, and when an update needs a reboot (a new kernel), the server reboots at 22:00 UTC, night for the main users. Containers have `restart: unless-stopped`, so every site comes back on its own.

## 7. Docker

Docker Engine and the Compose plugin from Docker's own repository (`server/docker.sources` goes to `/etc/apt/sources.list.d/`):
```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker ubuntu   # docker without sudo; members of this group are effectively root
sudo docker run --rm hello-world
```

## 8. Logs

`server/journald.conf` goes to `/etc/systemd/journald.conf.d/00-cap.conf`: the system journal is capped at 500 MB and one month. Every container's logs are capped in its `docker-compose.yml` (3 files of 10 MB).
```bash
sudo systemctl restart systemd-journald
```

## 9. Shared entry point

`edge/` is one Docker Compose project with one Caddy. It alone publishes ports 80 and 443, obtains and renews a certificate for every host name, and forwards each request by host name to a project's web container over the Docker network `edge`. Projects join that network as an external network and give their web container an alias (for example `lifebase-web`); they publish no ports and keep their own security headers, request limits and routing.

```mermaid
flowchart LR
    User[Browser / app] -->|HTTPS 443| Edge
    subgraph Server[One VPS]
        Edge[edge: Caddy<br/>certificates,<br/>routing by host] -->|lifebase.*| LB[LifeBase web container<br/>headers, website, /api]
        Edge -->|bare domain| Site[author's site]
        LB --> API[LifeBase backend]
    end
```

The server keeps `~/edge` with `docker-compose.yml`, `Caddyfile` and `.env` (`ROOT_DOMAIN=<domain>`, written once by hand). Updating it from the administrator's machine (repository root):
```powershell
scp -o BatchMode=yes edge\docker-compose.yml edge\Caddyfile ubuntu@<server>:edge/
ssh -o BatchMode=yes ubuntu@<server> "cd ~/edge && docker compose pull --quiet && docker compose up -d --wait && docker compose exec -T caddy caddy reload --config /etc/caddy/Caddyfile"
```
The edge starts before the projects (it creates the `edge` network). If a project is down, only its host name answers with an error.

**A new project:** a DNS record for its subdomain (DNS only), a block in `edge/Caddyfile` forwarding to the project's alias, the project's web container on the external `edge` network with that alias, then the update above. The project's own `PUBLIC_URL` (or equivalent) is its full `https://` address.

## 10. Why this way

| Decision | Alternatives considered | Why |
|---|---|---|
| One server, one domain, projects on subdomains | A server or a domain per project; paths (`/project`) on one site | No extra cost; each project keeps its own cookies, origin and PWA scope; moving a project is a DNS change |
| One shared Caddy in front of every project | Each project with its own public proxy | Only one process can own ports 80 and 443; certificates for every host in one place |
| Projects keep their own headers and routing | All rules in the shared Caddy | A project's security rules change with its code and are tested in its own repository |
| Separate public repository for the server | The server setup inside one project | No project depends on another; the shared part is reviewed on its own |
