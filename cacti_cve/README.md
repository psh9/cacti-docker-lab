# Cacti Docker Lab

A local, sealed lab for studying Cacti 1.2.31 vulnerabilities. Cacti and its
database run on an internal Docker network with no route to the internet.
The only way in is one port on `127.0.0.1`.

Notion (task log + chain analysis writeup): https://app.notion.com/p/Cacti-Docker-lab-build-guest-to-RCE-SQLi-popen-chain-analysis-4260510452bf81f39c74f740e2adcbb9

External write-up this lab traces ("Four Requests to Root", ekomsSavior / Sad-Girls-0day-Club): https://github.com/ekomsSavior/Sad-Girls-0day-Club

```
 Mac browser
     |
 127.0.0.1:8096            (localhost only)
     |
 [ cacti-lab-gw (socat) ] --- front network (normal bridge)
     |
     | cacti-lab network (--internal, no way out)
     |
 [ cacti-lab-web ] --- [ cacti-lab-db ]
  Apache + PHP           MariaDB 10.11
```

For the interactive version (traffic scenarios, concepts, copyable commands),
open [`notes/cacti-lab-network.html`](notes/cacti-lab-network.html) in a browser.

## Repo layout

| Path | What it is |
|---|---|
| `cacti-1.2.31/Dockerfile` | Debian 12 + Apache + PHP 8.2 image for Cacti |
| `cacti-1.2.31/docker-compose.yml` | DB, web, and socat gateway services |
| `notes/01-docker-network.md` | Docker networks, `--internal`, bridge/host/none, CIDR |
| `notes/02-dockerfile-chown-a2enmod.md` | `RUN`, `chown`, `www-data`, `a2enmod rewrite` |
| `notes/03-compose-boundary.md` | Compose, port binding, `external: true`, the gateway |
| `notes/04-cacti-install.md` | Schema, collation, grants, `config.php`, `php.ini`, gotchas |
| `notes/05-cacti-installer.md` | Web installer screens, password reset, templates |
| `notes/cacti-lab-network.html` | Interactive guide covering all of the above |
| `lab-output/` | Your exploit output (ignored by git) |

Not committed: the Cacti source (`cacti-1.2.31/cacti/`, cloned in step 2),
database files (`mysql/`, `mysql.clean/`), and terminal logs.

## Requirements

- Docker Desktop (or Docker Engine with Compose v2)
- git
- Internet access for steps 1 to 5 only

## Setup

Run from `cacti-1.2.31/` unless noted.

### 1. Create the sealed network

```
docker network create --internal cacti-lab
docker network inspect cacti-lab --format '{{.Internal}}'   # true
```

### 2. Clone Cacti 1.2.31

```
cd cacti-1.2.31
git clone --branch release/1.2.31 --depth 1 https://github.com/Cacti/cacti.git cacti
git -C cacti rev-parse HEAD   # 1e8eaca26b84b128c39ce8cc8ece42d7ff76aac1
```

### 3. Create config.php

```
cp cacti/include/config.php.dist cacti/include/config.php
sed -i '' \
  -e "s/^\$database_hostname = .*/\$database_hostname = 'db';/" \
  -e "s/^\$database_username = .*/\$database_username = 'cacti';/" \
  -e "s/^\$database_password = .*/\$database_password = 'cacti-password';/" \
  -e "s|^\$url_path = .*|\$url_path = '/';|" \
  cacti/include/config.php
```

On Linux use `sed -i` without the `''`.

### 4. Build and pull (needs internet)

```
docker compose build
docker compose pull db gateway
```

### 5. Start the database, set collation and timezone access

```
docker compose up -d db
docker exec cacti-lab-db mariadb -uroot -plab-root-password -e "
ALTER DATABASE cacti CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
GRANT SELECT ON mysql.time_zone_name TO 'cacti'@'%';
FLUSH PRIVILEGES;"
```

If this fails right after `up`, wait a few seconds for the healthcheck.

### 6. Load the schema

```
docker exec -i cacti-lab-db mariadb -ucacti -pcacti-password cacti < cacti/cacti.sql
```

### 7. Start web and gateway

```
docker compose up -d cacti gateway
curl -I http://127.0.0.1:8096/
```

### 8. Run the web installer

Open http://127.0.0.1:8096/ and log in as `admin` / `admin`. Set a new
password and write it down.

| Screen | Choice |
|---|---|
| Installation type | New Primary Server |
| Binary locations | Defaults (`/usr/bin`) |
| Input validation whitelist | Tick and continue |
| Automation network | Scan Mode off, or `172.18.0.0/24`. Never the default `192.168.1.0/24` |
| Templates | Local_Linux_Machine |

### 9. Snapshot the clean state

```
docker compose stop
cp -a mysql mysql.clean
docker compose start
```

## Verify the boundary

```
docker network inspect cacti-lab --format '{{.Internal}}'        # true
curl -I http://127.0.0.1:8096                                    # answers
docker exec cacti-lab-web curl -m 5 -I https://example.com       # must FAIL
docker exec cacti-lab-web getent hosts db                        # 172.18.x.x
```

If the egress test succeeds, the lab is leaking. Stop and fix it.

## Gotchas

| Symptom | Cause and fix |
|---|---|
| Build fails on `COPY cacti/` | Dockerfile must sit next to the `cacti/` folder, not inside it |
| Apache2 Debian Default Page | Debian's `index.html` wins over `index.php`. The Dockerfile removes it |
| "Cacti Database Not Initialized" | Schema not loaded. Run step 6 |
| Login fails after password change | Reset it (below) |
| `zsh: parse error near 'do'` | Dockerfile lines pasted into the shell |

Reset the admin password to `admin`:

```
H=$(docker exec cacti-lab-web php -r 'echo password_hash("admin", PASSWORD_DEFAULT);')
docker exec cacti-lab-db mariadb -ucacti -pcacti-password cacti -e \
  "UPDATE user_auth SET password='$H', must_change_password='on' WHERE username='admin';"
```

## Reset and teardown

Pause (nothing deleted):

```
docker compose stop
docker compose start
```

Reset to the clean install (wipes the DB and anything an exploit wrote into
the web container):

```
docker compose stop
rm -rf mysql && cp -a mysql.clean mysql
docker compose up -d --force-recreate
```

Remove everything:

```
docker compose down
docker network rm cacti-lab
docker rmi cacti-1231-cacti alpine/socat:1.8.0.0 mariadb:10.11
rm -rf mysql mysql.clean
```

## Safety

- The passwords in this repo are throwaway lab values. Do not reuse them.
- Never bind lab ports to `0.0.0.0` or use `network_mode: host`.
- Only attack this lab, from your own machine or a container on `cacti-lab`.
