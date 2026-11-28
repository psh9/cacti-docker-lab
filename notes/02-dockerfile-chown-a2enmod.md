# Dockerfile: chown -R and a2enmod rewrite

From the Cacti web container Dockerfile:

```dockerfile
COPY cacti/ /var/www/html/
RUN chown -R www-data:www-data /var/www/html
RUN a2enmod rewrite
```

## RUN

`RUN` executes a shell command **while the image is being built**, and saves
the result as a new layer of the image. The command runs once at
`docker build` time, not every time the container starts. (`CMD` is what runs
at start.)

## chown -R www-data:www-data /var/www/html

`chown` = **ch**ange **own**er. Every file on Linux has an owning user and an
owning group, which decide who can read, write or run it.

| Part | Meaning |
|---|---|
| `chown` | change file ownership |
| `-R` | recursive: the folder and everything inside it |
| `www-data:www-data` | `user:group`. Set both the owner user and owner group to `www-data` |
| `/var/www/html` | Apache's web root, where we copied Cacti |

### Why it is needed

- `COPY` puts files into the image owned by `root`.
- Apache (and PHP running inside it) does not run as root. On Debian it runs as
  the low-privilege user **`www-data`**.
- Cacti needs to **write** to some of its own folders: `log/`, `cache/`,
  `rra/` (graph data files), `resource/`, and the installer writes config.
  If root owns them, PHP gets "permission denied" and the install fails.

### Security angle

This matters for exploitation later. When we get code execution through a
Cacti bug, our code runs **as `www-data`**, not as root. So:

- We can read and change anything `www-data` owns: the whole Cacti web root,
  including `include/config.php`, which has the database password.
- We cannot read root-only files like `/etc/shadow` unless we find a way to
  **escalate privileges** (privesc).

Giving `www-data` the entire web root is the easy lab setup. A hardened
install would give it write access only to the folders that need it, so an
attacker could not rewrite the PHP code itself.

Check ownership inside the container with `ls -l /var/www/html`, and check
who you are with `id` (after a shell exploit, this shows `uid=33(www-data)`).

## a2enmod rewrite

`a2enmod` = **A**pache **2** **en**able **mod**ule. Debian's helper for turning
on an Apache feature. (Opposite: `a2dismod`. The same pattern exists for sites,
`a2ensite` / `a2dissite`, and configs, `a2enconf` / `a2disconf`.)

### What it does under the hood

Debian keeps Apache modules in two folders:

- `/etc/apache2/mods-available/`: every installed module
- `/etc/apache2/mods-enabled/`: symlinks to the ones that are turned on

`a2enmod rewrite` just creates the symlinks `rewrite.load` (and `.conf` if
present) in `mods-enabled/`. Apache loads them the next time it starts.

### What mod_rewrite is

`mod_rewrite` lets Apache rewrite or redirect URLs with rules, for example
turning `/graphs/5` into `graph_view.php?id=5`, or forcing HTTP to HTTPS. Rules
live in Apache config or in `.htaccess` files.

Cacti works without it. It is a common default so URL rules and `.htaccess`
files in the app do not break.

### Security angle

Rewrite rules are often used to **block** access to sensitive paths (for
example denying `/include/` or `/log/`). If a rule is missing or written badly,
files that should be private can be fetched directly over HTTP. That is a
common thing to check when testing a web app.
