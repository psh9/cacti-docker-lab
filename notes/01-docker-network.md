# Docker network for the Cacti lab

## Command

```
docker network create --internal cacti-lab
```

Output:

```
768ff211c0e198ad9ccd616b421ea14ca509b75e3dedd8a0f39a598e0ffd8fcc
```

## What the output is

That long string is the **network ID**. Docker gives every object it creates
(containers, images, volumes, networks) a unique ID:

- It is 64 hexadecimal characters (0-9, a-f), which is 256 bits of randomness.
- Printing the ID is how Docker tells you "it worked, here is the thing I made."
- You can use the name (`cacti-lab`) or the ID wherever Docker asks for a network.
- You only need the first few characters, as long as they are unique.
  `docker network inspect 768ff211` works just as well as the full ID.

Where you will see it again:

```
docker network ls                  # lists networks; the ID column shows the first 12 chars
docker network inspect cacti-lab   # full details: ID, subnet, gateway, attached containers
```

## What a Docker network is

A Docker network is a virtual switch that runs inside the Docker host.
Containers attached to the same network:

- get their own private IP addresses (for example 172.18.0.x)
- can reach each other by **container name**, because Docker runs a small DNS
  server for user-created networks. For example, the Cacti container can connect
  to the database at the hostname `mysql` instead of an IP address.

Containers on different networks cannot see each other unless you connect them.

## What `--internal` does

By default a Docker network has a route out to the internet, through the
host's NAT. `--internal` removes that route:

| | Default network | `--internal` network |
|---|---|---|
| Containers talk to each other | yes | yes |
| Containers reach the internet | yes | no |
| Host reaches containers through published ports (`-p`) | yes | no |

## Why we use it in an exploit lab

We are going to run a deliberately vulnerable app (Cacti 1.2.x) and send
exploit payloads at it. An internal network:

- **keeps the vulnerable box off the internet**, so nobody outside can
  attack it while it is running
- **stops payloads from calling out**. A reverse shell or a downloader that
  tries to reach a real server will fail, so nothing leaks out of the lab
- **keeps the lab self-contained**. Attacker, target and database all sit on
  `cacti-lab` and only talk to each other

The trade-off: containers on this network cannot `apt install` or download
anything. Pull images and install packages **before** you attach the container
to `cacti-lab`, or build them into the image.

Because `-p` port publishing does not work on an internal network, you reach
the web UI from a container on the same network (for example an attacker
container), not from your Mac's browser directly.

## Examining the network

```
docker network ls                  # list all networks (ID, name, driver, scope)
docker network inspect cacti-lab   # full details as JSON
docker network inspect cacti-lab --format '{{json .Containers}}'   # just attached containers
```

Our network, at the moment it was created:

| Field | Value | Meaning |
|---|---|---|
| Driver | bridge | A virtual switch on the Docker host. This is the normal kind for a single machine |
| Scope | local | Exists only on this Docker host |
| Subnet | 172.18.0.0/16 | The range of private IPs containers get (172.18.x.x, about 65k addresses) |
| Gateway | 172.18.0.1 | The bridge's own address. On a normal network this is the way out; on an internal one it goes nowhere |
| Internal | true | The `--internal` flag: no route to the internet |
| Attachable | false | Only matters for Swarm; ignore |
| Containers | {} | Nothing attached yet |
| IPsInUse | 3 | Reserved addresses: the network address (.0.0), the gateway (.0.1) and broadcast (.255.255). No containers yet |

### `/16` notation (CIDR)

An IPv4 address is 32 bits. `/16` means the first 16 bits (`172.18`) are
fixed and the last 16 bits are free, which gives 2^16 = 65,536 addresses.
A `/24` would fix the first three numbers (for example 172.18.0.x) and give 256.

## The three built-in networks: bridge, host, none

`docker network ls` always shows three networks that Docker creates itself.
Each one is a different way of giving a container networking.

### bridge (the default)

- A virtual switch called `docker0` on the Docker host. Any container you start
  without `--network` lands here.
- Containers get private IPs (usually 172.17.x.x) and reach the internet
  through NAT, the same way devices on your home Wi-Fi share one public IP.
- Your machine reaches a container only through published ports (`-p 8080:80`).
- Limitation: containers on the default bridge can only reach each other
  **by IP, not by name**. Name-based DNS only works on networks you create
  yourself, which is one reason we made `cacti-lab` (also a bridge, but our own).

### host

- No network isolation. The container uses the host's network stack directly:
  same interfaces, same IP, same ports.
- If a container on `host` listens on port 80, it is port 80 on the host. No `-p` needed.
- Fast, but nothing separates the container from the host's network.
  **Never use it for vulnerable or exploit containers.**
- On Docker Desktop for Mac, the "host" is the Linux VM Docker runs in,
  not macOS itself.

### none

- The container gets only a loopback interface (`127.0.0.1`). No IP, no
  internet, no other containers.
- The most locked-down option. Good for running something you only want to
  look at offline, such as analyzing a malware sample with no chance of it
  talking to anything.

### Comparison

| | Reach other containers | Reach internet | Isolated from host network |
|---|---|---|---|
| bridge (default) | by IP only | yes | yes |
| custom bridge (e.g. a normal `docker network create`) | by name | yes | yes |
| custom bridge `--internal` (our `cacti-lab`) | by name | no | yes |
| host | n/a, shares host network | yes | no |
| none | no | no | yes, completely |

`cacti-lab` sits between `bridge` and `none`: the containers can talk to each
other, which the lab needs, but nothing gets out.
