# Log pipeline (Task 2)

Reads auth, web and firewall logs, converts each line into one common event format and stores the events in a local SQLite database.

**All log data here is made-up sample data.** The IPs are private or documentation-only addresses.

## Run it

Needs Python 3 only (no packages to install).

```bash
python3 pipeline.py run        # load sample_logs/ into events.db
python3 pipeline.py run -v     # also list the skipped line numbers
python3 generate_logs.py       # optional: recreate the sample logs
```

Options: `--logs DIR`, `--db FILE`, `--year YYYY`.

## Output

```
auth.log      loaded  100   skipped  3
web.log       loaded   40   skipped  2
firewall.log  loaded   40   skipped  2
TOTAL         loaded  180   skipped  7
database: events.db
```

**180 events loaded, 7 lines skipped.** The bad lines were added on purpose: garbage text, cut-off lines, an invalid IP, an impossible date, an empty line and non-UTF-8 bytes.

## Common event format

Table `events` (plus an automatic `id`):

| Field | Meaning |
|---|---|
| `time` | ISO 8601, UTC |
| `source_ip` | validated IP address |
| `user` | user name, or NULL if the log has none |
| `action` | `ssh_login`, `METHOD /path`, or `connect_port_N` |
| `status` | auth and web: `success` / `failure`; firewall: `allowed` / `blocked` |
| `source_file` | log file the event came from |

## One parsed event from each log type

**auth.log**
```
Dec 18 08:07:05 cowork-srv sshd[2169]: Accepted password for chen from 192.168.10.12 port 59960 ssh2
```
```json
{"time": "2026-12-18T08:07:05Z", "source_ip": "192.168.10.12", "user": "chen", "action": "ssh_login", "status": "success", "source_file": "auth.log"}
```

**web.log**
```
192.168.10.15 - chen [18/Dec/2026:08:06:03 +0000] "GET /rooms HTTP/1.1" 200 3825 "-" "Mozilla/5.0"
```
```json
{"time": "2026-12-18T08:06:03Z", "source_ip": "192.168.10.15", "user": "chen", "action": "GET /rooms", "status": "success", "source_file": "web.log"}
```

**firewall.log**
```
Dec 18 08:13:49 cowork-fw kernel: [UFW ALLOW] IN=eth0 OUT= SRC=192.168.10.11 DST=192.168.10.1 PROTO=TCP SPT=42805 DPT=80
```
```json
{"time": "2026-12-18T08:13:49Z", "source_ip": "192.168.10.11", "user": null, "action": "connect_port_80", "status": "allowed", "source_file": "firewall.log"}
```

## Check the database

```bash
python3 -c "import sqlite3; [print(r) for r in sqlite3.connect('events.db').execute('SELECT source_ip, COUNT(*) FROM events WHERE status=\"failure\" GROUP BY source_ip ORDER BY 2 DESC')]"
```

## Limits

- Syslog lines have no year (default 2026) and no time zone (assumed UTC).
- Only SSH password/publickey results are parsed from auth logs. Other valid sshd messages are counted as skipped.
- Each run replaces the database contents, so running twice does not duplicate events.
