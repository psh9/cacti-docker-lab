# Getting Cacti ready for its web installer

Starting point: `cacti-lab-db` healthy, `cacti-lab-web` serving Apache, no
`include/config.php` yet, gateway not started.

What I found when checking the containers:

| Check | Value | Needed |
|---|---|---|
| MariaDB character set | utf8mb4 | utf8mb4 (fine) |
| MariaDB collation | utf8mb4_general_ci | utf8mb4_unicode_ci |
| Timezone tables (`mysql.time_zone_name`) | 1793 rows, already loaded by the image | populated (fine) |
| `cacti` user can read timezone table | no grant yet | `GRANT SELECT` |
| PHP version | 8.2 | fine for 1.2.31 |
| PHP `memory_limit` (CLI) | -1 (unlimited) | Apache's php.ini is a separate file, set both |
| PHP `max_execution_time` | 0 on CLI | >= 60 for Apache |

## Concepts

### Schema (`cacti.sql`)

A database starts empty. The **schema** is the set of tables and their
columns, plus some starter rows (default admin user, templates). `cacti.sql`
is a SQL script that creates all of that. Importing it means piping the file
into the `mariadb` client so it runs every statement.

`docker exec -i` keeps stdin open so `< cacti.sql` on the Mac flows into the
client inside the container.

### Character set and collation

- **Character set** = how text is stored as bytes. `utf8mb4` is full Unicode
  (MySQL's older `utf8` cannot store some characters, like emoji).
- **Collation** = the rules for comparing and sorting that text. 
  `utf8mb4_unicode_ci` follows the Unicode sorting standard; `_ci` means
  case-insensitive, so `Admin` = `admin` in comparisons.

Security aside: case-insensitive comparison is why usernames like `ADMIN` and
`admin` can collide, which is relevant to auth bugs.

### Timezone grant

Cacti converts times using MariaDB's timezone tables, which live in the
`mysql` system database. The `cacti` user can only see its own `cacti`
database, so it needs one extra permission: `SELECT` on `mysql.time_zone_name`.
This is the principle of least privilege: grant exactly what is needed.

### config.php

The PHP app needs to know where its database is. `include/config.php.dist`
is the template (`.dist` = distribution copy, a common convention). We copy
it to `config.php` and fill in:

- `$database_hostname = 'db'`: the compose service name, resolved by Docker DNS
- user and password: from `MARIADB_USER` / `MARIADB_PASSWORD` in compose
- `$url_path = '/'`: the template assumes Cacti lives at `/cacti/`, but our
  Dockerfile copied it straight into the web root, so it lives at `/`

Security aside: `config.php` holds the DB password in plain text and is
readable by `www-data`. After exploiting Cacti, reading this file is usually
step one: it hands you the database.

### php.ini

PHP reads its settings from `php.ini`. Debian keeps **separate** files for
each way PHP runs:

- `/etc/php/8.2/apache2/php.ini`: PHP inside Apache (the web UI)
- `/etc/php/8.2/cli/php.ini`: PHP on the command line (Cacti's poller)

So a setting has to be changed in both.

- `memory_limit`: max RAM one PHP request can use
- `max_execution_time`: seconds before PHP kills a slow request
- `date.timezone`: the default timezone for date functions

### Why rebuild instead of editing inside the container

`COPY` baked the Cacti files into the image at build time. Editing a file on
the Mac does not change a running container. Editing inside the container
works, but the change is lost when the container is recreated. Changing the
source and rebuilding keeps the lab reproducible. Docker reuses cached
layers, so only the steps from `COPY` onward re-run, and the slow
`apt-get install` step is skipped.

## Steps

All commands run from `cacti-1.2.31/`.

1. DB collation + timezone grant
2. Import `cacti.sql`
3. Create `config.php` on the Mac
4. Add php.ini settings to the Dockerfile
5. Rebuild and restart `cacti`, start `gateway`
6. Run the web installer at http://127.0.0.1:8096/ (default login admin / admin, it forces a password change)

## Gotcha: Debian's default Apache page

Symptom: http://127.0.0.1:8096/ shows "Apache2 Debian Default Page" instead of Cacti.

Cause: installing the `apache2` package drops a placeholder
`/var/www/html/index.html`. Our `COPY` added Cacti's `index.php` next to it but
did not remove it. When a URL points at a folder, Apache serves the first file
in its `DirectoryIndex` list that exists:

```
DirectoryIndex index.html index.cgi index.pl index.php ...
```

`index.html` comes before `index.php`, so the placeholder wins.

Fix in the Dockerfile, before `COPY`:

```dockerfile
RUN rm -f /var/www/html/index.html
```

Security aside: a default page like this is a fingerprint. It tells an
attacker the server is Debian + Apache and that nobody cleaned up the install.

## Gotcha: "Cacti Database Not Initialized"

Symptom: the page says the database has not been initialized.

Cause: the `cacti` database exists (the MariaDB image created it from
`MARIADB_DATABASE`) but it has **zero tables**. The schema import was skipped.
Cacti looks for its tables, finds none, and stops.

Database vs schema: creating a database is like creating an empty folder.
The schema (`cacti.sql`) is what fills it with tables.

Fix (from `cacti-1.2.31/`):

```
docker exec -i cacti-lab-db mariadb -ucacti -pcacti-password cacti < cacti/cacti.sql
```

Check: `SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='cacti'`
should be over 100.

Side note: `zsh: parse error near 'do'` in the log came from pasting the
Dockerfile `RUN for ...; do ...` lines into the terminal. Those lines are
Dockerfile instructions, not shell commands; in the Dockerfile they are fine.
