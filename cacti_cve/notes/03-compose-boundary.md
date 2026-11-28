# docker-compose.yml and the lab boundary

## What compose is

`docker compose` reads `docker-compose.yml` and starts several containers
together: builds images, creates networks and volumes, sets env vars, and
starts things in order. It replaces a pile of `docker run` commands.

## Key lines

| Line | Meaning |
|---|---|
| `image: mariadb:10.11` | use a ready-made image from Docker Hub (pulled once, needs internet) |
| `build: context: .` | build our own image from the Dockerfile in this folder |
| `environment:` | env vars; the MariaDB image reads these on first start to create the DB, user and passwords |
| `volumes: ./mysql:/var/lib/mysql` | a **bind mount**: the DB's data files live in `./mysql` on the Mac, so they survive container deletion |
| `depends_on: db` | start `db` before `cacti`. It only orders the start; it does **not** wait until MariaDB is ready |
| `ports: "127.0.0.1:8096:80"` | publish container port 80 as port 8096 on the Mac, **only on localhost** |
| `networks: cacti-lab: external: true` | use the network we created by hand instead of letting compose make one |
| `restart: "no"` | do not auto-restart; the vulnerable box only runs when we start it |

## Port binding: 127.0.0.1 vs 0.0.0.0

`"8096:80"` with no IP means `0.0.0.0:8096`: every interface, so anyone on
your Wi-Fi could reach the vulnerable Cacti. `127.0.0.1:8096:80` means only
your own machine. **Always bind lab ports to 127.0.0.1.**

## The catch: published ports and --internal networks

Docker does not publish ports for a container whose only network is
`--internal`. Port publishing works through the host's NAT, which is the
exact path `--internal` removes. So with `cacti` attached only to
`cacti-lab`, `http://127.0.0.1:8096` will not answer.

Ways to reach the web UI:

1. **Proxy container (recommended).** A tiny forwarder sits on both
   `cacti-lab` and a normal network, and is the only thing with a published
   port. Cacti and the DB stay on the internal network with no egress.
2. Attacker container on `cacti-lab`: run curl/exploit scripts from inside.
   Fully isolated, but no browser.
3. Put `cacti` on a second, normal network. Easiest, but then Cacti has
   internet egress, so a payload could call out. Defeats the point.

## Other hardening knobs

- `security_opt: [no-new-privileges:true]`: processes cannot gain privileges
  through setuid binaries (a common privesc path after you land as `www-data`).
  Turn it off later if you want to practice that privesc.
- `mem_limit` / `pids_limit`: stop a runaway payload or fork bomb from eating the VM.
- No Docker socket mount, no `privileged`, no `network_mode: host`: these are the
  real container-escape doors. The file has none of them.
- On a Mac, containers run inside Docker Desktop's Linux VM. That VM is an
  extra wall between an escaped container and macOS.

## `external: true` is not about the internet

Two different words, two different meanings:

| Word | Who uses it | Meaning |
|---|---|---|
| `--internal` | Docker (network setting) | the network has no route to the internet |
| `external: true` | Compose (bookkeeping) | "this network was created **outside** this compose file; don't create it, just find it by name and use it" |

So `external` answers "who owns this network?", not "can it reach out?".
The no-internet part comes from the network itself, because we made it with
`docker network create --internal cacti-lab`.

The file has two `networks:` sections that do different jobs:

- **top-level `networks:`** declares which networks exist and where they come from
- **`networks:` under a service** plugs that container into one of them

### The alternative: let compose create it

```yaml
networks:
  cacti-lab:
    internal: true
```

Compose then creates the network itself on `up`, with the internal setting,
and deletes it on `down`. Differences:

- The name gets prefixed with the project (folder) name, e.g. `cacti-1231_cacti-lab`.
- It lives and dies with this compose project.
- Our hand-made `cacti-lab` would sit unused.

Using `external` keeps one network we created and inspected by hand, that other
containers (like an attacker box started with `docker run --network cacti-lab`)
can join by its plain name. Watch out: with `external: true`, if the network
was created **without** `--internal`, compose will not warn you. Check with
`docker network inspect cacti-lab --format '{{.Internal}}'` (should print `true`).

## Why the gateway container

The goal has two parts that fight each other:

1. Cacti must **not** reach the internet.
2. **You** must reach Cacti from the Mac's browser.

Publishing a port (`-p`) uses the same host NAT path as internet access.
`--internal` cuts that path, so a container that is only on `cacti-lab` cannot
publish a port. Putting Cacti on a normal network too would fix (2) but break (1).

The gateway is a small separate container that is the only thing on both sides:

```
 Mac browser
     |
 127.0.0.1:8096            (published, localhost only)
     |
 [ gateway (socat) ] ---- front network (normal, has NAT)
     |
     | cacti-lab network (internal, no way out)
     |
 [ cacti-lab-web ] ---- [ cacti-lab-db ]
```

- `socat` is a dumb pipe: every connection to its port 80 gets forwarded to
  `cacti:80`. It runs no app code, so there is nothing for our exploits to hit.
- Cacti has no route to `front`: it is not attached to it, and the gateway
  does not route traffic, it only relays connections that come in on port 80.
- So a reverse shell from Cacti still has nowhere to go.
