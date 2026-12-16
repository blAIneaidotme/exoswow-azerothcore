# Web Interface for Server Control — historical reconciliation

- New Markdown `extracted_chats/Azerothcore/Web Interface for Server Control_6a5eb1e2-a360-83e8-9e37-e0502d95f59c.md` blob `8141225d2c384a31b5db2dbd228ee14b1951cb6c`; raw blob `5b54fe81d917921df980e0b260d5e8602c2da604`.
- Original Markdown `exported_chats/Web Interface for Server Control_6a5eb1e2-a360-83e8-9e37-e0502d95f59c.md` blob `0bfbde3479ebeb3f1577e68cccf3cf81debd1c53`; raw blob `4236e179c227b2ad51c575b570391137acce008d` in original repo.
- 61/61 new and 72/72 old Markdown entries matched raw node text; raw active/total nodes 159/159 new, 151/151 old; 151 shared IDs. Older tool/progress details retained in source.
- 48 new / 48 old fenced blocks; 48 distinct new / 48 distinct old. 0 older-exclusive distinct fenced blocks; 1 blocks withheld conservatively from public derivative. 0 additional raw file-generation payload leads. Screenshot binaries not recovered; no visual revalidation.

## Findings

User requested individual and mass start/stop plus restart/log/client control. First web dashboard created in a large shell block containing Python application and UI; local-only, wraps Realm Control instead of duplicating Docker logic. Initial Start All request appeared stuck although servers started; asynchronous task/status fix and persistent systemd user service verified by user outputs. Desktop launcher browser handler misrouted to Discover; direct browser launcher resolved. Gaming Mode launch concept not independently tested. User explicitly clarified Ultimate is an original module, not a concatenation of third-party mods. Addon archaeology/invention workflow (160 folders reported) and original economy addon name blAIneBazzar, smart target advisory concept (no autonomous protected actions). Preserve dashboard source/install/patch blocks; no third-party addon code or proprietary assets copied.

## Original repository comparison

Original blAIne Realm Control architecture is explicitly NOT_IMPLEMENTED; conversation provides operational user evidence for terminal/web prototype, not proof that all planned governance controls are implemented. Keep local control-plane trust boundary, no unrestricted Docker access from browser, authenticated/authorized local operations as required in future. Ultimate must be original; never treat existing module code as owner-authored.

## Standalone implementation leads

Message 8 block 1 is 33,027 characters, containing shell installer and realm_web.py application/UI. Message 14 block 1 patches execution/status; message 20 block 1 installs systemd user service. Message 54 block 1 contains addon inventory script. These are embedded historical artifacts retained in ordered blocks below (or exact source pointers if sanitization required), not new production releases.

## Recovered fenced artifacts, ordered

### new message 2, block 1

Raw node: `c6fdbd56-6362-417f-b0f4-c80097d5e4f4`. Local paths withheld where present.

```text
[local-project-path]
```

### new message 2, block 2

Raw node: `c6fdbd56-6362-417f-b0f4-c80097d5e4f4`. Local paths withheld where present.

```text
http://127.0.0.1:8765
```

### new message 2, block 3

Raw node: `c6fdbd56-6362-417f-b0f4-c80097d5e4f4`. Local paths withheld where present.

```text
┌──────────────────────────────────────────────────────────────┐
│ blAIne Realm Control                       System: HEALTHY    │
│ [Start All] [Stop All] [Restart All] [Refresh]               │
├──────────────────────────────────────────────────────────────┤
│ Shared Authserver                                            │
│ ● Running   Uptime 3h 42m   CPU 0.3%   RAM 82 MB             │
├──────────────────────────────────────────────────────────────┤
│ Vanilla      ● Running   0 Players   1.5 GB   [Stop] [Logs]  │
│ Faction Free ● Running   1 Player    1.4 GB   [Stop] [Logs]  │
│ Worgoblin    ● Running   0 Players   1.5 GB   [Stop] [Logs]  │
│ ARAC         ● Running   0 Players   1.4 GB   [Stop] [Logs]  │
│ Ultimate     ● Running   0 Players   1.5 GB   [Stop] [Logs]  │
├──────────────────────────────────────────────────────────────┤
│ Selected Realm: Worgoblin                                    │
│ Command: [ server info                               ] [Run] │
│                                                              │
│ Result                                                       │
│ AzerothCore rev...                                           │
│ Players online: 0                                            │
├──────────────────────────────────────────────────────────────┤
│ Live Log                                                     │
│ [worldserver output streams here...]                         │
└──────────────────────────────────────────────────────────────┘
```

### new message 2, block 4

Raw node: `c6fdbd56-6362-417f-b0f4-c80097d5e4f4`. Withheld possible credential, private identifier, executable-patch or encoded material. Exact source retained.


### new message 2, block 5

Raw node: `c6fdbd56-6362-417f-b0f4-c80097d5e4f4`. Local paths withheld where present.

```text
Web dashboard
      ↓
Realm Control v3.1.1
      ↓
Docker Compose / containers / client launcher
```

### new message 6, block 1

Raw node: `c20066d4-ef5f-4973-b46f-be8e2b356fff`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN REALM CONTROL INTERFACE AUDIT"
  echo "================================================================"

  CONTROL="[local-home-path]"

  echo
  echo "== Installed controller =="
  ls -l "$CONTROL"
  head -n 12 "$CONTROL"

  echo
  echo "== Help output =="
  "$CONTROL" --help 2>&1 || true

  echo
  echo "== Command and action definitions =="
  grep -nEi \
    'start|stop|restart|status|logs|launch|authserver|worldserver|case |--[a-z]' \
    "$CONTROL" | head -n 260

  echo
  echo "================================================================"
  echo "END REALM CONTROL INTERFACE AUDIT"
  echo "================================================================"
}
```

### new message 8, block 1

Raw node: `248e7a40-e99d-4377-858f-eb29040680fd`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN REALM WEB DASHBOARD INSTALL"
  echo "================================================================"

  APP_DIR="[local-project-path]"
  APP="$APP_DIR/realm_web.py"
  PID_FILE="$APP_DIR/realm-web.pid"
  LOG_FILE="$APP_DIR/realm-web.log"

  mkdir -p "$APP_DIR"

  cat > "$APP" <<'PY'
#!/usr/bin/env python3

import datetime
import json
import os
import shlex
import shutil
import subprocess
import threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
from urllib.parse import parse_qs, urlparse

HOST = os.environ.get("BLAINE_REALM_WEB_HOST", "127.0.0.1")
PORT = int(os.environ.get("BLAINE_REALM_WEB_PORT", "8765"))

CONTROLLER = os.environ.get(
    "BLAINE_REALM_CONTROL",
    "[local-home-path]",
)

DOCKER = os.environ.get("BLAINE_DOCKER_BIN", "[local-home-path]")
if not os.path.isfile(DOCKER) or not os.access(DOCKER, os.X_OK):
    DOCKER = shutil.which("docker") or "docker"

REALMS = [
    ("vanilla-wotlk", "Vanilla WotLK", 1, 8085),
    ("faction-free", "Faction Free", 2, 8086),
    ("wargoblin", "Worgoblin", 3, 8087),
    ("arac", "ARAC", 4, 8088),
    ("ultimate", "Ultimate", 5, 8089),
]

REALM_SLUGS = {realm[0] for realm in REALMS}
LOG_TARGETS = {"worldserver", "database", "authserver"}

ACTION_LOCK = threading.Lock()


def run_process(command, timeout=300):
    try:
        completed = subprocess.run(
            command,
            stdout=subprocess.PIPE,
            stderr=subprocess.STDOUT,
            text=True,
            timeout=timeout,
            check=False,
            env=os.environ.copy(),
        )
        return {
            "ok": completed.returncode == 0,
            "returncode": completed.returncode,
            "output": completed.stdout.rstrip(),
        }
    except subprocess.TimeoutExpired as exc:
        output = exc.stdout or ""
        if isinstance(output, bytes):
            output = output.decode("utf-8", errors="replace")

        return {
            "ok": False,
            "returncode": 124,
            "output": f"{output}\nOperation timed out.".strip(),
        }
    except Exception as exc:
        return {
            "ok": False,
            "returncode": 1,
            "output": f"{type(exc).__name__}: {exc}",
        }


def run_controller(arguments, timeout=300):
    return run_process([CONTROLLER, *arguments], timeout=timeout)


def inspect_container(container):
    template = (
        "{{.State.Status}}|"
        "{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}|"
        "{{.State.StartedAt}}|"
        "{{.RestartCount}}"
    )

    result = run_process(
        [DOCKER, "inspect", "--format", template, container],
        timeout=15,
    )

    if not result["ok"] or not result["output"]:
        return {
            "container": container,
            "exists": False,
            "status": "missing",
            "health": "none",
            "started_at": None,
            "restart_count": 0,
        }

    parts = result["output"].split("|", 3)
    while len(parts) < 4:
        parts.append("")

    try:
        restart_count = int(parts[3])
    except ValueError:
        restart_count = 0

    return {
        "container": container,
        "exists": True,
        "status": parts[0] or "unknown",
        "health": parts[1] or "none",
        "started_at": parts[2] or None,
        "restart_count": restart_count,
    }


def get_stats(containers):
    stats = {}

    if not containers:
        return stats

    result = run_process(
        [
            DOCKER,
            "stats",
            "--no-stream",
            "--format",
            "{{json .}}",
            *containers,
        ],
        timeout=30,
    )

    if not result["output"]:
        return stats

    for line in result["output"].splitlines():
        try:
            item = json.loads(line)
        except json.JSONDecodeError:
            continue

        name = item.get("Name") or item.get("Container")
        if not name:
            continue

        stats[name] = {
            "cpu": item.get("CPUPerc", "—"),
            "memory": item.get("MemUsage", "—"),
            "memory_percent": item.get("MemPerc", "—"),
            "network": item.get("NetIO", "—"),
            "block_io": item.get("BlockIO", "—"),
            "pids": item.get("PIDs", "—"),
        }

    return stats


def effective_state(info):
    status = info.get("status", "missing")
    health = info.get("health", "none")

    if status == "running":
        if health == "starting":
            return "starting"
        if health == "unhealthy":
            return "unhealthy"
        return "running"

    if status == "restarting":
        return "restarting"

    if status in {"created", "paused", "removing", "dead", "exited"}:
        return "stopped"

    return status


def build_status():
    realm_records = []
    all_container_info = {}

    shared_db_name = "blaine-ac-vanilla-wotlk-database"
    shared_auth_name = "blaine-ac-vanilla-wotlk-authserver"

    relevant_names = {shared_db_name, shared_auth_name}

    for slug, _name, _realm_id, _port in REALMS:
        relevant_names.add(f"blaine-ac-{slug}-database")
        relevant_names.add(f"blaine-ac-{slug}-worldserver")

    for container in sorted(relevant_names):
        all_container_info[container] = inspect_container(container)

    running = [
        name
        for name, info in all_container_info.items()
        if info["status"] == "running"
    ]

    runtime_stats = get_stats(running)

    for info in all_container_info.values():
        info["state"] = effective_state(info)
        info["stats"] = runtime_stats.get(info["container"], {})

    for slug, display_name, realm_id, port in REALMS:
        world_name = f"blaine-ac-{slug}-worldserver"
        database_name = f"blaine-ac-{slug}-database"

        realm_records.append(
            {
                "slug": slug,
                "name": display_name,
                "id": realm_id,
                "port": port,
                "worldserver": all_container_info[world_name],
                "database": all_container_info[database_name],
            }
        )

    shared = {
        "authserver": all_container_info[shared_auth_name],
        "database": all_container_info[shared_db_name],
    }

    return {
        "ok": True,
        "generated_at": datetime.datetime.now(
            datetime.timezone.utc
        ).isoformat(),
        "controller": CONTROLLER,
        "controller_version": run_controller(["--version"], timeout=10)["output"],
        "shared": shared,
        "realms": realm_records,
    }


def parse_management_command(command_text):
    try:
        tokens = shlex.split(command_text)
    except ValueError as exc:
        return None, f"Command parsing error: {exc}"

    if not tokens:
        return None, "Enter a management command."

    first = tokens[0].lower()
    if first.startswith("--"):
        first = first[2:]

    aliases = {
        "status": "status",
        "start-all": "start-all",
        "startall": "start-all",
        "stop-all": "stop-all",
        "stopall": "stop-all",
        "start": "start",
        "stop": "stop",
        "restart": "restart",
        "launch": "launch",
        "start-and-launch": "start-and-launch",
        "logs": "logs",
        "help": "help",
    }

    command = aliases.get(first)
    if not command:
        return None, (
            "Unsupported management command. Use help to see the allowed commands."
        )

    if command == "help":
        return ["help"], None

    if command == "status":
        if len(tokens) != 1:
            return None, "Usage: status"
        return ["--status"], None

    if command in {"start-all", "stop-all"}:
        if len(tokens) != 1:
            return None, f"Usage: {command}"
        return [f"--{command}"], None

    if command in {"start", "stop", "restart", "launch", "start-and-launch"}:
        if len(tokens) != 2:
            return None, f"Usage: {command} <realm-slug>"

        realm = tokens[1].lower()
        if realm not in REALM_SLUGS:
            return None, f"Unknown realm slug: {realm}"

        return [f"--{command}", realm], None

    if command == "logs":
        if len(tokens) not in {2, 3}:
            return None, "Usage: logs <realm-slug> [worldserver|database|authserver]"

        realm = tokens[1].lower()
        target = tokens[2].lower() if len(tokens) == 3 else "worldserver"

        if realm not in REALM_SLUGS:
            return None, f"Unknown realm slug: {realm}"

        if target not in LOG_TARGETS:
            return None, f"Unknown log target: {target}"

        return ["--logs", realm, target], None

    return None, "Unsupported command."


HELP_TEXT = """Allowed management commands:

status
start-all
stop-all
start <realm-slug>
stop <realm-slug>
restart <realm-slug>
launch <realm-slug>
start-and-launch <realm-slug>
logs <realm-slug> [worldserver|database|authserver]

Realm slugs:
  vanilla-wotlk
  faction-free
  wargoblin
  arac
  ultimate

This field deliberately accepts Realm Control management commands only.
It does not execute arbitrary Linux shell commands.
"""


HTML = r"""<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>blAIne Realm Control</title>
<style>
:root {
  color-scheme: dark;
  --background: #0b0f15;
  --panel: #141a23;
  --panel-2: #1a2230;
  --border: #2b3647;
  --text: #edf2f7;
  --muted: #98a6b8;
  --green: #45d483;
  --yellow: #f5c451;
  --red: #ef6262;
  --blue: #67a8ff;
  --button: #263247;
  --button-hover: #34445f;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background:
    radial-gradient(circle at top right, #152138 0, transparent 38rem),
    var(--background);
  color: var(--text);
  font-family: Inter, ui-sans-serif, system-ui, sans-serif;
}

main {
  width: min(1500px, calc(100% - 32px));
  margin: 24px auto 50px;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 24px;
  margin-bottom: 22px;
}

h1 {
  margin: 0;
  font-size: clamp(1.8rem, 3vw, 2.7rem);
}

.subtitle {
  color: var(--muted);
  margin-top: 6px;
}

.header-status {
  text-align: right;
  color: var(--muted);
}

.toolbar,
.panel {
  background: rgba(20, 26, 35, 0.94);
  border: 1px solid var(--border);
  border-radius: 14px;
  box-shadow: 0 14px 45px rgba(0, 0, 0, 0.22);
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  padding: 14px;
  margin-bottom: 18px;
}

button,
select,
input {
  font: inherit;
}

button {
  border: 1px solid #3a4961;
  background: var(--button);
  color: var(--text);
  padding: 9px 13px;
  border-radius: 8px;
  cursor: pointer;
  font-weight: 650;
}

button:hover:not(:disabled) {
  background: var(--button-hover);
}

button:disabled {
  cursor: not-allowed;
  opacity: 0.42;
}

button.primary {
  border-color: #3472c9;
  background: #24599f;
}

button.danger {
  border-color: #944141;
  background: #762f36;
}

button.success {
  border-color: #318253;
  background: #24663f;
}

.panel {
  padding: 18px;
  margin-bottom: 18px;
}

.panel h2 {
  margin: 0 0 14px;
  font-size: 1.15rem;
}

.shared-grid,
.realm-grid {
  display: grid;
  gap: 12px;
}

.shared-grid {
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}

.shared-card,
.realm-card {
  background: var(--panel-2);
  border: 1px solid var(--border);
  border-radius: 11px;
  padding: 15px;
}

.realm-grid {
  grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
}

.realm-card {
  display: flex;
  flex-direction: column;
  gap: 13px;
}

.realm-heading {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 14px;
}

.realm-heading h3 {
  margin: 0;
  font-size: 1.18rem;
}

.realm-meta {
  color: var(--muted);
  margin-top: 3px;
  font-size: 0.88rem;
}

.state {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  border-radius: 999px;
  padding: 5px 9px;
  background: #202938;
  font-size: 0.82rem;
  font-weight: 750;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.state::before {
  content: "";
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--muted);
}

.state.running::before {
  background: var(--green);
  box-shadow: 0 0 10px rgba(69, 212, 131, 0.65);
}

.state.starting::before,
.state.restarting::before {
  background: var(--yellow);
  box-shadow: 0 0 10px rgba(245, 196, 81, 0.65);
}

.state.unhealthy::before {
  background: var(--red);
}

.state.stopped::before,
.state.exited::before,
.state.missing::before {
  background: #768397;
}

.stats {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 9px;
}

.stat {
  border: 1px solid #2b3749;
  background: #111722;
  border-radius: 8px;
  padding: 9px;
}

.stat-label {
  color: var(--muted);
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 0.04em;
}

.stat-value {
  margin-top: 3px;
  font-weight: 700;
  overflow-wrap: anywhere;
}

.controls {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.command-row {
  display: grid;
  grid-template-columns: 180px 1fr auto;
  gap: 9px;
}

select,
input {
  width: 100%;
  border: 1px solid #39465a;
  background: #0f151f;
  color: var(--text);
  border-radius: 8px;
  padding: 10px;
}

pre {
  min-height: 150px;
  max-height: 440px;
  overflow: auto;
  white-space: pre-wrap;
  overflow-wrap: anywhere;
  margin: 14px 0 0;
  border: 1px solid #2d394c;
  border-radius: 9px;
  background: #090d13;
  padding: 14px;
  color: #d9e2ee;
  font-family: "Cascadia Mono", "Liberation Mono", monospace;
  line-height: 1.42;
}

.small {
  color: var(--muted);
  font-size: 0.84rem;
}

.busy-banner {
  display: none;
  padding: 10px 13px;
  margin-bottom: 18px;
  border-radius: 9px;
  border: 1px solid #6f5f2e;
  background: #332b16;
  color: #ffe49a;
}

.busy-banner.visible {
  display: block;
}

@media (max-width: 760px) {
  header {
    align-items: flex-start;
    flex-direction: column;
  }

  .header-status {
    text-align: left;
  }

  .command-row {
    grid-template-columns: 1fr;
  }

  .realm-grid {
    grid-template-columns: 1fr;
  }
}
</style>
</head>
<body>
<main>
  <header>
    <div>
      <h1>blAIne Realm Control</h1>
      <div class="subtitle">AzerothCore multi-realm operations dashboard</div>
    </div>
    <div class="header-status">
      <div id="controllerVersion">Loading controller…</div>
      <div id="lastRefresh">Status has not refreshed yet.</div>
    </div>
  </header>

  <div id="busyBanner" class="busy-banner">
    An operation is running. Controls are temporarily locked.
  </div>

  <section class="toolbar">
    <button class="success" onclick="performAction('start-all')">
      Start All
    </button>
    <button class="danger" onclick="confirmStopAll()">
      Stop All
    </button>
    <button onclick="refreshStatus()">Refresh Status</button>
  </section>

  <section class="panel">
    <h2>Shared Services</h2>
    <div id="sharedServices" class="shared-grid"></div>
  </section>

  <section class="panel">
    <h2>Realms</h2>
    <div id="realms" class="realm-grid"></div>
  </section>

  <section class="panel">
    <h2>Management Command</h2>
    <div class="command-row">
      <select id="commandRealm" onchange="syncCommandExample()">
        <option value="vanilla-wotlk">Vanilla WotLK</option>
        <option value="faction-free">Faction Free</option>
        <option value="wargoblin">Worgoblin</option>
        <option value="arac">ARAC</option>
        <option value="ultimate">Ultimate</option>
      </select>
      <input
        id="commandInput"
        value="status"
        placeholder="Example: restart wargoblin"
        onkeydown="commandKeydown(event)"
      >
      <button class="primary" onclick="runManagementCommand()">Run</button>
    </div>
    <div class="small" style="margin-top:9px">
      Realm Control commands only. Type <strong>help</strong> for the allowlist.
    </div>
    <pre id="commandOutput">Ready.</pre>
  </section>

  <section class="panel">
    <h2>Recent Logs</h2>
    <div class="command-row">
      <select id="logRealm">
        <option value="vanilla-wotlk">Vanilla WotLK</option>
        <option value="faction-free">Faction Free</option>
        <option value="wargoblin">Worgoblin</option>
        <option value="arac">ARAC</option>
        <option value="ultimate">Ultimate</option>
      </select>
      <select id="logTarget">
        <option value="worldserver">Worldserver</option>
        <option value="database">Database</option>
        <option value="authserver">Shared Authserver</option>
      </select>
      <button onclick="loadSelectedLogs()">Load Logs</button>
    </div>
    <pre id="logOutput">Select a realm and log target.</pre>
  </section>
</main>

<script>
let latestStatus = null;
let operationBusy = false;

function escapeHtml(value) {
  return String(value ?? "")
    .replaceAll("&", "&amp;")
    .replaceAll("<", "&lt;")
    .replaceAll(">", "&gt;")
    .replaceAll('"', "&quot;")
    .replaceAll("'", "&#039;");
}

function stateLabel(info) {
  return info?.state || info?.status || "unknown";
}

function stateClass(info) {
  return stateLabel(info).toLowerCase().replaceAll(" ", "-");
}

function uptime(startedAt, status) {
  if (status !== "running" || !startedAt) return "—";

  const start = new Date(startedAt);
  if (Number.isNaN(start.getTime())) return "—";

  let seconds = Math.max(0, Math.floor((Date.now() - start.getTime()) / 1000));
  const days = Math.floor(seconds / 86400);
  seconds %= 86400;
  const hours = Math.floor(seconds / 3600);
  seconds %= 3600;
  const minutes = Math.floor(seconds / 60);

  if (days > 0) return `${days}d ${hours}h ${minutes}m`;
  if (hours > 0) return `${hours}h ${minutes}m`;
  return `${minutes}m`;
}

function statBlock(label, value) {
  return `
    <div class="stat">
      <div class="stat-label">${escapeHtml(label)}</div>
      <div class="stat-value">${escapeHtml(value || "—")}</div>
    </div>
  `;
}

function sharedCard(title, info) {
  const stats = info.stats || {};
  return `
    <article class="shared-card">
      <div class="realm-heading">
        <div>
          <h3>${escapeHtml(title)}</h3>
          <div class="realm-meta">${escapeHtml(info.container)}</div>
        </div>
        <span class="state ${stateClass(info)}">${escapeHtml(stateLabel(info))}</span>
      </div>
      <div class="stats" style="margin-top:13px">
        ${statBlock("CPU", stats.cpu)}
        ${statBlock("Memory", stats.memory)}
        ${statBlock("Uptime", uptime(info.started_at, info.status))}
        ${statBlock("Restarts", info.restart_count)}
      </div>
    </article>
  `;
}

function realmCard(realm) {
  const world = realm.worldserver;
  const database = realm.database;
  const stats = world.stats || {};
  const running = world.status === "running";
  const stopped = ["stopped", "exited", "missing", "dead"].includes(world.state);

  return `
    <article class="realm-card">
      <div class="realm-heading">
        <div>
          <h3>${escapeHtml(realm.name)}</h3>
          <div class="realm-meta">
            Realm ${escapeHtml(realm.id)} · Port ${escapeHtml(realm.port)}
          </div>
        </div>
        <span class="state ${stateClass(world)}">${escapeHtml(stateLabel(world))}</span>
      </div>

      <div class="stats">
        ${statBlock("CPU", stats.cpu)}
        ${statBlock("Memory", stats.memory)}
        ${statBlock("Uptime", uptime(world.started_at, world.status))}
        ${statBlock("World Restarts", world.restart_count)}
        ${statBlock("Database", stateLabel(database))}
        ${statBlock("Health", world.health === "none" ? "not configured" : world.health)}
      </div>

      <div class="controls">
        <button
          class="success"
          onclick="performAction('start', '${realm.slug}')"
          ${(!stopped || operationBusy) ? "disabled" : ""}
        >Start</button>

        <button
          class="danger"
          onclick="performAction('stop', '${realm.slug}')"
          ${(!running || operationBusy) ? "disabled" : ""}
        >Stop</button>

        <button
          onclick="performAction('restart', '${realm.slug}')"
          ${(!running || operationBusy) ? "disabled" : ""}
        >Restart</button>

        <button
          onclick="loadLogs('${realm.slug}', 'worldserver')"
          ${operationBusy ? "disabled" : ""}
        >Logs</button>

        <button
          onclick="performAction('launch', '${realm.slug}')"
          ${operationBusy ? "disabled" : ""}
        >Launch Client</button>
      </div>
    </article>
  `;
}

function renderStatus(data) {
  latestStatus = data;

  document.getElementById("controllerVersion").textContent =
    data.controller_version || "Realm Control";

  document.getElementById("lastRefresh").textContent =
    `Last refresh: ${new Date().toLocaleTimeString()}`;

  document.getElementById("sharedServices").innerHTML =
    sharedCard("Shared Authentication", data.shared.authserver) +
    sharedCard("Vanilla Shared Database", data.shared.database);

  document.getElementById("realms").innerHTML =
    data.realms.map(realmCard).join("");
}

function setBusy(busy) {
  operationBusy = busy;
  document.getElementById("busyBanner").classList.toggle("visible", busy);

  document.querySelectorAll("button").forEach(button => {
    if (busy) button.disabled = true;
  });

  if (!busy && latestStatus) {
    renderStatus(latestStatus);
  }
}

async function refreshStatus() {
  try {
    const response = await fetch("/api/status", {cache: "no-store"});
    const data = await response.json();

    if (!response.ok || !data.ok) {
      throw new Error(data.output || data.error || "Status request failed.");
    }

    renderStatus(data);
  } catch (error) {
    document.getElementById("commandOutput").textContent =
      `Status error:\n${error}`;
  }
}

async function performAction(action, realm = null) {
  if (operationBusy) return;

  setBusy(true);

  const label = realm ? `${action} ${realm}` : action;
  document.getElementById("commandOutput").textContent =
    `Running: ${label}\n`;

  try {
    const response = await fetch("/api/action", {
      method: "POST",
      headers: {"Content-Type": "application/json"},
      body: JSON.stringify({action, realm}),
    });

    const data = await response.json();

    document.getElementById("commandOutput").textContent =
      `${data.ok ? "SUCCESS" : "FAILED"}: ${label}\n\n` +
      (data.output || "(No command output)");

    await refreshStatus();
  } catch (error) {
    document.getElementById("commandOutput").textContent =
      `Request error:\n${error}`;
  } finally {
    setBusy(false);
  }
}

function confirmStopAll() {
  const confirmed = window.confirm(
    "Stop all five worldservers, all databases, and the shared authserver?"
  );

  if (confirmed) performAction("stop-all");
}

async function runManagementCommand() {
  if (operationBusy) return;

  const command = document.getElementById("commandInput").value.trim();
  if (!command) return;

  setBusy(true);
  document.getElementById("commandOutput").textContent =
    `Running management command:\n${command}\n\n`;

  try {
    const response = await fetch("/api/command", {
      method: "POST",
      headers: {"Content-Type": "application/json"},
      body: JSON.stringify({command}),
    });

    const data = await response.json();

    document.getElementById("commandOutput").textContent =
      `${data.ok ? "SUCCESS" : "FAILED"}\n\n` +
      (data.output || "(No command output)");

    await refreshStatus();
  } catch (error) {
    document.getElementById("commandOutput").textContent =
      `Request error:\n${error}`;
  } finally {
    setBusy(false);
  }
}

function commandKeydown(event) {
  if (event.key === "Enter") {
    event.preventDefault();
    runManagementCommand();
  }
}

function syncCommandExample() {
  const realm = document.getElementById("commandRealm").value;
  document.getElementById("commandInput").value = `status`;
  document.getElementById("logRealm").value = realm;
}

async function loadLogs(realm, target) {
  document.getElementById("logRealm").value = realm;
  document.getElementById("logTarget").value = target;
  document.getElementById("logOutput").textContent =
    `Loading ${target} logs for ${realm}…`;

  try {
    const url =
      `/api/logs?realm=${encodeURIComponent(realm)}` +
      `&target=${encodeURIComponent(target)}`;

    const response = await fetch(url, {cache: "no-store"});
    const data = await response.json();

    document.getElementById("logOutput").textContent =
      data.output || "(No log output)";
  } catch (error) {
    document.getElementById("logOutput").textContent =
      `Log request error:\n${error}`;
  }
}

function loadSelectedLogs() {
  loadLogs(
    document.getElementById("logRealm").value,
    document.getElementById("logTarget").value
  );
}

refreshStatus();
setInterval(() => {
  if (!operationBusy) refreshStatus();
}, 8000);
</script>
</body>
</html>
"""


class RealmRequestHandler(BaseHTTPRequestHandler):
    server_version = "blAIneRealmWeb/0.1.0"

    def log_message(self, fmt, *args):
        timestamp = datetime.datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        print(f"[{timestamp}] {self.address_string()} {fmt % args}", flush=True)

    def send_json(self, payload, status=200):
        body = json.dumps(payload, indent=2).encode("utf-8")

        self.send_response(status)
        self.send_header("Content-Type", "application/json; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def send_html(self, content):
        body = content.encode("utf-8")

        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.send_header("Cache-Control", "no-store")
        self.end_headers()
        self.wfile.write(body)

    def read_json_body(self):
        try:
            length = int(self.headers.get("Content-Length", "0"))
        except ValueError:
            length = 0

        if length <= 0 or length > 65536:
            return {}

        raw = self.rfile.read(length)

        try:
            return json.loads(raw.decode("utf-8"))
        except (UnicodeDecodeError, json.JSONDecodeError):
            return {}

    def do_GET(self):
        parsed = urlparse(self.path)

        if parsed.path == "/":
            self.send_html(HTML)
            return

        if parsed.path == "/favicon.ico":
            self.send_response(204)
            self.end_headers()
            return

        if parsed.path == "/api/status":
            try:
                self.send_json(build_status())
            except Exception as exc:
                self.send_json(
                    {
                        "ok": False,
                        "error": f"{type(exc).__name__}: {exc}",
                    },
                    status=500,
                )
            return

        if parsed.path == "/api/logs":
            query = parse_qs(parsed.query)
            realm = query.get("realm", [""])[0]
            target = query.get("target", ["worldserver"])[0]

            if realm not in REALM_SLUGS:
                self.send_json(
                    {"ok": False, "output": f"Unknown realm: {realm}"},
                    status=400,
                )
                return

            if target not in LOG_TARGETS:
                self.send_json(
                    {"ok": False, "output": f"Unknown log target: {target}"},
                    status=400,
                )
                return

            result = run_controller(
                ["--logs", realm, target],
                timeout=45,
            )
            self.send_json(result, status=200 if result["ok"] else 500)
            return

        self.send_json(
            {"ok": False, "error": "Not found"},
            status=404,
        )

    def do_POST(self):
        parsed = urlparse(self.path)
        payload = self.read_json_body()

        if parsed.path == "/api/action":
            action = str(payload.get("action", "")).strip().lower()
            realm = payload.get("realm")
            realm = str(realm).strip().lower() if realm is not None else None

            command = None

            if action == "start-all":
                command = ["--start-all"]
            elif action == "stop-all":
                command = ["--stop-all"]
            elif action in {
                "start",
                "stop",
                "restart",
                "launch",
                "start-and-launch",
            }:
                if realm not in REALM_SLUGS:
                    self.send_json(
                        {"ok": False, "output": f"Unknown realm: {realm}"},
                        status=400,
                    )
                    return
                command = [f"--{action}", realm]

            if command is None:
                self.send_json(
                    {"ok": False, "output": f"Unsupported action: {action}"},
                    status=400,
                )
                return

            if not ACTION_LOCK.acquire(blocking=False):
                self.send_json(
                    {
                        "ok": False,
                        "output": "Another server operation is already running.",
                    },
                    status=409,
                )
                return

            try:
                result = run_controller(command, timeout=600)
            finally:
                ACTION_LOCK.release()

            self.send_json(result, status=200 if result["ok"] else 500)
            return

        if parsed.path == "/api/command":
            command_text = str(payload.get("command", "")).strip()
            command, error = parse_management_command(command_text)

            if error:
                self.send_json(
                    {"ok": False, "output": error},
                    status=400,
                )
                return

            if command == ["help"]:
                self.send_json(
                    {
                        "ok": True,
                        "returncode": 0,
                        "output": HELP_TEXT,
                    }
                )
                return

            if not ACTION_LOCK.acquire(blocking=False):
                self.send_json(
                    {
                        "ok": False,
                        "output": "Another server operation is already running.",
                    },
                    status=409,
                )
                return

            try:
                result = run_controller(command, timeout=600)
            finally:
                ACTION_LOCK.release()

            self.send_json(result, status=200 if result["ok"] else 500)
            return

        self.send_json(
            {"ok": False, "error": "Not found"},
            status=404,
        )


def main():
    if not os.path.isfile(CONTROLLER):
        raise SystemExit(f"Realm Control was not found: {CONTROLLER}")

    server = ThreadingHTTPServer((HOST, PORT), RealmRequestHandler)

    print(
        f"blAIne Realm Web listening at http://{HOST}:{PORT}",
        flush=True,
    )
    print(f"Controller: {CONTROLLER}", flush=True)
    print(f"Docker: {DOCKER}", flush=True)

    try:
        server.serve_forever()
    except KeyboardInterrupt:
        pass
    finally:
        server.server_close()


if __name__ == "__main__":
    main()
PY

  chmod 750 "$APP"

  echo
  echo "== Validate Python application =="
  python3 -m py_compile "$APP"

  echo
  echo "== Stop prior prototype process, if present =="
  if [[ -f "$PID_FILE" ]]; then
    OLD_PID="$(cat "$PID_FILE" 2>/dev/null || true)"
    if [[ "$OLD_PID" =~ ^[0-9]+$ ]]; then
      kill "$OLD_PID" 2>/dev/null || true
      sleep 1
    fi
    rm -f "$PID_FILE"
  fi

  echo
  echo "== Start dashboard =="
  nohup python3 "$APP" >"$LOG_FILE" 2>&1 &
  NEW_PID=$!
  printf '%s\n' "$NEW_PID" > "$PID_FILE"

  sleep 2

  echo "PID: $NEW_PID"
  echo "URL: http://127.0.0.1:8765"
  echo "Log: $LOG_FILE"

  echo
  echo "== Verify process =="
  ps -p "$NEW_PID" -o pid=,stat=,etime=,command=

  echo
  echo "== Verify HTTP status endpoint =="
  curl -fsS http://127.0.0.1:8765/api/status |
    python3 -m json.tool |
    head -n 120

  echo
  echo "== Open dashboard =="
  xdg-open http://127.0.0.1:8765 >/dev/null 2>&1 || true

  echo
  echo "================================================================"
  echo "END REALM WEB DASHBOARD INSTALL"
  echo "================================================================"
}
```

### new message 12, block 1

Raw node: `7967be4d-675e-4677-9ffa-c94de80b2e0a`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN REALM WEB START-ALL DIAGNOSTIC"
  echo "================================================================"

  APP_DIR="[local-project-path]"
  PID_FILE="$APP_DIR/realm-web.pid"
  WEB_PID="$(cat "$PID_FILE" 2>/dev/null || true)"

  echo
  echo "== Dashboard process tree =="
  if [[ "$WEB_PID" =~ ^[0-9]+$ ]]; then
    ps -o pid,ppid,stat,etime,wchan:28,command \
      --forest \
      -p "$WEB_PID" \
      $(pgrep -P "$WEB_PID" 2>/dev/null || true) \
      $(pgrep -f 'blaine-realm-control|docker compose|docker start' 2>/dev/null || true) \
      2>/dev/null || true
  else
    echo "No valid dashboard PID found."
  fi

  echo
  echo "== Dashboard log =="
  tail -n 160 "$APP_DIR/realm-web.log" 2>&1 || true

  echo
  echo "== Active Realm Control processes =="
  pgrep -af 'blaine-realm-control|docker compose|docker start|docker inspect' || true

  echo
  echo "== Current container states =="
  [local-home-path] ps -a \
    --filter 'name=blaine-ac-' \
    --format 'table {{.Names}}\t{{.Status}}' \
    2>&1 || true

  echo
  echo "================================================================"
  echo "END REALM WEB START-ALL DIAGNOSTIC"
  echo "================================================================"
}
```

### new message 14, block 1

Raw node: `50b97dbc-a0b7-427d-aabe-835340495046`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN REALM WEB LIVE-STATUS FIX"
  echo "================================================================"

  APP_DIR="[local-project-path]"
  APP="$APP_DIR/realm_web.py"
  PID_FILE="$APP_DIR/realm-web.pid"
  LOG_FILE="$APP_DIR/realm-web.log"

  python3 - <<'PY'
from pathlib import Path

path = Path(
    "[local-project-path]"
    "private/control-web/realm_web.py"
)

text = path.read_text(encoding="utf-8")

old_busy = '''function setBusy(busy) {
  operationBusy = busy;
  document.getElementById("busyBanner").classList.toggle("visible", busy);

  document.querySelectorAll("button").forEach(button => {
    if (busy) button.disabled = true;
  });

  if (!busy && latestStatus) {
    renderStatus(latestStatus);
  }
}'''

new_busy = '''function setBusy(busy) {
  operationBusy = busy;

  const banner = document.getElementById("busyBanner");
  banner.classList.toggle("visible", busy);
  banner.textContent = busy
    ? "A server operation is running. Live status continues updating below."
    : "";

  document.querySelectorAll("button").forEach(button => {
    button.disabled = busy;
  });

  if (latestStatus) {
    renderStatus(latestStatus);
  }
}'''

old_poll = '''setInterval(() => {
  if (!operationBusy) refreshStatus();
}, 8000);'''

new_poll = '''setInterval(() => {
  refreshStatus();
}, 3000);'''

if old_busy not in text:
    raise SystemExit("ERROR: setBusy function was not found exactly as expected.")

if old_poll not in text:
    raise SystemExit("ERROR: status polling block was not found exactly as expected.")

text = text.replace(old_busy, new_busy, 1)
text = text.replace(old_poll, new_poll, 1)

path.write_text(text, encoding="utf-8")
print("Dashboard JavaScript patched successfully.")
PY

  echo
  echo "== Validate application =="
  python3 -m py_compile "$APP"

  echo
  echo "== Restart dashboard =="
  OLD_PID="$(cat "$PID_FILE" 2>/dev/null || true)"

  if [[ "$OLD_PID" =~ ^[0-9]+$ ]]; then
    kill "$OLD_PID" 2>/dev/null || true

    for _ in {1..20}; do
      kill -0 "$OLD_PID" 2>/dev/null || break
      sleep 0.2
    done
  fi

  nohup python3 "$APP" >"$LOG_FILE" 2>&1 &
  NEW_PID=$!
  printf '%s\n' "$NEW_PID" >"$PID_FILE"

  sleep 2

  echo
  echo "== Verify dashboard =="
  ps -p "$NEW_PID" -o pid=,stat=,etime=,command=
  curl -fsS http://127.0.0.1:8765/api/status |
    python3 -c '
import json, sys
data = json.load(sys.stdin)
print("Controller:", data["controller_version"])
print("Shared authserver:", data["shared"]["authserver"]["state"])
for realm in data["realms"]:
    print(f"{realm['name']}: {realm['worldserver']['state']}")
'

  echo
  echo "== Reload dashboard =="
  xdg-open http://127.0.0.1:8765 >/dev/null 2>&1 || true

  echo
  echo "================================================================"
  echo "END REALM WEB LIVE-STATUS FIX"
  echo "================================================================"
}
```

### new message 16, block 1

Raw node: `0b75591f-8fcc-4d20-a300-cc8b7c1d2380`. Local paths withheld where present.

```bash
curl -fsS http://127.0.0.1:8765/api/status | python3 - <<'PY'
import json
import sys

data = json.load(sys.stdin)

print("Controller:", data["controller_version"])
print("Shared authserver:", data["shared"]["authserver"]["state"])

for realm in data["realms"]:
    print(
        f'{realm["name"]}: '
        f'{realm["worldserver"]["state"]} | '
        f'Database: {realm["database"]["state"]}'
    )
PY
```

### new message 20, block 1

Raw node: `5f2e7da0-8ac4-4f8d-821f-a6d581d58d81`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN REALM WEB SYSTEMD INSTALL"
  echo "================================================================"

  APP_DIR="[local-project-path]"
  APP="$APP_DIR/realm_web.py"
  OLD_PID_FILE="$APP_DIR/realm-web.pid"
  SERVICE_DIR="$HOME/.config/systemd/user"
  SERVICE_FILE="$SERVICE_DIR/blaine-realm-web.service"

  echo
  echo "== Verify dashboard application =="
  test -f "$APP" || {
    echo "ERROR: Dashboard application not found: $APP"
    exit 1
  }

  python3 -m py_compile "$APP"

  echo
  echo "== Stop temporary nohup dashboard =="
  if [[ -f "$OLD_PID_FILE" ]]; then
    OLD_PID="$(cat "$OLD_PID_FILE" 2>/dev/null || true)"

    if [[ "$OLD_PID" =~ ^[0-9]+$ ]] && kill -0 "$OLD_PID" 2>/dev/null; then
      echo "Stopping temporary dashboard PID $OLD_PID..."
      kill "$OLD_PID" 2>/dev/null || true

      for _ in {1..30}; do
        kill -0 "$OLD_PID" 2>/dev/null || break
        sleep 0.2
      done

      if kill -0 "$OLD_PID" 2>/dev/null; then
        kill -9 "$OLD_PID" 2>/dev/null || true
      fi
    fi

    rm -f "$OLD_PID_FILE"
  fi

  echo
  echo "== Create systemd user service =="
  mkdir -p "$SERVICE_DIR"

  cat > "$SERVICE_FILE" <<'EOF'
[Unit]
Description=blAIne AzerothCore Realm Web Dashboard
After=default.target

[Service]
Type=simple
WorkingDirectory=[local-project-path]
ExecStart=/usr/bin/python3 [local-project-path]
Environment=PYTHONUNBUFFERED=1
Environment=BLAINE_REALM_WEB_HOST=127.0.0.1
Environment=BLAINE_REALM_WEB_PORT=8765
Environment=BLAINE_REALM_CONTROL=[local-home-path]
Environment=BLAINE_DOCKER_BIN=[local-home-path]
Restart=on-failure
RestartSec=5
TimeoutStopSec=15

[Install]
WantedBy=default.target
EOF

  echo
  echo "== Enable and start service =="
  systemctl --user daemon-reload
  systemctl --user enable --now blaine-realm-web.service

  sleep 3

  echo
  echo "== Service status =="
  systemctl --user --no-pager --full status blaine-realm-web.service || true

  echo
  echo "== HTTP verification =="
  curl -fsS http://127.0.0.1:8765/api/status |
    python3 -c '
import json
import sys

data = json.load(sys.stdin)
print("Dashboard API: responding")
print("Controller:", data["controller_version"])
print("Shared authserver:", data["shared"]["authserver"]["state"])

for realm in data["realms"]:
    name = realm["name"]
    state = realm["worldserver"]["state"]
    print(f"{name}: {state}")
'

  echo
  echo "Dashboard URL: http://127.0.0.1:8765"
  echo
  echo "================================================================"
  echo "END REALM WEB SYSTEMD INSTALL"
  echo "================================================================"
}
```

### new message 22, block 1

Raw node: `a32696da-c1b6-4b07-991b-f170ce0fb675`. Local paths withheld where present.

```text
BEGIN REALM WEB SYSTEMD INSTALL
```

### new message 22, block 2

Raw node: `a32696da-c1b6-4b07-991b-f170ce0fb675`. Local paths withheld where present.

```text
END REALM WEB SYSTEMD INSTALL
```

### new message 25, block 1

Raw node: `5e10599c-8c37-494c-8f77-6fe12ebe22a6`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN ARAC STARTUP DIAGNOSTIC"
  echo "================================================================"

  echo
  echo "== Realm Control status =="
  [local-home-path] --status 2>&1 || true

  echo
  echo "== ARAC container states =="
  [local-home-path] ps -a \
    --filter 'name=blaine-ac-arac-' \
    --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}' \
    2>&1 || true

  echo
  echo "== ARAC worldserver recent logs =="
  [local-home-path] \
    --logs arac worldserver 2>&1 || true

  echo
  echo "== ARAC database recent logs =="
  [local-home-path] \
    --logs arac database 2>&1 || true

  echo
  echo "================================================================"
  echo "END ARAC STARTUP DIAGNOSTIC"
  echo "================================================================"
}
```

### new message 31, block 1

Raw node: `0252dd3b-03f1-43d6-9423-8182806dbf10`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN REALM DASHBOARD LAUNCHER INSTALL"
  echo "================================================================"

  BIN_DIR="$HOME/.local/bin"
  APP_DIR="$HOME/.local/share/applications"
  SCRIPT="$BIN_DIR/blaine-realm-web-open"
  DESKTOP_FILE="$APP_DIR/blaine-realm-web.desktop"

  mkdir -p "$BIN_DIR" "$APP_DIR"

  cat > "$SCRIPT" <<'EOF'
#!/usr/bin/env bash
set -u

SERVICE="blaine-realm-web.service"
URL="http://127.0.0.1:8765"

systemctl --user start "$SERVICE"

for _ in {1..30}; do
  if curl -fsS "$URL/api/status" >/dev/null 2>&1; then
    xdg-open "$URL" >/dev/null 2>&1 &
    exit 0
  fi

  sleep 0.5
done

MESSAGE="The blAIne Realm Dashboard did not become available.

Check the service with:

systemctl --user status $SERVICE"

if command -v kdialog >/dev/null 2>&1; then
  kdialog --error "$MESSAGE"
else
  printf '%s\n' "$MESSAGE" >&2
fi

exit 1
EOF

  chmod 750 "$SCRIPT"

  cat > "$DESKTOP_FILE" <<EOF
[Desktop Entry]
Type=Application
Name=blAIne Realm Dashboard
Comment=Start and open the AzerothCore realm control dashboard
Exec=$SCRIPT
Icon=applications-system
Terminal=false
Categories=Game;System;
StartupNotify=true
EOF

  chmod 644 "$DESKTOP_FILE"

  command -v update-desktop-database >/dev/null 2>&1 &&
    update-desktop-database "$APP_DIR" >/dev/null 2>&1 || true

  echo
  echo "== Verify launcher files =="
  ls -l "$SCRIPT" "$DESKTOP_FILE"

  echo
  echo "== Test launcher =="
  "$SCRIPT"

  echo
  echo "Launcher installed as:"
  echo "  blAIne Realm Dashboard"
  echo
  echo "It should appear in the KDE application launcher."
  echo "You can pin it to the taskbar or add it to the desktop."
  echo
  echo "================================================================"
  echo "END REALM DASHBOARD LAUNCHER INSTALL"
  echo "================================================================"
}
```

### new message 33, block 1

Raw node: `039ecfaf-0b36-4366-9538-2ebdc6fbe027`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN DASHBOARD BROWSER HANDLER AUDIT"
  echo "================================================================"

  echo
  echo "== Dashboard service =="
  systemctl --user is-active blaine-realm-web.service
  curl -fsS http://127.0.0.1:8765/api/status >/dev/null &&
    echo "Dashboard API: responding" ||
    echo "Dashboard API: NOT responding"

  echo
  echo "== Current web-browser association =="
  xdg-settings get default-web-browser 2>&1 || true
  xdg-mime query default x-scheme-handler/http 2>&1 || true
  xdg-mime query default x-scheme-handler/https 2>&1 || true

  echo
  echo "== Installed browser commands =="
  for command in \
    google-chrome-stable google-chrome chromium chromium-browser \
    firefox flatpak
  do
    command -v "$command" 2>/dev/null || true
  done

  echo
  echo "== Relevant Flatpak applications =="
  flatpak list --app \
    --columns=application,name 2>/dev/null |
    grep -Ei 'chrome|chromium|firefox|brave|vivaldi|edge|browser' || true

  echo
  echo "== Existing dashboard launcher =="
  sed -n '1,120p' \
    "$HOME/.local/share/applications/blaine-realm-web.desktop" \
    2>&1 || true

  echo
  echo "================================================================"
  echo "END DASHBOARD BROWSER HANDLER AUDIT"
  echo "================================================================"
}
```

### new message 35, block 1

Raw node: `406f03e1-8fcb-4f79-bcf4-a4537353c1da`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN DASHBOARD CHROME LAUNCHER FIX"
  echo "================================================================"

  SCRIPT="$HOME/.local/bin/blaine-realm-web-open"
  APP_FILE="$HOME/.local/share/applications/blaine-realm-web.desktop"
  DESKTOP_FILE="$HOME/Desktop/blaine-realm-web.desktop"

  echo
  echo "== Replace launcher script =="

  cat > "$SCRIPT" <<'EOF'
#!/usr/bin/env bash
set -u

SERVICE="blaine-realm-web.service"
URL="http://127.0.0.1:8765"

systemctl --user start "$SERVICE"

for _ in {1..40}; do
  if curl -fsS "$URL/api/status" >/dev/null 2>&1; then
    setsid flatpak run com.google.Chrome --new-window "$URL" \
      >/dev/null 2>&1 < /dev/null &
    exit 0
  fi

  sleep 0.5
done

MESSAGE="The blAIne Realm Dashboard service started, but the web interface did not respond at:

$URL

Check it with:

systemctl --user status $SERVICE"

if command -v kdialog >/dev/null 2>&1; then
  kdialog --error "$MESSAGE"
else
  printf '%s\n' "$MESSAGE" >&2
fi

exit 1
EOF

  chmod 750 "$SCRIPT"

  echo
  echo "== Replace application launcher =="

  mkdir -p "$HOME/.local/share/applications" "$HOME/Desktop"

  cat > "$APP_FILE" <<EOF
[Desktop Entry]
Type=Application
Version=1.0
Name=blAIne Realm Dashboard
Comment=Start and open the AzerothCore realm dashboard
Exec=$SCRIPT
Icon=com.google.Chrome
Terminal=false
Categories=Game;System;
StartupNotify=false
X-KDE-SubstituteUID=false
EOF

  cp "$APP_FILE" "$DESKTOP_FILE"
  chmod 755 "$DESKTOP_FILE"
  gio set "$DESKTOP_FILE" metadata::trusted true 2>/dev/null || true

  update-desktop-database "$HOME/.local/share/applications" \
    >/dev/null 2>&1 || true

  echo
  echo "== Verify service and API =="
  systemctl --user is-active blaine-realm-web.service
  curl -fsS http://127.0.0.1:8765/api/status >/dev/null &&
    echo "Dashboard API: responding"

  echo
  echo "== Test corrected launcher =="
  "$SCRIPT"

  echo
  echo "Application launcher:"
  echo "  blAIne Realm Dashboard"
  echo
  echo "Desktop shortcut:"
  echo "  $DESKTOP_FILE"

  echo
  echo "================================================================"
  echo "END DASHBOARD CHROME LAUNCHER FIX"
  echo "================================================================"
}
```

### new message 44, block 1

Raw node: `b147461f-4679-4556-bf17-29f85aa875d6`. Local paths withheld where present.

```text
mod-ultimate
├── Original C++ server behavior
├── Original configuration
├── Original SQL migrations
├── Original race/class compatibility logic
├── Original faction-free policy
├── Ultimate-specific server DBC data
└── Ultimate-specific client package
```

### new message 44, block 2

Raw node: `b147461f-4679-4556-bf17-29f85aa875d6`. Local paths withheld where present.

```text
Race identity remains canonical.
Player cooperation restrictions are removed.
PvP teams are assigned only where required.
```

### new message 44, block 3

Raw node: `b147461f-4679-4556-bf17-29f85aa875d6`. Local paths withheld where present.

```text
All players belong to one neutral player faction.
```

### new message 44, block 4

Raw node: `b147461f-4679-4556-bf17-29f85aa875d6`. Local paths withheld where present.

```text
Ultimate race system
Ultimate class eligibility matrix
Ultimate character initialization
Ultimate faction policy
Ultimate PvP policy
Ultimate DBC records
Ultimate client package
Ultimate validation tests
```

### new message 46, block 1

Raw node: `25cf71f6-998d-4d7c-b64b-e82f19717e58`. Local paths withheld where present.

```text
mod-ultimate/
├── manifest/
│   ├── module.yaml
│   ├── capabilities.yaml
│   └── compatibility.yaml
│
├── server/
│   ├── source/
│   ├── configuration/
│   ├── sql/
│   ├── migrations/
│   └── data/
│       └── dbc/
│
├── client/
│   ├── patch/
│   ├── dbc/
│   ├── interface/
│   ├── assets/
│   └── executable/
│
├── addons/
│   ├── UltimateCore/
│   ├── UltimateCharacterCreation/
│   ├── UltimateFaction/
│   └── UltimateGuide/
│
├── tools/
│   ├── build/
│   ├── install/
│   ├── validate/
│   └── package/
│
├── tests/
│   ├── database/
│   ├── server/
│   ├── client/
│   └── acceptance/
│
└── docs/
    ├── behavior-specification.md
    ├── architecture.md
    └── compatibility.md
```

### new message 46, block 2

Raw node: `25cf71f6-998d-4d7c-b64b-e82f19717e58`. Local paths withheld where present.

```text
Addon → Server
ULTIMATE_HELLO
ULTIMATE_CAPABILITIES
ULTIMATE_CHARACTER_INFO
ULTIMATE_FACTION_POLICY
ULTIMATE_CONFIG_REQUEST

Server → Addon
ULTIMATE_VERSION
ULTIMATE_FEATURES
ULTIMATE_POLICY
ULTIMATE_CHARACTER_STATE
ULTIMATE_NOTIFICATION
```

### new message 46, block 3

Raw node: `25cf71f6-998d-4d7c-b64b-e82f19717e58`. Local paths withheld where present.

```text
mod-ultimate
└── addons/
    ├── UltimateCore
    ├── UltimateRaces
    ├── UltimateClasses
    ├── UltimateFaction
    ├── UltimateSocial
    └── UltimateGuide
```

### new message 46, block 4

Raw node: `25cf71f6-998d-4d7c-b64b-e82f19717e58`. Local paths withheld where present.

```yaml
id: blaine.ultimate
name: Ultimate
version: 0.1.0

core:
  azerothcore_commit: 34a8bd6655c02448d3da6195dcd00647f634dde3

capabilities:
  - playable_worgen
  - playable_goblin
  - all_races_all_classes
  - cross_faction_groups
  - cross_faction_guilds
  - cross_faction_trade
  - cross_faction_mail
  - cross_faction_chat
  - unified_pve

outputs:
  server_module: true
  database_migrations: true
  server_dbc: true
  client_patch: true
  client_executable: true
  addons: true

client:
  profile: ultimate
  patch_name: patch-A.MPQ

validation:
  require_client_version_match: true
  require_database_schema_match: true
  require_addon_protocol_match: false
```

### new message 46, block 5

Raw node: `25cf71f6-998d-4d7c-b64b-e82f19717e58`. Local paths withheld where present.

```text
Realm definition
      ↓
Capability modules
      ↓
Server implementation
Database content
Client package
Addon suite
Launcher profile
Validation tests
      ↓
Playable experience
```

### new message 46, block 6

Raw node: `25cf71f6-998d-4d7c-b64b-e82f19717e58`. Local paths withheld where present.

```text
Capabilities:
- all-races-all-classes
- faction-free-social
- custom-starting-zone
- shared-auction-house
- expanded-transmog
- custom-progression
```

### new message 46, block 7

Raw node: `25cf71f6-998d-4d7c-b64b-e82f19717e58`. Local paths withheld where present.

```text
Ultimate Experience
├── mod-ultimate-server
├── ultimate-world-data
├── ultimate-client-data
├── ultimate-client-profile
├── ultimate-addon-suite
├── ultimate-installer
└── ultimate-validation-suite
```

### new message 46, block 8

Raw node: `25cf71f6-998d-4d7c-b64b-e82f19717e58`. Local paths withheld where present.

```text
Ultimate 0.4.2
Server module:       0.4.2
Database schema:     0.4.2
Server DBC package:  0.4.2
Client patch:        0.4.2
Addon protocol:      0.4
Addon suite:         0.4.2
```

### new message 48, block 1

Raw node: `a50e4ea4-d027-4d03-b4f7-737e891c3ca4`. Local paths withheld where present.

```text
BlaineCore
├── Event dispatcher
├── Server capability detection
├── Addon protocol
├── Version negotiation
├── Shared configuration
├── Logging and diagnostics
├── UI component library
└── Performance instrumentation
```

### new message 48, block 2

Raw node: `a50e4ea4-d027-4d03-b4f7-737e891c3ca4`. Local paths withheld where present.

```text
BlaineCore
├── UltimateGuide
├── UltimateSocial
├── UltimateCharacter
├── RealmStatus
├── ImprovedPartyFrames
└── ImprovedLootInterface
```

### new message 48, block 3

Raw node: `a50e4ea4-d027-4d03-b4f7-737e891c3ca4`. Local paths withheld where present.

```text
addons-lab/
├── inventory/
│   └── addons.yaml
├── originals/
│   └── read-only snapshots
├── audits/
│   └── one report per addon
├── benchmarks/
├── repaired/
├── refactored/
├── reimplemented/
├── shared/
│   └── BlaineCore
├── tests/
└── packaging/
```

### new message 48, block 4

Raw node: `a50e4ea4-d027-4d03-b4f7-737e891c3ca4`. Local paths withheld where present.

```text
KEEP
PATCH
REFACTOR
REIMPLEMENT
REPLACE
REMOVE
```

### new message 50, block 1

Raw node: `5f469636-7a1b-4a42-8c89-09718e9da629`. Local paths withheld where present.

```text
Shared Addon Baseline
├── Required
├── Recommended
├── Optional
├── Realm-specific
└── Removed or quarantined
```

### new message 52, block 1

Raw node: `b5d5949e-849a-4229-b05b-14378ce1a105`. Local paths withheld where present.

```text
Pure baseline
    ↓
Original addon
    ↓
Patched/refactored or replacement addon
```

### new message 52, block 2

Raw node: `b5d5949e-849a-4229-b05b-14378ce1a105`. Local paths withheld where present.

```text
Snapshot original
      ↓
Document concept and license
      ↓
Static Codex audit
      ↓
Benchmark original
      ↓
Choose keep / patch / refactor / replace / remove
      ↓
Implement in isolated test profile
      ↓
Benchmark candidate
      ↓
Regression test with approved addon baseline
      ↓
Accept or reject
```

### new message 54, block 1

Raw node: `721ed91e-6064-4c90-8300-d07675e5fe07`. Local paths withheld where present.

```bash
{
  echo "================================================================"
  echo "BEGIN ADDON BEHAVIOR INVENTORY"
  echo "================================================================"

  ADDONS="[local-project-path]"
  LAB="[local-project-path]"
  REPORT="$LAB/inventory/addon-inventory.tsv"
  MARKDOWN="$LAB/inventory/addon-inventory.md"

  echo
  echo "== Verify authoritative addon directory =="
  test -d "$ADDONS" || {
    echo "ERROR: AddOns directory not found:"
    echo "$ADDONS"
    exit 1
  }

  printf 'Configured path: %s\n' "$ADDONS"
  printf 'Resolved path:   %s\n' "$(readlink -f "$ADDONS")"

  mkdir -p "$LAB/inventory"

  export ADDONS REPORT MARKDOWN

  python3 - <<'PY'
from pathlib import Path
import csv
import os
import re

addons_root = Path(os.environ["ADDONS"])
report_path = Path(os.environ["REPORT"])
markdown_path = Path(os.environ["MARKDOWN"])

metadata_keys = {
    "interface": "Interface",
    "title": "Title",
    "notes": "Notes",
    "author": "Author",
    "version": "Version",
    "dependencies": "Dependencies",
    "requireddeps": "RequiredDeps",
    "optionaldeps": "OptionalDeps",
    "savedvariables": "SavedVariables",
    "savedvariablespercharacter": "SavedVariablesPerCharacter",
    "loadondemand": "LoadOnDemand",
}

def parse_toc(path: Path) -> dict:
    result = {}

    try:
        text = path.read_text(
            encoding="utf-8",
            errors="replace",
        )
    except OSError:
        return result

    for line in text.splitlines():
        match = re.match(r"^\s*##\s*([^:]+)\s*:\s*(.*?)\s*$", line)
        if not match:
            continue

        raw_key = match.group(1).strip()
        value = match.group(2).strip()
        normalized = raw_key.lower().replace(" ", "")

        if normalized in metadata_keys:
            result[metadata_keys[normalized]] = value

    return result

def choose_toc(addon_dir: Path):
    toc_files = sorted(addon_dir.glob("*.toc"))

    if not toc_files:
        return None

    preferred = addon_dir / f"{addon_dir.name}.toc"
    if preferred.exists():
        return preferred

    non_localized = [
        path for path in toc_files
        if not re.search(r"[-_](deDE|enUS|esES|frFR|koKR|ruRU|zhCN|zhTW)\.toc$",
                         path.name,
                         re.IGNORECASE)
    ]

    return non_localized[0] if non_localized else toc_files[0]

rows = []

for addon_dir in sorted(addons_root.iterdir(), key=lambda p: p.name.lower()):
    if not addon_dir.is_dir() or addon_dir.name.startswith("."):
        continue

    toc = choose_toc(addon_dir)
    metadata = parse_toc(toc) if toc else {}

    files = [path for path in addon_dir.rglob("*") if path.is_file()]
    lua_files = [path for path in files if path.suffix.lower() == ".lua"]
    xml_files = [path for path in files if path.suffix.lower() == ".xml"]
    toc_files = [path for path in files if path.suffix.lower() == ".toc"]

    total_bytes = 0
    lua_bytes = 0

    for path in files:
        try:
            size = path.stat().st_size
        except OSError:
            size = 0

        total_bytes += size

        if path.suffix.lower() == ".lua":
            lua_bytes += size

    rows.append({
        "folder": addon_dir.name,
        "title": metadata.get("Title", ""),
        "purpose": metadata.get("Notes", ""),
        "author": metadata.get("Author", ""),
        "version": metadata.get("Version", ""),
        "interface": metadata.get("Interface", ""),
        "dependencies": metadata.get(
            "Dependencies",
            metadata.get("RequiredDeps", ""),
        ),
        "optional_dependencies": metadata.get("OptionalDeps", ""),
        "saved_variables": metadata.get("SavedVariables", ""),
        "per_character_variables": metadata.get(
            "SavedVariablesPerCharacter",
            "",
        ),
        "load_on_demand": metadata.get("LoadOnDemand", ""),
        "main_toc": toc.name if toc else "",
        "toc_files": len(toc_files),
        "lua_files": len(lua_files),
        "xml_files": len(xml_files),
        "total_files": len(files),
        "lua_kib": round(lua_bytes / 1024, 1),
        "total_kib": round(total_bytes / 1024, 1),
    })

fields = [
    "folder",
    "title",
    "purpose",
    "author",
    "version",
    "interface",
    "dependencies",
    "optional_dependencies",
    "saved_variables",
    "per_character_variables",
    "load_on_demand",
    "main_toc",
    "toc_files",
    "lua_files",
    "xml_files",
    "total_files",
    "lua_kib",
    "total_kib",
]

with report_path.open("w", encoding="utf-8", newline="") as handle:
    writer = csv.DictWriter(handle, fieldnames=fields, delimiter="\t")
    writer.writeheader()
    writer.writerows(rows)

def md_escape(value):
    return str(value or "").replace("|", r"\|").replace("\n", " ").strip()

with markdown_path.open("w", encoding="utf-8") as handle:
    handle.write("# Existing Addon Inventory\n\n")
    handle.write(f"Source: `{addons_root}`\n\n")
    handle.write(f"Addon folders found: **{len(rows)}**\n\n")
    handle.write(
        "| Folder | Display title | Intended purpose | Version | "
        "Dependencies | Files | Size KiB |\n"
    )
    handle.write(
        "|---|---|---|---|---|---:|---:|\n"
    )

    for row in rows:
        handle.write(
            f"| {md_escape(row['folder'])} "
            f"| {md_escape(row['title'])} "
            f"| {md_escape(row['purpose'])} "
            f"| {md_escape(row['version'])} "
            f"| {md_escape(row['dependencies'])} "
            f"| {row['total_files']} "
            f"| {row['total_kib']} |\n"
        )

print(f"Addon folders found: {len(rows)}")
print()
print("FOLDER\tTITLE\tVERSION\tINTENDED PURPOSE")

for row in rows:
    purpose = re.sub(r"\s+", " ", row["purpose"]).strip()
    title = re.sub(r"\s+", " ", row["title"]).strip()
    version = re.sub(r"\s+", " ", row["version"]).strip()

    if len(purpose) > 130:
        purpose = purpose[:127] + "..."

    print(
        f"{row['folder']}\t"
        f"{title or '-'}\t"
        f"{version or '-'}\t"
        f"{purpose or '[No purpose declared in TOC]'}"
    )

print()
print(f"Detailed TSV: {report_path}")
print(f"Readable report: {markdown_path}")
PY

  echo
  echo "================================================================"
  echo "END ADDON BEHAVIOR INVENTORY"
  echo "================================================================"
}
```

### new message 55, block 1

Raw node: `fcc07d6c-d211-4fe6-b7b2-8d84fd213cc6`. Local paths withheld where present.

```text
When a merchant opens:
- Detect whether automatic repair is enabled.
- Prefer guild funds when permitted and configured.
- Fall back to player funds.
- Report the amount spent.
- Optionally sell poor-quality items.
- Protect user-defined items from sale.
- Never perform repeated scans while the merchant remains open.
```

### new message 55, block 2

Raw node: `fcc07d6c-d211-4fe6-b7b2-8d84fd213cc6`. Local paths withheld where present.

```text
BlaineMerchant
├── Automatic repair
├── Guild-fund preference
├── Automatic junk sale
├── Protected-item list
├── Transaction summary
└── Minimal settings panel
```

### new message 57, block 1

Raw node: `def05aa4-3e32-402f-aa64-f327b7beba7a`. Local paths withheld where present.

```text
blAIneBazzar
├── Core
├── Merchant
├── Repair
├── Junk
├── Mail
├── Auction
├── Crafting
└── Accounting
```

### new message 59, block 1

Raw node: `d3304a45-a711-4a21-8cd3-a48a8070a0b4`. Local paths withheld where present.

```text
Reference implementations
        ↓
Original problem being solved
        ↓
Useful behaviors
        ↓
Weaknesses and obsolete assumptions
        ↓
Our improved experience specification
        ↓
Original blAIne implementation
```

### new message 59, block 2

Raw node: `d3304a45-a711-4a21-8cd3-a48a8070a0b4`. Local paths withheld where present.

```text
blAIneBazzar — Merchant Summary

Sold junk:             3g 42s
Repairs:              -1g 18s
Purchased reagents:   -0g 80s
Net session result:    1g 44s

Protected from sale:
  Cracked Power Core — protected by Engineering rule
  Old Blanchy's Blanket — manually protected
```

### new message 59, block 3

Raw node: `d3304a45-a711-4a21-8cd3-a48a8070a0b4`. Local paths withheld where present.

```text
Goal: Craft Titansteel Destroyer

Required:
  8 Titansteel Bars
  2 Frozen Orbs
  1 Runed Orb

Suggested plan:
  1. Purchase missing Eternal Fire in Dalaran
  2. Mine Titanium along Icecrown western route
  3. Run Heroic Gundrak for Frozen Orb
  4. Check current auction availability
```

### new message 59, block 4

Raw node: `d3304a45-a711-4a21-8cd3-a48a8070a0b4`. Local paths withheld where present.

```text
Fight review: Patchwerk

Damage uptime: 81%
Lost time:
  6.2s outside melee range
  4.1s without Slice and Dice
  2 interrupted casts

Threat:
  Reached 94% of tank threat twice

Primary improvement:
  Refresh Slice and Dice before movement phases.
```

### new message 59, block 5

Raw node: `d3304a45-a711-4a21-8cd3-a48a8070a0b4`. Local paths withheld where present.

```text
blAIne Addon Ecosystem
├── blAIneCore        small shared services only
├── blAIneBazzar      economy and inventory
├── blAIneAtlas       world knowledge and navigation
├── blAIneForge       UI construction
├── blAIneCombat      combat intelligence
├── blAIneJourney     progression assistance
└── blAIneDeck        controller experience
```

### new message 61, block 1

Raw node: `e73233bd-c96e-4825-bf3b-7cea76532ad2`. Local paths withheld where present.

```text
Move through field
      ↓
System evaluates nearby enemies
      ↓
Best candidate receives a visible highlight
      ↓
Press one acquisition button
      ↓
Highlighted enemy becomes your target
```

### new message 61, block 2

Raw node: `e73233bd-c96e-4825-bf3b-7cea76532ad2`. Local paths withheld where present.

```lua
BlaineTargetGUID(candidateGUID)
```

### new message 61, block 3

Raw node: `e73233bd-c96e-4825-bf3b-7cea76532ad2`. Local paths withheld where present.

```text
+ proximity
+ inside facing cone
+ attacking player
+ quest relevance
+ valid attack range
- elite risk
- already tagged
- obstructed
- likely unwanted group pull
```

