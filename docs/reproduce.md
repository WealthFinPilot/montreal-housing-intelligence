# Reproduce it

Nothing below needs anything from the author: no server access, no credentials,
no data file. Every source is public; the APCIQ PDFs are downloaded from APCIQ's
own site into a git-ignored folder and never redistributed.

> **Note.** The project itself runs the server layout described further down,
> and every command here has been run against that database. The fully local
> layout uses the same Compose file and the same bootstrap scripts, but has not
> been executed end to end on a workstation.

### What you need

* Docker
* Python 3.12 or later (built and tested on 3.14.6)
* Git Bash, or any POSIX shell. On Windows, the scripts are written for Git Bash.

### 1. Clone and configure

```bash
git clone <this repository>
cd montreal-housing-intelligence
cp .env.example .env
```

Open `.env` and set two things:

```
POSTGRES_PASSWORD=<a long random string>
MHI_DB_PORT=5432
```

Generate the password with:

```bash
python -c "import secrets; print(secrets.token_urlsafe(32))"
```

`MHI_DB_PORT=5432` says "the database runs on this machine". Leave it commented
out only if you are using the SSH tunnel layout described further down.

`.env` is git-ignored and must never be committed.

### 2. Start the database

```bash
docker compose up -d
docker compose ps
```

Wait for `healthy`. On first start, the ten numbered scripts in `sql/bootstrap/`
create the schemas, the raw tables and the PostGIS extension. On a database that
already runs, `bash scripts/migrate.sh` applies the same files and refuses any
that changed after being applied.

The port mapping is `127.0.0.1:5432`, not `5432`. The database is bound to the
loopback interface and is unreachable from outside the machine. That single
prefix is the security model; do not remove it.

### 3. Install the Python environment

```bash
bash scripts/setup-venv.sh
```

Creates `.venv` with the exact versions in `requirements.lock.txt`. The commands
below use the Windows path `.venv/Scripts/python.exe`; on Linux or macOS it is
`.venv/bin/python`.

### 4. Load the sources — then load them again

```bash
.venv/Scripts/python.exe -m ingestion.bank_of_canada.run
.venv/Scripts/python.exe -m ingestion.statcan.run
.venv/Scripts/python.exe -m ingestion.montreal_open_data.run
.venv/Scripts/python.exe -m ingestion.apciq.run
```

The APCIQ step is the long one: it downloads 29 PDFs, about 183 MB, and parses
each page. On the project's two-vCPU server a full refresh takes about three
minutes from a cold cache.

Run any of them a second time. The report ends with:

```
loaded      : 0 inserted, 0 updated
```

**Nothing is inserted and nothing is rewritten on a repeat run.** That is not
kept by the script: each raw table declares the natural identity of an
observation as its primary key, so a buggy script *cannot* create a duplicate,
and a row is rewritten only when the source actually revised its value.

### 5. Build and test

```bash
bash scripts/dbt.sh build
```

Expect `PASS=353 ERROR=0`: 25 models, 7 seeds and 321 tests.

The Python suite runs separately — 179 tests, some of them against the real
tables inside a transaction that is always rolled back, so it leaves nothing
behind:

```bash
.venv/Scripts/python.exe -m pytest
```

Then prove the tests are worth something:

```bash
bash scripts/prove-quality-gate.sh
```

It corrupts one value in the raw layer, requires `dbt test` to fail and name the
test that caught it, repairs the row by re-running the ingestion, and requires
the tests to pass again. The repair is the point: it exercises the same path a
genuine source revision takes.

### 6. Connect Power BI

**[`powerbi/README.md`](../powerbi/README.md)** has the walkthrough, including the
settings that are not obvious: PostgreSQL connector, **Import** mode, **Encrypt
connection unchecked**, marts only, and one dimension split in two.
**[`powerbi/report-design.md`](../powerbi/report-design.md)** holds the four pages
and every DAX measure.

The report file itself is not in the repository: it holds APCIQ figures. See
[`docs/limitations.md`](limitations.md) section 4. The four pages it builds
are shown under [The report](report.md).

---

## The layout this project actually runs

The steps above put the database on your own machine. The project runs it on a
small server that also hosts unrelated production services, which changes two
things.

The container publishes on the **server** loopback, so the database is
unreachable from anywhere — deliberately, because that host has no firewall and
what protects it is that nothing listens on a public interface. A client on the
laptop reaches it through an SSH tunnel:

```bash
bash scripts/tunnel-start.sh     # 127.0.0.1:15432 here -> 127.0.0.1:5432 there
bash scripts/tunnel-status.sh
bash scripts/tunnel-stop.sh
```

`tunnel-start.sh` does not stop at "the port is open". It sends the first
message of the PostgreSQL protocol and checks the reply, because a tunnel can
happily forward to nowhere.

In that layout, leave `MHI_DB_PORT` at its default of 15432 and fill in
`VPS_HOST`, `VPS_USER` and `VPS_SSH_KEY` in `.env`.

---

## Automation

Every Monday at 10:00, Montreal time, n8n on that same server runs the three
sources that still publish, then one `dbt build`.
**[`n8n/README.md`](../n8n/README.md)** is the full account.

```bash
bash scripts/deploy-vps.sh          # ship the current commit, build the runner
bash scripts/vps-run.sh status      # read-only
bash scripts/vps-run.sh refresh     # three live sources, then one dbt build
```

* **The runner is a container** pinning Python to the version this project is
  developed on and installing from the lock file. The code is mounted
  **read-only**: the pipeline cannot rewrite its own source.
* **What gets deployed is `git archive HEAD`.** `.env` is untracked, so it cannot
  be shipped; a dirty tree is refused, so what runs is always a commit you can
  name.
* **The key n8n holds can do exactly one thing.** A forced command makes the
  server ignore whatever is asked and run one script, which matches the request
  against a six-word whitelist and never evaluates it.
* **A failure cannot look like a success.** n8n's SSH node reports a non-zero
  exit code as data, not as an error; a Code node turns it into one, which fires
  the alert.

Measured on the server: a full refresh takes **192 s** from a cold cache, a
`dbt build` alone **34 s**, and replaying all three sources inserts and updates
**zero rows**.
