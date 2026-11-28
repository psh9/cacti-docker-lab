# Cacti web installer

After the forced password change, Cacti runs a multi-page installer. It writes
its answers into the `settings` table and only then marks itself installed.

## Screens

| Screen | What to do | What it is checking / why |
|---|---|---|
| License Agreement | Accept GPL, Begin | Cacti is GPL v2 open source |
| Pre-Installation Checks | Read through, Next | PHP version and modules, MariaDB settings, timezone access. Red = must fix, yellow = tuning suggestion |
| Installation Type | **New Primary Server** | "Remote poller" is for spreading polling across machines; not needed |
| Directory Permission Checks | Should be all green, Next | Folders `www-data` must write: `log/`, `rra/`, `resource/*`, `cache/*`. Green because of `chown -R` in the Dockerfile |
| Critical Binary Locations | Accept defaults | Paths to `rrdtool`, `snmpget`, `php`, etc. All at `/usr/bin/` |
| Input Validation Whitelist | Tick the box, Next | See below |
| Default Profile | Defaults, Next | Polling interval (5 min). Polling does not matter for the lab |
| Template Setup | Leave defaults, Next | Device templates to import |
| UTF-8 / Collation | Should be fine | Uses the utf8mb4_unicode_ci we set |
| Confirm Installation | Tick, Install | Runs the upgrade/setup scripts; wait for it to finish |
| Complete | Get Started | Lands on the Console |

## Critical Binary Locations: why this matters for us

Cacti stores these paths in the database and later **runs them as shell
commands**, with arguments built partly from settings and device data. Any
place where a web app turns user input into a command line is a classic spot
for **command injection**. Several real Cacti CVEs live around these paths
and the settings that feed them.

## Input Validation Whitelist

Some Cacti features run scripts with user-supplied arguments. The whitelist
(`include/input_whitelist.json`) is Cacti's defense: only argument patterns
on the list are allowed through. The installer warns that it is not enforced
until configured. For the lab, accept it.

## Who Cacti thinks you are

`log/cacti.log` shows logins coming from `172.18.0.4`. That is the gateway
container, not your Mac. Because socat opens a fresh connection to Cacti, the
app only sees the proxy's IP. Real reverse proxies have the same effect, and
apps then trust headers like `X-Forwarded-For` instead, which an attacker can
fake. Cacti's `$proxy_headers` setting in `config.php` controls that.

## Resetting a forgotten admin password

Cacti stores passwords as **bcrypt hashes** in `user_auth.password`. A hash
starting with `$2y$10$` is bcrypt: `2y` is the variant, `10` is the cost
(2^10 rounds, deliberately slow to make guessing expensive), then salt + hash.
You cannot reverse a hash, so a reset means writing a new one:

```
H=$(docker exec cacti-lab-web php -r 'echo password_hash("admin", PASSWORD_DEFAULT);')
docker exec cacti-lab-db mariadb -ucacti -pcacti-password cacti -e \
  "UPDATE user_auth SET password='$H', must_change_password='on' WHERE username='admin';"
```

`password_hash` is PHP's built-in bcrypt function, the same one Cacti uses.

Security aside: this is exactly what an attacker does after stealing the DB
credentials from `config.php`. Anyone with write access to the database owns
every account in the app.

## Default Profile and Automation Network screen

- **Default Profile / Cron Interval (5 minutes):** how often the poller collects
  data. Fine as is. The poller is not even running in our container (the image
  starts only Apache, no cron), so nothing gets polled anyway.
- **Default Automation Network:** Cacti's network discovery. It sweeps an IP
  range with ping and SNMP, using the community strings `public` and `private`,
  and adds whatever answers as devices.
  - The default `192.168.1.0/24` is a typical **home network** range, not our lab.
  - Set it to the lab subnet `172.18.0.0/24`, or turn **Scan Mode off**.
  - The internal network would block a scan of the home network anyway, but
    don't rely on the wall when you can avoid pointing at the wrong target.

SNMP community strings are SNMP v1/v2c's "passwords", sent in plain text.
`public` (read) and `private` (write) are the factory defaults, and devices
left on them are a classic finding in network tests.

## Template Setup screen

Device templates are prebuilt bundles (graphs, data sources, SNMP queries) for
one kind of device. Each `.xml.gz` is a gzip-compressed XML **package**.

For the lab, tick **Local_Linux_Machine** (the installer asks for it on Linux)
and optionally **Net-SNMP Device**. Nothing else is needed.

Security aside: these files are installed by the same package import code
behind `package_import.php`. That feature had a real RCE, **CVE-2024-25641**
(fixed in 1.2.27): a crafted package could write a PHP file into the web root.
Lesson: anything that unpacks attacker-supplied archives and writes files to
disk is high-value attack surface.
