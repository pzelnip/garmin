# Setup

Steps to reproduce the deployment running on the Raspberry Pi (or any new
host). Paths below assume `/home/pi/temp/sandbox/garmin` — adjust as needed.

## 1. System prerequisites

- `git`, `cron`, `curl`, `psql` (PostgreSQL client; used by `db_sess.sh`)
- [`uv`](https://github.com/astral-sh/uv) for dependencies and running
  commands:

```shell
  curl -LsSf https://astral.sh/uv/install.sh | sh
```

- [`asdf`](https://asdf-vm.com) for the Python interpreter itself. The
  version is pinned in the repo's `.tool-versions`. `pyproject.toml` tells uv
  to use only a non-uv Python and never to download one, so `uv sync` fails
  if asdf's Python isn't on `PATH`.

### Installing asdf + Python on the Pi (Raspberry Pi OS / Debian, arm64)

asdf (0.16+) is a single Go binary. Grab the `linux-arm64` tarball from the
[releases page](https://github.com/asdf-vm/asdf/releases). There's no
32-bit ARM build, so `uname -m` must say `aarch64`:

```shell
ASDF_VERSION=v0.20.2   # or whatever's latest
BASE=https://github.com/asdf-vm/asdf/releases/download
curl -fsSL "$BASE/${ASDF_VERSION}/asdf-${ASDF_VERSION}-linux-arm64.tar.gz" \
  | tar -xz -C ~/.local/bin asdf
asdf --version
```

(`~/.local/bin` is already on `PATH`, because the uv installer put it there.)

Add the shims dir to `PATH` in `~/.bashrc`, then open a new shell:

```shell
echo 'export PATH="${ASDF_DATA_DIR:-$HOME/.asdf}/shims:$PATH"' >> ~/.bashrc
```

asdf's python plugin builds CPython from source with `pyenv`'s
`python-build`, so install the build dependencies first:

```shell
sudo apt update
sudo apt install -y build-essential libssl-dev zlib1g-dev libbz2-dev \
  libreadline-dev libsqlite3-dev libncursesw5-dev xz-utils tk-dev \
  libxml2-dev libxmlsec1-dev libffi-dev liblzma-dev libzstd-dev
```

Then install the plugin and the pinned version (run from the repo so it
reads `.tool-versions`). Compiling on a Pi takes a while (roughly 20–40
minutes):

```shell
cd /home/pi/temp/sandbox/garmin
asdf plugin add python
asdf install          # installs everything listed in .tool-versions
python --version      # should match .tool-versions
```

- A Postgres database reachable from the Pi (local or hosted). SQLite also
  works via `CONN_STR`; the codebase uses SQLAlchemy/SQLModel and is
  agnostic about backend.

## 2. Clone and install dependencies

```shell
cd /home/pi/temp/sandbox
git clone git@github.com:pzelnip/garmin.git
cd garmin
uv sync
```

`uv sync` creates `.venv/` on asdf's Python and installs everything from
`uv.lock`. The wrapper script and Makefile expect `.venv/bin/python`. That
venv links to the real interpreter under `~/.asdf/installs/`, not to the
asdf shim, so cron and systemd don't need asdf on their `PATH`.

**Bumping Python:** edit `.tool-versions`, then run `asdf install`, then
`rm -rf .venv && uv sync` on each machine. Don't
`asdf uninstall` the old version until the venv has been rebuilt, because
the old venv still points at it.

## 3. Configure environment variables

Copy the example file and fill in the values:

```shell
cp .envrc.example .envrc
$EDITOR .envrc
```

Required variables:

- `GARMIN_EMAIL` / `GARMIN_PASSWORD` — Garmin Connect credentials.
- `CONN_STR` — SQLAlchemy connection string. Example for Postgres:
  `postgresql://user:password@host:5432/dbname`
- `HEALTHCHECKS_URL` — ping URL from the
  [healthchecks.io](https://healthchecks.io) check that monitors the cron
  job (see step 6).
- `DASHBOARD_PASSWORD` — password for the dashboard's login page. Login
  lasts 30 days or until "Log out". This keeps others on the home network
  out of the notes; it isn't internet-grade security (plain HTTP on the LAN).
- `DASHBOARD_SECRET_KEY` — signs the login cookie; any long random string,
  e.g. `python3 -c 'import secrets; print(secrets.token_hex(32))'`. Changing
  it logs out every device.

Without both of those the dashboard answers every request with a 503.

`.envrc` is gitignored. The wrapper script sources it directly (no `direnv`
required), so plain `export FOO=bar` lines are enough.

## 4. Initialize the database

The schema is created automatically on first run via SQLModel:

```shell
source .envrc
.venv/bin/python -c "import sys; sys.path.insert(0, 'src'); from db import _init_db; _init_db()"
```

Confirm with `./scripts/db_sess.sh` (opens a `psql` shell against `CONN_STR`)
— you should see the `daystats` table.

## 5. Smoke-test the script

```shell
.venv/bin/python src/garmin.py --auto
```

This pulls the last 7 days from Garmin and writes rows to `daystats`.
Re-running is idempotent: existing days are read from the DB rather than
re-fetched.

For backfilling a date range:

```shell
.venv/bin/python src/garmin.py --backfill 2024-01-01 2024-01-31
```

## 6. Set up healthchecks.io monitoring

1. Create a free account at <https://healthchecks.io>.
2. Create a new check (e.g. "garmin-daily"):
   - **Period**: 1 day
   - **Grace**: ~1 hour
3. Add a notification integration (email, Slack, ntfy — whatever).
4. Copy the ping URL (`https://hc-ping.com/<uuid>`) into `.envrc` as
   `HEALTHCHECKS_URL`.

## 7. Install the cron job

`scripts/run-garmin.sh` (in the repo, executable) sources `.envrc`, runs
`src/garmin.py --auto`, then pings `HEALTHCHECKS_URL` on success. If the
script fails, the ping doesn't fire and healthchecks.io alerts after the
grace period.

Open the user's crontab:

```shell
crontab -e
```

Add:

```shell
15 2 * * * /home/pi/temp/sandbox/garmin/scripts/run-garmin.sh >> /home/pi/temp/sandbox/garmin/cron.log 2>&1
```

This runs daily at 02:15 local time. Verify:

```shell
crontab -l
sudo systemctl status cron    # confirm the cron daemon is running
```

Test the wrapper interactively before waiting for cron:

```shell
/home/pi/temp/sandbox/garmin/scripts/run-garmin.sh
```

Check that healthchecks.io shows a green ping immediately after.

## 8. (Optional) Run the Flask dashboard

The dashboard at `/dashboard` reads from the same DB and serves
visualizations over LAN:

```shell
.venv/bin/python src/app.py
```

The server listens on `0.0.0.0:9329`. Browse to
`http://<pi-ip>:9329/dashboard` from any LAN device.

To keep it running, add a `systemd` unit or run under `tmux`/`screen`.
There's no production WSGI server configured — it's Werkzeug dev server,
which is fine for personal LAN use but should not be exposed to the
internet.

## Troubleshooting

- **`crontab` job runs but nothing happens**: cron has a minimal env. The
  wrapper handles this by sourcing `.envrc`. Make sure `.envrc` exists and
  is sourceable as plain bash (no `direnv`-only syntax like `dotenv` or
  `PATH_add`).
- **Garmin login fails**: Garmin sometimes requires MFA. The `garminconnect`
  library handles this via cached tokens — first login may need to be done
  interactively from the Pi.
- **Healthchecks not pinging despite successful run**: confirm
  `HEALTHCHECKS_URL` is exported (echo it after sourcing `.envrc`), and that
  the Pi has outbound HTTPS to `hc-ping.com`.
