# Deploying MikroTik Manager on Portainer

This app is Docker-native. Portainer deploys it as a **Stack** using pre-built
images from GitHub Container Registry — no build step, no source code needed on
the server.

Stack file to use: [`docker-compose.portainer.yml`](./docker-compose.portainer.yml)

---

## Method A — Web editor (simplest, copy/paste)

1. Open Portainer → **Stacks** → **+ Add stack**.
2. **Name:** `mikrotik-manager`
3. **Build method:** *Web editor*.
4. Paste the entire contents of `docker-compose.portainer.yml`.
5. Scroll to **Environment variables** → **+ Add environment variable** and add
   each row from the table below (use *Advanced mode* to paste them all at once).
6. Click **Deploy the stack**. First start pulls the images and initialises the
   databases — give it 1–2 minutes.

## Method B — Git repository (auto-updates on redeploy)

1. Portainer → **Stacks** → **+ Add stack** → **Repository**.
2. **Repository URL:** your fork/clone URL.
3. **Reference:** `refs/heads/claude/xampp-folder-conversion-ypt783` (or `main`
   once merged).
4. **Compose path:** `docker-compose.portainer.yml`
5. Add the same environment variables, then **Deploy**.

---

## Environment variables

Set these in Portainer's **Environment variables** panel. Generate your own
secret values — **never commit real secrets to git.** Generate them on any
Linux/Mac machine (or WSL) with:

```sh
echo "DB_PASSWORD=$(openssl rand -hex 16)"
echo "JWT_SECRET=$(openssl rand -hex 32)"
echo "ENCRYPTION_KEY=$(openssl rand -hex 16)"          # 32 chars exactly
echo "INFLUXDB_TOKEN=$(openssl rand -hex 24)"
echo "INFLUXDB_ADMIN_PASSWORD=$(openssl rand -hex 12)"
```

| Name | Value |
|------|-------|
| `DB_PASSWORD` | *(generated — Postgres password)* |
| `JWT_SECRET` | *(generated — long random string)* |
| `ENCRYPTION_KEY` | *(generated — **exactly 32 characters**)* |
| `INFLUXDB_TOKEN` | *(generated — InfluxDB admin token)* |
| `INFLUXDB_ADMIN_PASSWORD` | *(generated — InfluxDB admin password)* |
| `CORS_ORIGIN` | `https://10.10.1.5,http://10.10.1.5,https://localhost,http://localhost` |
| `TZ` | `Europe/London` (optional — set your timezone) |

> `ENCRYPTION_KEY` **must be exactly 32 characters**. The value above is 32.
> If you regenerate it after devices are saved, stored device passwords can no
> longer be decrypted, so pick it once and keep it.

### Optional port overrides

The stack publishes host ports **80** and **443** for the web UI. Your Portainer
runs on **9443**, so 443 is normally free — but if anything else on
`10.10.1.5` already uses 80/443, override them:

| Name | Example | Meaning |
|------|---------|---------|
| `HTTP_PORT` | `8080` | Host port → app HTTP (redirects to HTTPS) |
| `HTTPS_PORT` | `8443` | Host port → app HTTPS (the UI) |
| `NETFLOW_PORT` | `2055` | UDP port for NetFlow/IPFIX collector |

---

## After it deploys

- Open the UI at **https://10.10.1.5** (or `https://10.10.1.5:<HTTPS_PORT>` if
  you overrode the port).
- It uses a **self-signed certificate**, so your browser shows a security
  warning the first time — accept it to proceed.
- On first launch you create the initial admin account in the app.
- If you change `CORS_ORIGIN` or ports later, redeploy the stack for it to take
  effect.

## Updating later

- **Method A:** edit the stack and click **Update / Re-pull image**.
- **Method B:** Portainer → the stack → **Pull and redeploy**.

## Troubleshooting

- **UI won't load / API errors in the browser console about CORS:** the URL you
  opened must be listed in `CORS_ORIGIN`. Add it and redeploy.
- **`backend` stuck "starting":** it waits for `postgres`, `redis`, and
  `influxdb` to pass their healthchecks — check those containers' logs in
  Portainer first.
- **Port already in use:** set `HTTP_PORT` / `HTTPS_PORT` to free ports.
