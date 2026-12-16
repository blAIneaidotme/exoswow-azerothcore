# Web Interface for Server Control

- Conversation ID: `6a5eb1e2-a360-83e8-9e37-e0502d95f59c`
- Exported: 2026-12-16T02:15:59.970Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## User

ok, we have all the modded servers running correctly. I wanted to see how difficult it would be to create a web interface rather than a Konsole window? maybe with buttons to start and stop the server. a place to input commands and see the results firstand. and a dashboard of server stats?

## Assistant

## Feasibility

This is **moderately easy now that Realm Control already works**. We would not replace the operational logic. We would build a browser-based control panel that calls the same verified controller underneath.

The Konsole interface would remain as a recovery/fallback tool, while the web dashboard becomes the normal interface.

## Recommended architecture

### Backend

A small local Python service:

- **FastAPI** backend
- Bound to `127.0.0.1` by default
- Runs as a SteamOS user service
- Calls `/home/deck/.local/bin/blaine-realm-control`
- Streams logs and status updates to the browser
- Maintains an audit history of actions

I would place it under something like:

```text
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web/
```

The browser would open a local address such as:

```text
http://127.0.0.1:8765
```

### Frontend

A lightweight interface using server-rendered HTML, HTMX, and limited JavaScript. A full React application would add unnecessary build and maintenance complexity.

The primary dashboard could look like this:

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

## Feature difficulty

| Feature | Difficulty | Implementation |
|---|---:|---|
| Start, stop, restart realm | Low | Call existing Realm Control actions |
| Start or stop all realms | Low | Use existing all-realm operations |
| Realm running/stopped state | Low | Parse controller status or inspect containers |
| Live worldserver logs | Low–moderate | Server-Sent Events or WebSockets |
| CPU and memory dashboard | Moderate | Docker metrics |
| Container uptime/restart count | Moderate | Docker inspection |
| Worldserver command entry | Moderate | AzerothCore SOAP |
| Online player counts | Moderate | SOAP command or database query |
| Historical charts | Moderate | Store periodic samples in SQLite |
| Secure access from another device | Higher | Authentication, HTTPS and network controls |

Docker already exposes container runtime information such as CPU, memory, network I/O, container state and logs, so most dashboard metrics do not require modifying AzerothCore. citeturn366776view1turn366776view2

## Command console

This is the only section that needs careful design.

AzerothCore supports:

- Direct console input
- Telnet Remote Access
- HTTP SOAP

AzerothCore specifically characterizes SOAP as the appropriate interface for websites, while Telnet RA is harder to parse and transmits information in cleartext. citeturn366776view0

Therefore, the command box should work like this:

1. Select a realm.
2. Enter an AzerothCore server command.
3. Backend sends it to that realm’s local SOAP endpoint.
4. Command output appears directly below the input.
5. Command, realm, result and timestamp are recorded in an audit log.

Examples would include:

```text
server info
server motd
account create ...
account set gmlevel ...
saveall
announce ...
kick ...
```

The browser should **not** expose a general Linux shell. It should accept AzerothCore commands through SOAP. That prevents a browser mistake or compromised page from executing arbitrary host commands.

SOAP must be enabled separately in each worldserver configuration, with a unique local port for each realm. AzerothCore’s standard Docker configuration also demonstrates exposing SOAP as a separate service port. citeturn366776view0turn366776view3

## Dashboard statistics

The initial dashboard should show:

- Realm state: running, stopped, starting, unhealthy
- Worldserver uptime
- CPU percentage
- RAM usage
- Container restart count
- Current players
- Maximum players since startup
- Database health
- Worldserver port health
- Recent warnings and errors
- Last start or stop operation
- Current client profile selected by Realm Control

Later additions could include:

- Player-count graphs
- Realm memory-use graphs
- Account and character totals
- Auction-house statistics
- Database backup status
- Server version and module revision
- Buttons to launch each realm’s client profile
- Controlled broadcast-message form
- Scheduled shutdown or restart
- Account-management screen

## Important design rule

The web application should be an **adapter around Realm Control**, not a second independent controller.

That gives us one authoritative operational layer:

```text
Web dashboard
      ↓
Realm Control v3.1.1
      ↓
Docker Compose / containers / client launcher
```

This avoids the web interface and command-line interface developing different start/stop behavior.

## Security boundaries

Even though this begins as a local-only application, I would include these controls immediately:

- Listen only on `127.0.0.1`
- Require a local login session or control token
- Allowlist controller actions
- Never expose the Docker socket to browser code
- Never provide a general shell command field
- Confirm destructive actions such as **Stop All**
- Prevent duplicate button presses while an operation is running
- Record every action and server command
- Redact passwords from command history
- Apply command timeouts

Remote phone or LAN access should be treated as a later phase rather than simply changing the bind address.

## Recommended development order

1. **Read-only dashboard**  
   Display the five realms, shared authserver, state, uptime, memory and CPU.

2. **Control buttons**  
   Add start, stop, restart, start all and stop all through the existing controller.

3. **Live logs**  
   Select a realm and watch its worldserver log in the browser.

4. **Command console**  
   Configure local SOAP ports and add per-realm command execution.

5. **Operational statistics**  
   Player counts, database health, warnings and historical graphs.

6. **Client controls**  
   Add “Launch Vanilla,” “Launch Worgoblin,” “Launch ARAC,” and the other existing shared-client actions.

The first useful version—status cards, buttons and logs—is straightforward. The polished command console and historical monitoring require more engineering, but none of this requires changing the functioning realm infrastructure.

## User

I think there should be a start and stop button for each server individually as well as a mass start and stop

## Assistant

Agreed. The dashboard should provide **both individual and mass controls**.

Each realm gets its own row:

| Realm | Status | Players | Uptime | Controls |
|---|---|---:|---:|---|
| Vanilla WotLK | Running | 0 | 2h 14m | **Stop · Restart · Logs · Launch Client** |
| Faction Free | Stopped | — | — | **Start · Logs · Launch Client** |
| Worgoblin | Running | 1 | 1h 48m | **Stop · Restart · Logs · Launch Client** |
| ARAC | Running | 0 | 1h 45m | **Stop · Restart · Logs · Launch Client** |
| Ultimate | Running | 0 | 1h 42m | **Stop · Restart · Logs · Launch Client** |

Across the top:

**Start All · Stop All · Restart All · Refresh Status**

The buttons should be state-aware:

- **Start** is enabled only when that realm is stopped.
- **Stop** and **Restart** are enabled only when it is running.
- The row shows **Starting…**, **Stopping…**, or **Restarting…** while an operation is underway.
- Repeated clicks are blocked until the operation completes.
- Failures display the actual Realm Control output directly in that row.

The mass controls should also respect the shared-authserver architecture:

- **Start All:** start the shared authserver first, verify it is ready, then start the five worldservers.
- **Stop All:** stop the five worldservers first, then stop the shared authserver.
- **Restart All:** orderly stop followed by dependency-aware startup.
- **Stop All** and **Restart All** should require confirmation because they disconnect every player.

The web interface would call the existing verified Realm Control operations, so individual and mass controls behave exactly like the current Konsole controller rather than introducing a second server-management system.

## User

lets see if we can create this

## Assistant

Run this first so I can bind the web buttons to the controller’s existing commands without duplicating its logic:

```bash
{
  echo "================================================================"
  echo "BEGIN REALM CONTROL INTERFACE AUDIT"
  echo "================================================================"

  CONTROL="/home/deck/.local/bin/blaine-realm-control"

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

Paste the complete output. The first implementation will include individual **Start / Stop / Restart** controls, **Start All / Stop All / Restart All**, status cards, and browser-visible command results.

## User

================================================================
BEGIN REALM CONTROL INTERFACE AUDIT
================================================================

== Installed controller ==
lrwxrwxrwx 1 deck deck 77 Jul 19 09:04 /home/deck/.local/bin/blaine-realm-control -> /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/tools/blaine-realm-control
#!/usr/bin/env bash
set -uo pipefail

VERSION="3.1.1"
ROOT="${BLAINE_AZEROTHCORE_ROOT:-/run/media/deck/blAIne-476GB-SAM/Azerothcore}"
DOCKER="${BLAINE_DOCKER_BIN:-/home/deck/bin/docker}"
[[ -x "$DOCKER" ]] || DOCKER="docker"

STEAM_ROOT="${BLAINE_STEAM_ROOT:-$HOME/.local/share/Steam}"
WOW_SHORTCUT_APPID="${BLAINE_WOW_APPID:-3143007011}"
WOW_SHORTCUT_GAMEID="${BLAINE_WOW_GAMEID:-13499112323377266688}"
PROTON="${BLAINE_PROTON_BIN:-$STEAM_ROOT/steamapps/common/Proton - Experimental/proton}"

== Help output ==
Usage:
  blaine-realm-control
  blaine-realm-control --status
  blaine-realm-control --start-all
  blaine-realm-control --stop-all
  blaine-realm-control --start <realm-slug>
  blaine-realm-control --stop <realm-slug>
  blaine-realm-control --restart <realm-slug>
  blaine-realm-control --launch <realm-slug>
  blaine-realm-control --start-and-launch <realm-slug>
  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]
  blaine-realm-control --version

Realm slugs:
  vanilla-wotlk
  faction-free
  wargoblin
  arac
  ultimate

== Command and action definitions ==
51:VANILLA_AUTH="blaine-ac-vanilla-wotlk-authserver"
57:world_container() { printf 'blaine-ac-%s-worldserver' "$1"; }
82:raw_state() { "$DOCKER" inspect -f '{{.State.Status}}' "$1" 2>/dev/null || true; }
85:    -f '{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}' \
92:    printf 'stopped'
97:  case "$s" in
99:      case "$h" in
101:        starting) printf 'starting' ;;
106:    restarting) printf 'restarting' ;;
108:    *) printf 'stopped' ;;
159:failure_logs() {
160:  printf '\nRecent logs for %s:\n' "$1"
161:  "$DOCKER" logs --tail 80 "$1" 2>&1 || true
164:start_shared() {
165:  printf 'Starting shared Vanilla database and authentication services...\n'
169:      "$DOCKER" start "$VANILLA_DB" >/dev/null || return 1
171:    compose vanilla-wotlk up -d --no-build database || return 1
175:    failure_logs "$VANILLA_DB"
182:      "$DOCKER" start "$VANILLA_AUTH" >/dev/null || return 1
184:    compose vanilla-wotlk up -d --no-build authserver || return 1
188:    failure_logs "$VANILLA_AUTH"
189:    fail "Shared authserver did not remain running."
194:start_runtime() {
200:    printf 'Starting %s database...\n' "${NAMES[$slug]}"
204:        "$DOCKER" start "$db" >/dev/null || return 1
206:      compose "$slug" up -d --no-build database || return 1
210:      failure_logs "$db"
216:  printf 'Starting %s worldserver...\n' "${NAMES[$slug]}"
217:  compose "$slug" up -d --no-build --no-deps worldserver || return 1
220:    failure_logs "$world"
221:    fail "${NAMES[$slug]} worldserver did not remain running."
226:start_realm() {
230:  start_shared || return 1
231:  start_runtime "$slug" || return 1
243:stop_service() {
246:    compose "$slug" stop "$service" >/dev/null 2>&1 ||
247:      "$DOCKER" stop "$container" >/dev/null 2>&1 || true
251:stop_realm() {
256:  printf 'Stopping %s...\n' "${NAMES[$slug]}"
257:  stop_service "$slug" worldserver "$(world_container "$slug")"
263:      stop_service vanilla-wotlk authserver "$VANILLA_AUTH"
264:      stop_service vanilla-wotlk database "$VANILLA_DB"
267:    stop_service "$slug" database "$(db_container "$slug")"
270:  printf '%s is stopped.\n' "${NAMES[$slug]}"
273:restart_realm() {
274:  stop_realm "$1" || return 1
275:  start_realm "$1"
278:launch_client() {
303:  log_dir="$ROOT/linux/runtime/$slug/client-logs"
304:  log_file="$log_dir/client-launch.log"
341:  printf 'Launching through the existing Steam shortcut...
347:  printf 'Steam launch requested for %s.
353:start_and_launch() {
356:  start_realm "$slug" || return 1
357:  launch_client "$slug"
360:start_all() {
363:  start_shared || return 1
365:    start_runtime "$slug" || return 1
370:stop_all() {
373:  printf 'Stopping all five realms...\n'
376:    stop_service "$slug" worldserver "$(world_container "$slug")"
379:    stop_service "$slug" database "$(db_container "$slug")"
381:  stop_service vanilla-wotlk authserver "$VANILLA_AUTH"
382:  stop_service vanilla-wotlk database "$VANILLA_DB"
384:  printf 'All five realms and shared services are stopped.\n'
387:show_status() {
404:    "Realm" "ID" "Port" "Database" "Worldserver" "Role"
415:show_logs() {
416:  local slug="$1" target="${2:-worldserver}" container
420:  case "$target" in
421:    worldserver) container="$(world_container "$slug")" ;;
423:    authserver) container="$VANILLA_AUTH" ;;
428:    printf '%s is stopped and has no current container object.\n' "$container"
432:  "$DOCKER" logs --tail 120 "$container" 2>&1
444:  case "$choice" in
454:interactive_logs() {
457:  printf '\n  1) Worldserver\n  2) Database\n  3) Shared authserver\nSelection: '
459:  case "$choice" in
460:    1) target=worldserver ;;
462:    3) target=authserver ;;
465:  show_logs "$SELECTED_REALM" "$target"
474:    show_status || true
477:    printf '  1) Start all five realms\n'
478:    printf '  2) Stop all five realms\n'
479:    printf '  3) Start one realm\n'
480:    printf '  4) Stop one realm\n'
481:    printf '  5) Restart one realm\n'
482:    printf '  6) View recent logs\n'
483:    printf '  7) Refresh status\n'
484:    printf '  8) Start one realm and launch its client\n'
485:    printf '  9) Launch one client only\n'
491:    case "$action" in
492:      1) start_all; pause ;;
493:      2) stop_all; pause ;;
494:      3) select_realm && start_realm "$SELECTED_REALM"; pause ;;
495:      4) select_realm && stop_realm "$SELECTED_REALM"; pause ;;
496:      5) select_realm && restart_realm "$SELECTED_REALM"; pause ;;
497:      6) interactive_logs; pause ;;
499:      8) select_realm && start_and_launch "$SELECTED_REALM"; pause ;;
500:      9) select_realm && launch_client "$SELECTED_REALM"; pause ;;
511:  blaine-realm-control --status
512:  blaine-realm-control --start-all
513:  blaine-realm-control --stop-all
514:  blaine-realm-control --start <realm-slug>
515:  blaine-realm-control --stop <realm-slug>
516:  blaine-realm-control --restart <realm-slug>
517:  blaine-realm-control --launch <realm-slug>
518:  blaine-realm-control --start-and-launch <realm-slug>
519:  blaine-realm-control --logs <realm-slug> [worldserver|database|authserver]
520:  blaine-realm-control --version
531:case "${1:-}" in
533:  --status) show_status ;;
534:  --start-all) start_all ;;
535:  --stop-all) stop_all ;;
536:  --start)
538:    start_realm "$2"
540:  --stop)
542:    stop_realm "$2"
544:  --restart)
546:    restart_realm "$2"
548:  --launch)
550:    launch_client "$2"
552:  --start-and-launch)
554:    start_and_launch "$2"
556:  --logs)
558:    show_logs "$2" "${3:-worldserver}"
560:  --version) printf 'blAIne Realm Control %s\n' "$VERSION" ;;
561:  --help|-h) usage ;;

================================================================
END REALM CONTROL INTERFACE AUDIT
================================================================
(deck@steamdeck ~)$

## Assistant

This first version creates a functional **local-only dashboard**. It includes:

- Individual **Start, Stop, Restart, Logs, and Launch Client** controls
- **Start All** and **Stop All**
- Shared authserver status
- CPU, memory, uptime, health, and restart statistics
- A management-command input with visible output
- No arbitrary Linux shell access
- No changes to Realm Control itself

Run this single block:

```bash
{
  echo "================================================================"
  echo "BEGIN REALM WEB DASHBOARD INSTALL"
  echo "================================================================"

  APP_DIR="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web"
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
    "/home/deck/.local/bin/blaine-realm-control",
)

DOCKER = os.environ.get("BLAINE_DOCKER_BIN", "/home/deck/bin/docker")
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

The management-command field in this first build controls Realm Control itself. AzerothCore in-game commands such as `server info`, `announce`, `saveall`, or account operations will require a separate local SOAP connection for each worldserver; that can be added after this dashboard is verified.

## User

================================================================
BEGIN REALM WEB DASHBOARD INSTALL
================================================================

== Validate Python application ==

== Stop prior prototype process, if present ==

== Start dashboard ==
[1] 206459
PID: 206459
URL: http://127.0.0.1:8765
Log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web/realm-web.log

== Verify process ==
 206459 S          00:02 python3 /run/media/deck/blAIne-476GB-SAM/Azerothcor

== Verify HTTP status endpoint ==
{
    "ok": true,
    "generated_at": "2026-07-20T23:48:19.784738+00:00",
    "controller": "/home/deck/.local/bin/blaine-realm-control",
    "controller_version": "blAIne Realm Control 3.1.1",
    "shared": {
        "authserver": {
            "container": "blaine-ac-vanilla-wotlk-authserver",
            "exists": true,
            "status": "exited",
            "health": "none",
            "started_at": "2026-07-20T23:23:39.068070128Z",
            "restart_count": 0,
            "state": "stopped",
            "stats": {}
        },
        "database": {
            "container": "blaine-ac-vanilla-wotlk-database",
            "exists": true,
            "status": "exited",
            "health": "unhealthy",
            "started_at": "2026-07-20T23:23:32.642857477Z",
            "restart_count": 0,
            "state": "stopped",
            "stats": {}
        }
    },
    "realms": [
        {
            "slug": "vanilla-wotlk",
            "name": "Vanilla WotLK",
            "id": 1,
            "port": 8085,
            "worldserver": {
                "container": "blaine-ac-vanilla-wotlk-worldserver",
                "exists": true,
                "status": "exited",
                "health": "none",
                "started_at": "2026-07-20T23:23:39.497312531Z",
                "restart_count": 0,
                "state": "stopped",
                "stats": {}
            },
            "database": {
                "container": "blaine-ac-vanilla-wotlk-database",
                "exists": true,
                "status": "exited",
                "health": "unhealthy",
                "started_at": "2026-07-20T23:23:32.642857477Z",
                "restart_count": 0,
                "state": "stopped",
                "stats": {}
            }
        },
        {
            "slug": "faction-free",
            "name": "Faction Free",
            "id": 2,
            "port": 8086,
            "worldserver": {
                "container": "blaine-ac-faction-free-worldserver",
                "exists": true,
                "status": "exited",
                "health": "none",
                "started_at": "2026-07-20T23:23:46.353629017Z",
                "restart_count": 0,
                "state": "stopped",
                "stats": {}
            },
            "database": {
                "container": "blaine-ac-faction-free-database",
                "exists": true,
                "status": "exited",
                "health": "unhealthy",
                "started_at": "2026-07-20T23:23:39.882930405Z",
                "restart_count": 0,
                "state": "stopped",
                "stats": {}
            }
        },
        {
            "slug": "wargoblin",
            "name": "Worgoblin",
            "id": 3,
            "port": 8087,
            "worldserver": {
                "container": "blaine-ac-wargoblin-worldserver",
                "exists": true,
                "status": "exited",
                "health": "none",
                "started_at": "2026-07-20T23:23:53.244507227Z",
                "restart_count": 0,
                "state": "stopped",
                "stats": {}
            },
            "database": {
                "container": "blaine-ac-wargoblin-database",
                "exists": true,
                "status": "exited",
                "health": "unhealthy",
                "started_at": "2026-07-20T23:23:46.78505874Z",
                "restart_count": 0,
                "state": "stopped",
                "stats": {}
            }
        },
        {
            "slug": "arac",
            "name": "ARAC",
            "id": 4,
            "port": 8088,
            "worldserver": {
                "container": "blaine-ac-arac-worldserver",
                "exists": true,
                "status": "exited",
                "health": "none",
                "started_at": "2026-07-20T23:24:00.083224411Z",
                "restart_count": 0,
                "state": "stopped",
                "stats": {}

== Open dashboard ==

================================================================
END REALM WEB DASHBOARD INSTALL
================================================================
(deck@steamdeck ~)$

## Assistant

The dashboard installed correctly and the API is responding.

Current verified state:

- Web interface: `http://127.0.0.1:8765`
- Realm Control: version `3.1.1`
- Dashboard process: running
- All five realms and shared services: currently reported **stopped**
- Individual **Start** buttons should be enabled
- Individual **Stop/Restart** buttons should be disabled
- **Start All** should be available at the top

Open the dashboard and press **Start All**. The command-results panel should show Realm Control’s output while it starts the shared database, shared authserver, and each worldserver in order.

After it completes, the realm cards should change to **Running** and begin showing CPU, memory, and uptime. Send a screenshot or paste the command-results panel if anything behaves incorrectly.

## User

[Image attachment]

it loads, but doesn't start the servers

## Assistant

The page is stuck waiting for the **Start All** request to finish. The yellow banner is a symptom; we need to see where the backend command is blocked.

Run this diagnostic block without closing the dashboard:

```bash
{
  echo "================================================================"
  echo "BEGIN REALM WEB START-ALL DIAGNOSTIC"
  echo "================================================================"

  APP_DIR="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web"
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
  /home/deck/bin/docker ps -a \
    --filter 'name=blaine-ac-' \
    --format 'table {{.Names}}\t{{.Status}}' \
    2>&1 || true

  echo
  echo "================================================================"
  echo "END REALM WEB START-ALL DIAGNOSTIC"
  echo "================================================================"
}
```

Paste the complete output. Do not press **Start All** again yet.

## User

================================================================
BEGIN REALM WEB START-ALL DIAGNOSTIC
================================================================

== Dashboard process tree ==
    PID    PPID STAT     ELAPSED WCHAN                        COMMAND
 206459  203007 S          05:25 poll_schedule_timeout.constp python3 /run/m
 159456    2316 Ssl        35:12 poll_schedule_timeout.constp /usr/bin/konso

== Dashboard log ==
nohup: ignoring input
blAIne Realm Web listening at http://127.0.0.1:8765
Controller: /home/deck/.local/bin/blaine-realm-control
Docker: /home/deck/bin/docker
[2026-07-20 16:48:19] 127.0.0.1 "GET /api/status HTTP/1.1" 200 -
[2026-07-20 16:52:35] 127.0.0.1 "GET / HTTP/1.1" 200 -
[2026-07-20 16:52:35] 127.0.0.1 "GET /favicon.ico HTTP/1.1" 204 -
[2026-07-20 16:52:36] 127.0.0.1 "GET /api/status HTTP/1.1" 200 -
[2026-07-20 16:52:44] 127.0.0.1 "GET /api/status HTTP/1.1" 200 -
[2026-07-20 16:53:19] 127.0.0.1 "POST /api/action HTTP/1.1" 200 -
[2026-07-20 16:53:22] 127.0.0.1 "GET /api/status HTTP/1.1" 200 -
[2026-07-20 16:53:27] 127.0.0.1 "GET /api/status HTTP/1.1" 200 -
[2026-07-20 16:53:35] 127.0.0.1 "GET /api/status HTTP/1.1" 200 -
[2026-07-20 16:53:42] 127.0.0.1 "GET /api/status HTTP/1.1" 200 -

== Active Realm Control processes ==
159456 /usr/bin/konsole --hold -e /home/deck/.local/bin/blaine-realm-control

== Current container states ==
NAMES                                         STATUS
blaine-ac-wargoblin-worldserver               Up 37 seconds
blaine-ac-wargoblin-db-import                 Exited (0) 3 hours ago
blaine-ac-ultimate-worldserver                Up 23 seconds
blaine-ac-ultimate-db-import                  Exited (0) 3 hours ago
blaine-ac-ultimate-client-data-init           Exited (0) 3 hours ago
blaine-ac-ultimate-database                   Up 30 seconds (healthy)
blaine-ac-arac-worldserver                    Up 30 seconds
blaine-ac-arac-db-import                      Exited (0) 3 hours ago
blaine-ac-arac-database                       Up 37 seconds (healthy)
blaine-ac-arac-client-data-init               Exited (0) 3 hours ago
blaine-ac-wargoblin-database                  Up 44 seconds (healthy)
blaine-ac-wargoblin-client-data-init          Exited (0) 3 hours ago
blaine-ac-faction-free-db-import              Exited (0) 3 hours ago
blaine-ac-vanilla-wotlk-db-import             Exited (0) 3 hours ago
blaine-ac-vanilla-wotlk-client-data-init      Exited (0) 3 hours ago
blaine-ac-faction-free-worldserver            Up 44 seconds
blaine-ac-faction-free-database               Up 51 seconds (healthy)
blaine-ac-vanilla-wotlk-worldserver           Up 51 seconds
blaine-ac-vanilla-wotlk-authserver            Up 52 seconds
blaine-ac-vanilla-wotlk-database              Up 58 seconds (healthy)
blaine-ac-baseline-worldserver                Exited (0) 3 days ago
blaine-ac-baseline-authserver                 Exited (0) 3 days ago
blaine-ac-baseline-client-data-init           Exited (0) 3 days ago
blaine-ac-baseline-db-import                  Exited (0) 3 days ago
blaine-ac-baseline-database                   Up 3 hours (healthy)
buildx_buildkit_blaine-ac-baseline-builder0   Up 3 hours

================================================================
END REALM WEB START-ALL DIAGNOSTIC
================================================================
(deck@steamdeck ~)

## Assistant

The servers **did start successfully**. Your diagnostic shows all five worldservers running, the shared authserver running, and every active database healthy.

The screenshot was taken while **Start All** was still processing. Startup took roughly 44 seconds, but the dashboard froze its status display during the operation, making it appear stalled. There is also a UI bug that can leave the static buttons disabled afterward.

This patch keeps status cards refreshing during startup and correctly unlocks every button when the operation completes:

```bash
{
  echo "================================================================"
  echo "BEGIN REALM WEB LIVE-STATUS FIX"
  echo "================================================================"

  APP_DIR="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web"
  APP="$APP_DIR/realm_web.py"
  PID_FILE="$APP_DIR/realm-web.pid"
  LOG_FILE="$APP_DIR/realm-web.log"

  python3 - <<'PY'
from pathlib import Path

path = Path(
    "/run/media/deck/blAIne-476GB-SAM/Azerothcore/"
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

After reloading, the cards should show the currently running servers. During later start or stop operations, their status will update every three seconds instead of remaining visually frozen.

## User

================================================================
BEGIN REALM WEB LIVE-STATUS FIX
================================================================
Dashboard JavaScript patched successfully.

== Validate application ==

== Restart dashboard ==
[1]+  Terminated                 nohup python3 "$APP" > "$LOG_FILE" 2>&1
[1] 215509

== Verify dashboard ==
 215509 S          00:02 python3 /run/media/deck/blAIne-476GB-SAM/Azerothcor
Controller: blAIne Realm Control 3.1.1
Shared authserver: running
Traceback (most recent call last):
  File "<string>", line 7, in <module>
    print(f"{realm[name]}: {realm[worldserver][state]}")
                   ^^^^
NameError: name 'name' is not defined

== Reload dashboard ==

================================================================
END REALM WEB LIVE-STATUS FIX
================================================================
(deck@steamdeck ~)$

## Assistant

The dashboard patch installed and the new web process is running. The traceback came only from my final **status-printing verification snippet**; shell quoting removed the dictionary-key quotes. It did not affect the dashboard or servers.

Reload the existing browser tab with **Ctrl+Shift+R**. To verify the backend cleanly:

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

The page should now show all five realms as running and continue refreshing their status during subsequent operations.

## User

blAIne Realm Control
AzerothCore multi-realm operations dashboard
blAIne Realm Control 3.1.1
Last refresh: 4:56:47 PM
Start All
Stop All
Refresh Status
Shared Services
Shared Authentication
blaine-ac-vanilla-wotlk-authserver
running
CPU
2.04%
Memory
14.02MiB / 14.46GiB
Uptime
3m
Restarts
—
Vanilla Shared Database
blaine-ac-vanilla-wotlk-database
running
CPU
0.39%
Memory
162.4MiB / 14.46GiB
Uptime
4m
Restarts
—
Realms
Vanilla WotLK
Realm 1 · Port 8085
running
CPU
88.92%
Memory
1.338GiB / 14.46GiB
Uptime
3m
World Restarts
—
Database
running
Health
not configured
Start
Stop
Restart
Logs
Launch Client
Faction Free
Realm 2 · Port 8086
running
CPU
89.50%
Memory
1.356GiB / 14.46GiB
Uptime
3m
World Restarts
—
Database
running
Health
not configured
Start
Stop
Restart
Logs
Launch Client
Worgoblin
Realm 3 · Port 8087
running
CPU
89.82%
Memory
1.281GiB / 14.46GiB
Uptime
3m
World Restarts
—
Database
running
Health
not configured
Start
Stop
Restart
Logs
Launch Client
ARAC
Realm 4 · Port 8088
running
CPU
89.81%
Memory
1.518GiB / 14.46GiB
Uptime
3m
World Restarts
—
Database
running
Health
not configured
Start
Stop
Restart
Logs
Launch Client
Ultimate
Realm 5 · Port 8089
running
CPU
89.78%
Memory
1.802GiB / 14.46GiB
Uptime
3m
World Restarts
—
Database
running
Health
not configured
Start
Stop
Restart
Logs
Launch Client
Management Command

Vanilla WotLK
status
Run
Realm Control commands only. Type help for the allowlist.
SUCCESS: start-all

Starting shared Vanilla database and authentication services...
Starting Vanilla WotLK worldserver...
 Container blaine-ac-vanilla-wotlk-worldserver Running 
Starting Faction Free database...
Starting Faction Free worldserver...
 Container blaine-ac-faction-free-worldserver Running 
Starting Wargoblin database...
Starting Wargoblin worldserver...
 Container blaine-ac-wargoblin-worldserver Running 
Starting ARAC database...
Starting ARAC worldserver...
 Container blaine-ac-arac-worldserver Running 
Starting Ultimate database...
Starting Ultimate worldserver...
 Container blaine-ac-ultimate-worldserver Running 
All five realms are online.
Recent Logs

Vanilla WotLK

Worldserver
Load Logs
Select a realm and log target.


it works I have successfully shut down all servers.

## Assistant

Confirmed. The first dashboard version is operational:

- **Start All** successfully starts the shared services and all five realms.
- **Stop All** successfully shuts everything down.
- Individual realm controls are present and state-aware.
- Status, CPU, memory, uptime, logs, launch controls, and command output are displaying correctly.

One metric to watch: the worldservers showed roughly **89% CPU each immediately after startup**. That may be temporary initialization activity; we should verify whether it falls after several minutes before treating it as a problem.

The next practical step is converting the dashboard from a temporary `nohup` process into a persistent user service so it starts automatically and can be cleanly restarted.

## User

lets do it

## Assistant

This converts the dashboard from the temporary `nohup` process into a persistent **systemd user service** that starts automatically when you log in and restarts after failures.

```bash
{
  echo "================================================================"
  echo "BEGIN REALM WEB SYSTEMD INSTALL"
  echo "================================================================"

  APP_DIR="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web"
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
WorkingDirectory=/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web
ExecStart=/usr/bin/python3 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web/realm_web.py
Environment=PYTHONUNBUFFERED=1
Environment=BLAINE_REALM_WEB_HOST=127.0.0.1
Environment=BLAINE_REALM_WEB_PORT=8765
Environment=BLAINE_REALM_CONTROL=/home/deck/.local/bin/blaine-realm-control
Environment=BLAINE_DOCKER_BIN=/home/deck/bin/docker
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

## User

{
  echo "================================================================"
  echo "BEGIN REALM WEB SYSTEMD INSTALL"
  echo "================================================================"

  APP_DIR="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web"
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
WorkingDirectory=/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web
ExecStart=/usr/bin/python3 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web/realm_web.py
Environment=PYTHONUNBUFFERED=1
Environment=BLAINE_REALM_WEB_HOST=127.0.0.1
Environment=BLAINE_REALM_WEB_PORT=8765
Environment=BLAINE_REALM_CONTROL=/home/deck/.local/bin/blaine-realm-control
Environment=BLAINE_DOCKER_BIN=/home/deck/bin/docker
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

## Assistant

That is the install command itself, not the result.

Run the entire block in Konsole, then paste the output beginning with:

```text
BEGIN REALM WEB SYSTEMD INSTALL
```

and ending with:

```text
END REALM WEB SYSTEMD INSTALL
```

## User

sorry. lets try this again, I moved locations. but I think we have a problem with the ARAC server.

## User

I just started all the servers

## Assistant

Let’s isolate ARAC without touching the other four realms. Run this one diagnostic block:

```bash
{
  echo "================================================================"
  echo "BEGIN ARAC STARTUP DIAGNOSTIC"
  echo "================================================================"

  echo
  echo "== Realm Control status =="
  /home/deck/.local/bin/blaine-realm-control --status 2>&1 || true

  echo
  echo "== ARAC container states =="
  /home/deck/bin/docker ps -a \
    --filter 'name=blaine-ac-arac-' \
    --format 'table {{.Names}}\t{{.Status}}\t{{.Image}}' \
    2>&1 || true

  echo
  echo "== ARAC worldserver recent logs =="
  /home/deck/.local/bin/blaine-realm-control \
    --logs arac worldserver 2>&1 || true

  echo
  echo "== ARAC database recent logs =="
  /home/deck/.local/bin/blaine-realm-control \
    --logs arac database 2>&1 || true

  echo
  echo "================================================================"
  echo "END ARAC STARTUP DIAGNOSTIC"
  echo "================================================================"
}
```

Paste the complete output.

## User

sorry, nevermind. it is showing solid now. ok. so I don't have the we interface running yet, but all the servers are up and running

## Assistant

Good. ARAC is not currently showing a server failure, and all five realms are running.

The remaining task is only to install/start the persistent web dashboard service. Run the existing block above labeled:

**`BEGIN REALM WEB SYSTEMD INSTALL`**

It will not restart or stop any realm. It only replaces the temporary dashboard process with the persistent user service. Paste its complete output afterward.

## User

================================================================
BEGIN REALM WEB SYSTEMD INSTALL
================================================================

== Verify dashboard application ==

== Stop temporary nohup dashboard ==

== Create systemd user service ==

== Enable and start service ==
Created symlink '/home/deck/.config/systemd/user/default.target.wants/blaine-realm-web.service' → '/home/deck/.config/systemd/user/blaine-realm-web.service'.

== Service status ==
● blaine-realm-web.service - blAIne AzerothCore Realm Web Dashboard
     Loaded: loaded (/home/deck/.config/systemd/user/blaine-realm-web.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-07-21 03:34:37 MST; 3s ago
 Invocation: 2ea4deafbe624b2283612b9a28d9792d
   Main PID: 37641 (python3)
      Tasks: 1 (limit: 17649)
     Memory: 14.5M (peak: 15.6M)
        CPU: 140ms
     CGroup: /user.slice/user-1000.slice/user@1000.service/app.slice/blaine-realm-web.service
             └─37641 /usr/bin/python3 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/control-web/realm_web.py

Jul 21 03:34:37 steamdeck systemd[1323]: Started blAIne AzerothCore Realm Web Dashboard.
Jul 21 03:34:38 steamdeck python3[37641]: blAIne Realm Web listening at http://127.0.0.1:8765
Jul 21 03:34:38 steamdeck python3[37641]: Controller: /home/deck/.local/bin/blaine-realm-control
Jul 21 03:34:38 steamdeck python3[37641]: Docker: /home/deck/bin/docker

== HTTP verification ==
Dashboard API: responding
Controller: blAIne Realm Control 3.1.1
Shared authserver: running
Vanilla WotLK: running
Faction Free: running
Worgoblin: running
ARAC: running
Ultimate: running

Dashboard URL: http://127.0.0.1:8765

================================================================
END REALM WEB SYSTEMD INSTALL
================================================================
(deck@steamdeck ~)$

## Assistant

The persistent installation is complete and verified.

- `blaine-realm-web.service` is **enabled**
- The service is **active and running**
- Dashboard: `http://127.0.0.1:8765`
- Realm Control `3.1.1` is connected
- Shared authserver is running
- Vanilla WotLK, Faction Free, Worgoblin, ARAC, and Ultimate are all running
- The dashboard will now start automatically with your user session
- The dashboard service is independent of the realm processes, so restarting it does not stop the servers

The temporary `nohup` launch is no longer needed.

## User

ok, I need a persistent way to start up the web service easily

## Assistant

The service already starts automatically with your user session. For a persistent one-click method, create an application launcher that starts the service if necessary and opens the dashboard.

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

After installation, search the application menu for **blAIne Realm Dashboard**. Opening it will start `blaine-realm-web.service` when necessary and load `http://127.0.0.1:8765`.

## User

that opens discover and it just sits there saying "loading"

## Assistant

The service is likely fine; the launcher is handing the URL to the wrong application. KDE appears to have Discover registered as the web handler.

Run this audit so we can point the launcher directly at your installed browser instead of using `xdg-open`:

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

Paste the complete output. We will then replace the launcher’s `xdg-open` call with the exact browser installed on your Steam Deck.

## User

================================================================
BEGIN DASHBOARD BROWSER HANDLER AUDIT
================================================================

== Dashboard service ==
active
Dashboard API: responding

== Current web-browser association ==
com.google.Chrome.desktop
com.google.Chrome.desktop
com.google.Chrome.desktop

== Installed browser commands ==
/usr/bin/flatpak

== Relevant Flatpak applications ==
com.google.Chrome       Google Chrome

== Existing dashboard launcher ==
[Desktop Entry]
Type=Application
Name=blAIne Realm Dashboard
Comment=Start and open the AzerothCore realm control dashboard
Exec=/home/deck/.local/bin/blaine-realm-web-open
Icon=applications-system
Terminal=false
Categories=Game;System;
StartupNotify=true

================================================================
END DASHBOARD BROWSER HANDLER AUDIT
================================================================
(deck@steamdeck ~)$

## Assistant

The service and dashboard are healthy. The failure is only the `xdg-open` browser handoff. We’ll bypass it and launch the installed Chrome Flatpak directly.

Run this patch:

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

This should open Chrome directly to the dashboard instead of sending the local URL through Discover.

## User

and that did work, but if I restart my computer, how do I do this manually without having to remember that script

## Assistant

You do not need to remember or run the script.

After restarting:

1. Enter **Desktop Mode**.
2. Open the KDE application menu.
3. Search for **blAIne Realm Dashboard**.
4. Click it.

The launcher will:

- Start `blaine-realm-web.service` if it is not already running.
- Wait for the dashboard to respond.
- Open it directly in Chrome.

There is also a desktop shortcut named **blAIne Realm Dashboard**. You can right-click the application-menu entry and select **Pin to Task Manager** or **Add to Favorites** for permanent one-click access.

The service itself is already enabled to start automatically when your desktop user session starts; the launcher primarily opens the browser and repairs the service automatically if needed.

## User

can I use that in gaming mode to start the server and run wow in gaming mode?

## Assistant

Yes. The intended Gaming Mode workflow would be:

1. Launch **blAIne Realm Dashboard** from your Steam Library.
2. The shortcut starts `blaine-realm-web.service` if needed and opens the dashboard in Chrome.
3. Use **Start All** or start one realm.
4. Press that realm’s **Launch Client** button.
5. WoW launches through the existing working Steam shortcut and Proton setup.

Steam officially supports adding desktop applications as non-Steam shortcuts so they appear in Gaming Mode. It also supports running multiple apps simultaneously and switching between them with the **Steam** button. citeturn712786search0turn712786search1

So you would be able to switch between:

- Realm Dashboard in Chrome
- World of Warcraft
- Steam’s Gaming Mode interface

The current desktop launcher is not automatically in your Steam Library yet. We need to add `/home/deck/.local/bin/blaine-realm-web-open` as a non-Steam game named **blAIne Realm Dashboard**. Once added, you will not need Desktop Mode to start the servers or launch WoW.

## User

ok, I now have a functioning vanilla, faction free, worgoblin, and arac servers working. I think it's time to have codex look at all the configurations, have it find the best way to create my ultimate server with all races all classes, with worgen and goblin races, with TRUE faction free. I'd like to discuss the implications of mixing these mods and the best approach to make them all work together. if I remember correctly, there was an issue with certain mods needing to be installed in a particular order when I was going to try to do this on my own. but I'm sure codex can figure it out

## Assistant

Yes. This is the correct point to bring Codex in, but the task should begin as a **read-only integration audit**, not “install all three modules into Ultimate.”

The main risk is not compilation. It is silently producing a server that starts but has broken character creation, missing spells, incorrect faction behavior, conflicting DBC records, or a client patch that overwrites another patch.

## The installation-order issue is real

ARAC and Worgoblin both modify the same layers:

- ARAC requires world-database SQL, modified server DBC files, and a client `Patch-A.MPQ`. citeturn775084view0
- Worgoblin also replaces server DBC files, requires a client folder named `patch-A.MPQ`, modifies the client heavily, and requires the modified executable that bypasses signature checks. Its upstream repository is also explicitly marked as no longer maintained. citeturn775084view1
- AzerothCore automatically executes SQL supplied by installed modules, while module READMEs can require additional manual SQL or DBC steps. That means blindly placing several modules in `modules/` can apply overlapping database mutations without giving us a meaningful integration plan. citeturn775084view3

Therefore, **install order alone is not the solution**. If ARAC is installed after Worgoblin, it may overwrite Worgoblin DBC or client changes. If Worgoblin is installed afterward, it may restore the races while removing some ARAC class combinations. SQL files can similarly overwrite the same rows in tables such as:

- `playercreateinfo`
- `playercreateinfo_skills`
- `playercreateinfo_action`
- `player_race_stats`
- `item_template`
- `quest_template`
- `creature_template`
- `spell_script_names`

The correct solution is a **semantic merge** into one Ultimate implementation.

## Recommended ownership model

Each component should own a specific layer.

### Worgoblin owns the race implementation

Worgoblin should remain authoritative for:

- Worgen and Goblin race IDs
- Character-selection buttons and interface changes
- Race models, textures, animations, sounds and cinematics
- Race-specific display and faction data
- Worgen/Goblin starting records
- The patched `Wow.exe`
- The base Ultimate client patch structure

### ARAC owns the legal race/class combinations

ARAC should provide:

- The expanded race/class eligibility matrix
- Class-specific starting spells
- Skills and weapon proficiencies
- Starting action bars
- Starting equipment
- Base stats
- Class trainer compatibility

However, its DBC tables must be merged into the Worgoblin DBCs at the **record level**. We should not simply copy ARAC’s DBC files over Worgoblin’s files.

### Faction Free owns interaction policy

Faction Free should control:

- Cross-faction groups
- Guilds
- Chat
- Trade
- Mail
- Auction access
- Dungeon and raid grouping
- Resurrection, buffs and summons
- LFG behavior
- Nameplate and unit friendliness

Race identity should still exist internally. Worgen can remain canonically Alliance and Goblins canonically Horde while the server removes gameplay restrictions between them.

That is safer than rewriting every character as neutral because WoW’s quests, reputation systems, guards, taxi routes, battlegrounds and many scripts use the internal team or race mask.

## What “TRUE faction free” needs to mean

There are several distinct levels.

### Recommended Ultimate definition

Players of every race can:

- Group and raid together
- Join the same guild
- Trade, mail and communicate
- Use shared auction infrastructure
- Queue for PvE together
- Heal, buff, resurrect and summon one another
- Enter most friendly facilities together
- Appear friendly rather than hostile to one another

But:

- Races retain their canonical team internally.
- Original race starting zones remain intact.
- Faction-specific quest stories remain mostly intact.
- Battlegrounds still create opposing teams for the duration of the match.
- World PvP behavior remains separately configurable.

This produces a faction-free **player ecosystem** without dismantling every assumption in the WotLK content database.

### Full world neutrality

Allowing Orcs to use Stormwind exactly like Humans, Humans to accept all Horde quests, everyone to use every taxi node, and every reputation to function identically is a much larger content conversion. It would require auditing:

- NPC faction templates
- Guard AI
- Quest race and team masks
- Reputation spillover
- Hostile-area triggers
- Taxi nodes and paths
- Inns and bind points
- Vendors and trainers
- Battleground and world-PvP scripts
- Cinematics and phased content

That can be done, but it should be treated as a separate phase after the combined race/class server is stable.

Also, the official `mod-cfbg` is not a general faction-free solution; it changes faction assignment only inside battlegrounds. citeturn775084view2

## Specific problem areas Codex must examine

### 1. Client patch collision

Both ARAC and Worgoblin use `Patch-A.MPQ`. Ultimate should have **one consolidated `Data/patch-A.MPQ`**, not two patches relying on load order.

Codex should inventory every file in both patches and classify them as:

- Identical
- Present in only one source
- Binary DBC conflict
- XML/Lua interface conflict
- Model or texture conflict

The resulting Ultimate client patch should use Worgoblin as the structural base, then merge ARAC’s DBC records into it.

### 2. Server DBC collision

Client and server DBC data must agree. A character option visible in the client but absent from the server DBC set can cause rejection, incorrect creation, or undefined behavior.

Ultimate needs one authoritative DBC directory generated from the merged client data.

### 3. Character-creation SQL

Worgen and Goblin combinations for every class will require valid records for each combination. A character being visible at character selection is not enough.

Each combination needs validation for:

- Spawn map and coordinates
- Starting level
- Stats
- Health and power type
- Skills
- Languages
- Spells
- Actions
- Equipment
- Class trainer access
- Race and class quests

The difficult combinations will probably be:

- Worgen and Goblin Druids
- Worgen and Goblin Paladins
- Worgen and Goblin Shamans
- Death Knights
- Any class requiring race-specific forms, totems or mounts

### 4. Special models and class mechanics

“All races, all classes” does not automatically create missing visual assets.

Codex must inspect how ARAC handles:

- Druid forms
- Shaman totems
- Paladin mounts
- Death Knight initialization
- Priest racial spells
- Race-specific class quests
- Form restoration after polymorph or transformation

There are historical custom-race issues involving transformations and model restoration, so this needs explicit testing rather than assuming compilation proves correctness. citeturn361167search30

### 5. Source and hook interaction

AzerothCore modules normally extend the core through hooks, but modules can also require new hooks or direct core modifications. Multiple modules can compile while still applying conflicting behavior to the same player event. citeturn775084view4

Codex should map every hook used by:

- ARAC
- Worgoblin
- Faction Free
- AHBot, if Ultimate retains it

It should flag hooks that modify:

- Character creation
- Login
- Team calculation
- Reputation
- Group eligibility
- Guild eligibility
- Chat routing
- Unit hostility
- Battleground assignment

## Best construction approach

Do not mutate the working ARAC, Worgoblin or Faction Free realms.

Ultimate should be rebuilt as a clean integration target:

1. Use the same pinned AzerothCore base commit as the verified realms.
2. Create a dedicated Ultimate integration branch.
3. Preserve the four working realms as reference implementations.
4. Copy modules into a staging area but prevent automatic SQL application initially.
5. Generate a complete conflict manifest.
6. Merge source changes deliberately.
7. Produce one consolidated SQL migration.
8. Produce one consolidated server DBC set.
9. Produce one consolidated Ultimate client patch.
10. Initialize a fresh Ultimate world and character database.
11. Run automated database assertions.
12. Perform an explicit race/class/faction test matrix.

Because Ultimate is still effectively a placeholder, rebuilding its databases is preferable to trying to preserve partially modified state.

## Codex’s first assignment

Codex is appropriate for this because the local CLI can inspect a repository, compare files, run commands and tests, and explain an unfamiliar codebase. The initial task should explicitly prohibit changes so it produces evidence before implementation. citeturn771858search0turn771858search4

Use this as the audit brief:

```text
Perform a READ-ONLY integration audit for the AzerothCore Ultimate realm.

Do not modify files, databases, Docker containers, client profiles, Git
branches, or running services. Do not run worldserver database updates.

Project root:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore

Known working reference implementations:
  Vanilla WotLK
  Faction Free
  Worgoblin
  ARAC

Target:
  Ultimate

Pinned upstream states already selected by the project:
  AzerothCore base: 34a8bd6655c02448d3da6195dcd00647f634dde3
  Faction Free upstream: 14c62fee2f97df3bb52b3ac5ffcc5686ec05a2fa
  Worgoblin upstream: 818ab38c0b2d99f3c6faf634f21d1e8c6c9dee1a
  ARAC upstream: 3f605e09c656eb3b620ef2d70c7ef61808c1cfb0

Objective:
Create an Ultimate realm supporting:
  1. Worgen and Goblin playable races.
  2. Every supported class for every playable race.
  3. Cross-faction social and PvE gameplay.
  4. Shared groups, guilds, chat, trade, mail, auction access, LFG,
     healing, resurrection, buffs and summons.
  5. Canonical race identity retained internally unless a specific
     subsystem requires an override.
  6. Existing Vanilla, Faction Free, Worgoblin and ARAC realms remain
     untouched.

Audit all relevant:
  - Git repositories and commit states
  - Dockerfiles and Compose files
  - Build contexts
  - Modules and source hooks
  - Core patches
  - worldserver configuration
  - Module configuration
  - SQL files and SQL import behavior
  - Server DBC files
  - Client patches and unpacked MPQ directories
  - Patched Wow.exe files
  - Realm Control integration
  - Runtime data mounts

For SQL, report:
  - Every table touched by more than one component
  - Primary-key or unique-key collisions
  - UPDATE/DELETE overlap
  - Order-dependent statements
  - Non-idempotent statements
  - Required merge precedence
  - Missing rows for Worgen/Goblin race-class combinations

For DBC/client data, report:
  - Every overlapping path
  - Every DBC modified by both ARAC and Worgoblin
  - Whether files are identical or divergent
  - Record-level merge requirements
  - GlueXML, Lua, model, texture or interface conflicts
  - A recommended single Ultimate patch layout
  - A recommended single Ultimate server DBC layout

For C++/Lua/module code, report:
  - Hooks used by each component
  - Duplicate symbols
  - Conflicting player lifecycle behavior
  - Team/faction assumptions
  - Race-mask and class-mask assumptions
  - Direct core modifications
  - Compile-order or initialization-order dependencies

Define the difference between:
  - Cross-faction social/PvE functionality
  - Cross-faction battleground functionality
  - Full neutral cities/quests/reputations

Deliver:
  1. Executive summary
  2. Current architecture map
  3. Conflict matrix
  4. Risk-ranked findings
  5. Recommended ownership/precedence for each conflicting subsystem
  6. Proposed Ultimate build architecture
  7. Proposed deterministic SQL migration order
  8. Proposed merged DBC/client-patch process
  9. Automated validation plan
  10. In-game race/class/faction acceptance-test matrix
  11. Exact files that would need modification in a later implementation
  12. Questions requiring an explicit human design

## User

I said we are discussing this

## User

I want to go through and remove ALL ambiguity before we start this. I'm not merging OTHER PEOPLES MODS INTO ONE! I'm creating MY OWN MODULE THAT USES ALL OF THE MAIN ATTRIBUTES OF THE EXISTING ONES

## Assistant

Understood. **Ultimate is a new, original module**, not a bundle or merge of ARAC, Worgoblin, and Faction Free.

Those existing realms serve as:

- Working reference implementations
- Behavioral specifications
- Evidence of what must change in AzerothCore
- Test or comparison targets

They are **not** dependencies to stack together.

The correct architecture is closer to:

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

## Important boundary

The name “module” can be slightly misleading here. Some of the desired behavior can live in a normal AzerothCore server module, but **Worgen and Goblin support cannot be delivered entirely through server-side C++**.

Ultimate will likely consist of one governed project with several coordinated outputs:

1. **`mod-ultimate`**  
   C++ hooks, configuration, commands, validation, and runtime behavior.

2. **Ultimate database migration**  
   Character creation, skills, spells, actions, starting equipment, trainers, race/class masks, faction policy data, and any required content corrections.

3. **Ultimate server data set**  
   The authoritative DBC records used by the worldserver.

4. **Ultimate client package**  
   Client DBCs, interface files, models, textures, race-selection support, and other required assets.

5. **Ultimate-compatible client executable**  
   Only where the stock 3.3.5a executable cannot accept the added client data.

That is still **your own Ultimate implementation**. It is not “three modules installed together.”

## What Codex should actually do

Codex’s role should be:

- Study the four working servers
- Determine how each desired behavior is implemented
- Identify the minimum required mechanisms
- Separate reusable concepts from accidental implementation details
- Design an original unified architecture
- Produce a clean implementation plan
- Later write original Ultimate code and data

It should not begin by copying directories, applying SQL files, or placing other modules into Ultimate.

## The existing mods become requirements sources

For example:

### Worgoblin tells us

- What the 3.3.5a client lacks for Worgen and Goblin
- Which DBC records and client assets are necessary
- Which server tables must recognize the added races
- Which race-selection and character-creation assumptions must be overcome

It does **not** automatically become the base of Ultimate.

### ARAC tells us

- Which restrictions prevent arbitrary race/class combinations
- What initialization data each valid combination requires
- Which class mechanics depend on race-specific assets or records
- Where the core assumes Blizzard’s original race/class matrix

It does **not** become an installed dependency.

### Faction Free tells us

- Which AzerothCore systems enforce faction separation
- Which cross-faction behaviors can be enabled by configuration
- Which behaviors require hooks or source changes
- Which visual-hostility problems remain after server interaction rules are changed

It does **not** dictate Ultimate’s faction model.

## The first ambiguity to eliminate

We need a precise definition of **“TRUE faction free.”**

There are several different policies that can be implemented independently:

### Player cooperation

All players can:

- Group
- Raid
- Join guilds
- Trade
- Mail
- Chat
- Heal
- Buff
- Resurrect
- Summon
- Use LFG together

### Player friendliness

Opposite-origin players:

- Appear friendly
- Do not show red names
- Cannot attack one another outside designated PvP
- Are treated as allies by spell targeting and unit relations

### Shared world access

All races can:

- Enter both factions’ cities safely
- Use both sets of vendors and trainers
- Use both taxi networks
- Bind at both factions’ inns
- Access both factions’ auctioneers

### Shared content

All races can:

- Accept both factions’ quests
- Gain both factions’ reputations
- Complete faction-specific storylines
- Use faction-gated items and services

### PvP policy

We must decide separately how Ultimate handles:

- Duels
- World PvP
- Battleground teams
- Arenas
- Wintergrasp
- Hostile guards
- PvP flags
- Contested zones

Those are not one switch. “True faction free” needs an explicit answer for each layer.

## The second ambiguity: race identity

We need to decide whether characters retain an internal Alliance/Horde identity.

The safer model is:

```text
Race identity remains canonical.
Player cooperation restrictions are removed.
PvP teams are assigned only where required.
```

That means a Human remains internally Alliance and an Orc remains internally Horde, but they can cooperate normally.

The more invasive model is:

```text
All players belong to one neutral player faction.
```

That affects quests, reputations, guards, taxi systems, battlegrounds, scripts, and many core assumptions. It is possible, but it is a fundamentally larger rewrite.

## The third ambiguity: “all races, all classes”

We need to define whether this means every one of the ten WotLK classes for every playable race:

- Warrior
- Paladin
- Hunter
- Rogue
- Priest
- Death Knight
- Shaman
- Mage
- Warlock
- Druid

That creates special implementation requirements. For example:

- Every race needs valid Druid forms or an explicit shared-form policy.
- Every race needs Shaman totems or a shared-totem policy.
- Paladin mounts and class quests need a policy.
- Death Knight creation, display, spells, and starting sequence need validation.
- Priest racial abilities need to be retained, normalized, or removed.
- Race-specific languages need a defined policy.
- Starting zones must support combinations Blizzard never created.

## Recommended ownership principle

Ultimate should own every final decision:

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

The reference servers can answer “how does this currently work?” but no external module should remain authoritative over any Ultimate subsystem.

## The design process should therefore be

1. Define exact intended behavior.
2. Inventory every system affected.
3. Study the working implementations.
4. Write an Ultimate technical specification.
5. Decide what is server code, SQL, DBC,

## User

this is what I would like us to consider. the end goal of all of this is more like a WoW ecosystem. I would like to have everything needed in the MODULE in the module. I would like addons that compliment the modules if that makes sense. so maybe some resposibilites can be separated to different aspects of the ecosystem. this doesn't have to work the way it's always worked for others. I'm trying to find a new way to utilize wow and the modding system to create a new experience

## Assistant

That makes sense. The useful shift is to stop treating an AzerothCore “module” as only a folder of C++ hooks and start treating it as a **self-contained experience package**.

The physical files may still deploy into several locations, but the module repository remains the single source of truth for everything the experience requires.

## A better definition of “module”

For this project, a module could mean:

> A governed capability package containing server behavior, database changes, client data, interface addons, configuration, deployment logic, validation, and documentation for one coherent gameplay experience.

That is broader than the conventional AzerothCore module model, but it fits what you are building.

Conceptually:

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

This does **not** mean every file must physically remain inside `/modules/mod-ultimate` while the server runs. AzerothCore, the WoW client, and addons expect files in different runtime locations.

It means all those deployed files are generated, installed, versioned, and validated from one module-owned source tree.

## Responsibility should be separated by authority

The ecosystem can distribute responsibilities, but each layer needs a clear role.

### Server module: authoritative gameplay rules

The server should own anything that must be trusted:

- Which race/class combinations are legal
- Character creation validation
- Starting spells, skills, stats, equipment, and locations
- Faction relationships
- Group, guild, mail, trade, and chat permissions
- Spell targeting and friendliness
- PvP behavior
- Trainer and quest eligibility
- Server-side feature configuration
- Addon protocol validation

An addon cannot be trusted to enforce these. A modified or absent addon must not let a player bypass server rules.

### Database and data package: persistent world definition

The module’s SQL and data layer should own:

- Character initialization records
- Race and class mappings
- Trainers
- Vendors
- Quests
- Starting areas
- Faction relationships
- Creature and item data
- World content additions
- Migration history

The module should contain deterministic migrations rather than a collection of upstream SQL files that happen to run in a certain order.

### Client patch: capabilities the stock client cannot express

The client package should own things that Lua addons cannot add or safely replace:

- Worgen and Goblin race definitions
- Race/class button availability at character creation
- Client DBC records
- Models
- Textures
- Animations
- Cinematics
- GlueXML and login-screen support
- Character-selection assets
- Any required executable compatibility changes

This layer provides the client with the vocabulary needed to understand the experience.

### Addons: presentation, guidance, and interaction

Addons can become a major part of the experience rather than an afterthought.

They can provide:

- A redesigned character-creation assistant
- Explanations of unusual race/class combinations
- Faction-free social indicators
- Cross-faction group tools
- Realm-specific help and onboarding
- Feature configuration panels
- Custom reputation or alignment displays
- Server announcements and status panels
- Race/class compatibility information
- New-player tutorials
- Integrated support for realm commands
- Custom menus for ecosystem features

The addon should reflect and expose server behavior, not independently invent it.

## The server and addon can cooperate

The module can expose a defined addon communication protocol.

For example:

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

This gives the addon live knowledge of what the server supports.

A player opens the Ultimate addon, and it can show:

- Module version
- Enabled features
- Current faction policy
- Available race/class combinations
- PvP policy
- Special class mechanics
- Known compatibility restrictions

This is much better than hardcoding all behavior into addon Lua and hoping it matches the server.

## Addons could complement individual modules

Each major realm capability could have its own addon component:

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

`UltimateCore` could provide:

- Shared communications
- Version negotiation
- Configuration
- Common UI components
- Error reporting

The other addon components would load only when their corresponding capabilities are active.

That creates a real ecosystem rather than one enormous addon.

## Required, recommended, and optional addon functions

We should classify addon features carefully.

### Required client functionality

Something is required only when the experience is impossible without it.

Examples:

- Character-creation interface support for added races
- Client data required to display Worgen and Goblin correctly
- Any mandatory custom UI that replaces a broken stock interface

These should normally be shipped as part of the client profile, not left for the player to install manually.

### Recommended experience functionality

These improve the experience but do not determine game validity.

Examples:

- Faction-free social panel
- Race/class explanation tooltips
- Custom onboarding
- Server feature browser
- Compatibility warnings

The server still works if these are disabled.

### Optional convenience functionality

Examples:

- Custom unit frames
- Realm status display
- Quick commands
- Cosmetic interface elements
- Additional guides

This distinction prevents the server from depending too heavily on fragile Lua behavior.

## The module should have a manifest

A machine-readable manifest would make the ecosystem manageable.

For example:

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

Realm Control could eventually read that manifest instead of having every realm hardcoded.

## This opens a larger architecture

Ultimate does not have to be the last realm-specific experiment. You could build a general WoW ecosystem framework:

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

A realm could declare:

```text
Capabilities:
- all-races-all-classes
- faction-free-social
- custom-starting-zone
- shared-auction-house
- expanded-transmog
- custom-progression
```

The tooling would then validate that all required server, database, client, and addon components exist.

That is substantially more powerful than “copy a module into AzerothCore and compile it.”

## Ultimate should probably be one product, not one binary module

I would define Ultimate as one product composed of tightly governed components:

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

They all live in one repository or one controlled source tree and share one version number.

For example:

```text
Ultimate 0.4.2
Server module:       0.4.2
Database schema:     0.4.2
Server DBC package:  0.4.2
Client patch:        0.4.2
Addon protocol:      0.4
Addon suite:         0.4.2
```

The server could reject incompatible client or addon versions gracefully and provide a useful message.

## What this changes about the Codex audit

Codex should not ask:

> How do we combine three existing modules?

It should ask:

> What complete set of behaviors, data, assets, interfaces, and validation mechanisms are required to independently implement the Ultimate experience?

Its output should separate findings into:

- Behavioral requirements
- Server authority
- Database ownership
- Client requirements
- Addon opportunities
- Shared protocols
- Deployment requirements
- Validation requirements
- Reference implementation observations
- Original implementation plan

## Core design principle

The module should contain everything required to **produce** the experience, while the runtime distributes those outputs to the locations where WoW and AzerothCore require them.

That gives you both goals:

- A self-contained, portable, versioned module
- A coordinated ecosystem spanning server, database, client, addons, launcher, and control panel

The existing working realms are then laboratories. Ultimate becomes the first deliberately engineered ecosystem package rather than another conventional AzerothCore mod installation.

## User

the other thing I was thinking is that I have a lot of addons already. I like most of them, some are intriguing, some are written poorly and cause the server to run worse. and some were broken and other people "made them work" but not really well. I was thinking maybe I should start looking at the addons I currently have, and either extract the pertinent information to revamp the ideas, or have codex look at the original idea, and improve on it to where older addons run more efficiently?

## Assistant

Yes. That should become a separate but connected workstream in the ecosystem.

The key distinction is that most WoW addons do **not** directly make the server run worse. They usually affect:

- Client frame rate
- UI responsiveness
- Lua memory use
- Garbage collection
- Login/loading time
- Combat responsiveness
- Addon-message traffic
- SavedVariables size

They can indirectly burden the server when they:

- Spam addon-channel messages
- Repeatedly query server data
- Trigger excessive inspection, guild, auction, or combat-log activity
- Depend on custom server commands
- Poll information instead of reacting to events

So Codex should evaluate both **client efficiency** and **server interaction behavior**.

## Recommended strategy

Do not begin by modernizing every addon in place.

Create an addon research pipeline with three possible outcomes:

### Preserve

Keep an addon largely intact when:

- Its code is understandable
- Its architecture is sound
- It performs well
- It remains compatible with 3.3.5a
- Its license permits continued use and modification

Only apply targeted fixes.

### Refactor

Retain the addon’s identity and behavior, but improve:

- Event registration
- Frame updates
- Table allocation
- Repeated string construction
- SavedVariables structure
- Addon-message handling
- Error handling
- Compatibility shims
- Configuration UI
- Module boundaries

This is appropriate when the addon fundamentally works but was written inefficiently or repaired poorly.

### Reimplement the concept

Extract the useful idea and build a new addon when:

- The original code is structurally poor
- Multiple abandoned forks contain contradictory fixes
- The addon has broad global-state coupling
- It continuously polls using `OnUpdate`
- Its repair history has made it unstable
- Its license or provenance is unclear
- Only a small part of its functionality is valuable

That new implementation could become part of your own addon suite.

## Treat addons as design references

This follows the same principle as Ultimate:

> Study existing implementations, define the desired behavior, and then decide whether to preserve, refactor, or independently reimplement.

Codex should not assume that “making the old addon work” is the best outcome.

For each addon, it should answer:

- What problem was the addon originally solving?
- Which features are still valuable?
- Which behaviors are accidental or obsolete?
- Which fixes were added later?
- What causes errors or performance degradation?
- What functionality belongs in the addon?
- What functionality belongs on the server?
- What functionality could be handled by a shared Ultimate addon framework?

## A shared addon platform would help

Instead of every custom addon independently implementing communications, settings, logging, and compatibility, you could create:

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

Then ecosystem addons could depend on it:

```text
BlaineCore
├── UltimateGuide
├── UltimateSocial
├── UltimateCharacter
├── RealmStatus
├── ImprovedPartyFrames
└── ImprovedLootInterface
```

This reduces duplication and gives you one place to improve common behavior.

The downside is dependency risk. `BlaineCore` must remain small, stable, and carefully versioned. It should not become a massive framework that breaks every addon when changed.

## Performance issues Codex should inspect

For WotLK addons, common trouble areas include:

- Heavy `OnUpdate` handlers running every frame
- Rebuilding entire UI lists for small changes
- Repeated full scans of bags, spellbooks, quests, or group members
- Unbounded combat-log processing
- Excessive `CreateFrame` calls
- Creating new tables inside high-frequency handlers
- Global namespace pollution
- Repeated tooltip scanning
- Re-registering events unnecessarily
- Large SavedVariables files
- Debug logging left enabled
- Unthrottled addon-message broadcasts
- Compatibility layers stacked over old compatibility layers
- Silent `pcall` wrappers that hide recurring faults rather than fixing them

Codex can find many of these statically, but runtime measurement is still necessary.

## Build an addon observatory

Your ecosystem could include diagnostic tooling that records:

- Lua errors by addon
- CPU time by addon
- Memory use by addon
- Garbage-collection spikes
- Event-handler frequency
- Addon-message volume
- Load time
- SavedVariables size
- Taint or protected-action errors
- Repeated stack traces

Some of this can be collected through existing WoW profiling APIs and some through controlled instrumentation.

The result could be a dashboard such as:

| Addon | Load time | Memory | CPU | Errors | Network | Decision |
|---|---:|---:|---:|---:|---:|---|
| Addon A | Low | Low | Low | 0 | Low | Preserve |
| Addon B | Medium | High | High | 14 | Low | Refactor |
| Addon C | High | High | Medium | 63 | High | Reimplement |
| Addon D | Low | Low | Low | 0 | Low | Optional |

That gives Codex evidence rather than relying on whether an addon merely “feels slow.”

## Source provenance matters

Before modifying or reusing code, record:

- Original addon name
- Original author
- Source location
- Version
- License
- Fork lineage
- Local modifications
- Known repair patches
- Whether source attribution must be retained

Where licensing is unclear, the safest route is to document the behavior and produce a clean original implementation rather than copying code.

## Suggested addon repository structure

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

The existing AddOns directory should remain the working player environment. Codex should audit copies or source-controlled snapshots rather than experimenting directly in the live client.

## A useful decision rubric

Score each addon across:

- Value of the idea
- Current stability
- Performance
- Code quality
- Compatibility
- Maintainability
- Server integration potential
- Duplication with other addons
- Licensing clarity

Then classify it:

```text
KEEP
PATCH
REFACTOR
REIMPLEMENT
REPLACE
REMOVE
```

## How this connects to Ultimate

Some current addons may contain features that should move into the Ultimate ecosystem.

For example:

- A cross-faction addon may become obsolete if the server and `UltimateSocial` implement the feature properly.
- A broken race-selection helper may be replaced by `UltimateCharacter`.
- Multiple command addons may be consolidated into one server-aware control interface.
- Several informational addons may share a common capability API.
- Some poorly implemented addon behavior may be better expressed as server-generated state rather than client inference.

The important design question is not only “Can this addon be optimized?” It is:

> Is this still the correct place for this responsibility?

## Best first Codex task

The first addon task should be an inventory and triage audit, not a mass rewrite.

Codex should inspect the current addon collection and produce:

1. Addon inventory
2. Version and provenance map
3. Dependency graph
4. Lua-error frequency
5. Static performance findings
6. Communication behavior
7. Duplicate functionality
8. Broken or abandoned forks
9. Preserve/refactor/reimplement recommendation
10. Candidates for the ecosystem addon suite

That would give us a rational modernization roadmap before changing any addon.

## User

well, that was why I thought maybe we should start with the audit of my existing addons, and hold of on anything ultimate till we have the current list of addons working optimally, THEN we can figure out how to integrate the best ideas into an Ultimate

## Assistant

Yes. That is the better order.

Ultimate should wait until the current addon environment is understood and stable. Otherwise, we risk designing Ultimate around duplicated features, broken compatibility layers, or responsibilities that should remain client-side.

The sequence should be:

## Phase 1 — Inventory

Create a complete catalog of the current AddOns directory:

- Addon name and version
- `.toc` metadata
- Dependencies and optional dependencies
- Load-on-demand behavior
- SavedVariables
- Embedded libraries
- Duplicate libraries
- File counts and sizes
- Obvious forks or repaired versions
- Disabled and abandoned addons

This establishes what is actually installed, not what we think is installed.

## Phase 2 — Static code audit

Codex examines each addon for:

- Lua errors and invalid API usage
- Heavy `OnUpdate` handlers
- Repeated full scans
- Unthrottled event processing
- Addon-message spam
- Global namespace pollution
- Excessive table creation
- Tooltip scanning
- Duplicate bundled libraries
- Poor dependency handling
- Fragile compatibility patches
- Debug code left active
- WotLK 3.3.5a incompatibilities

This identifies likely problems without changing anything.

## Phase 3 — Runtime evidence

Static analysis alone will not tell us which addons are actually causing problems. We should collect:

- Lua errors
- Client memory use
- Addon CPU profiling
- Load times
- Combat performance
- Garbage-collection spikes
- Addon communication volume
- SavedVariables growth
- Performance with individual addons disabled

That separates genuinely harmful addons from merely old-looking code.

## Phase 4 — Classification

Each addon gets one disposition:

- **Keep** — already sound
- **Patch** — small targeted fixes
- **Refactor** — valuable but structurally inefficient
- **Reimplement** — good idea, poor implementation
- **Replace** — another addon already does it better
- **Remove** — low value or actively harmful

No mass rewriting.

## Phase 5 — Stabilized addon baseline

We produce one verified addon set for the existing realms:

```text
Shared Addon Baseline
├── Required
├── Recommended
├── Optional
├── Realm-specific
└── Removed or quarantined
```

That becomes the known-good client environment.

## Phase 6 — Ultimate design

Only then do we ask:

- Which addon ideas belong in Ultimate?
- Which should remain standalone?
- Which should become part of an Ultimate addon suite?
- Which responsibilities belong on the server instead?
- Which common functions justify a shared addon framework?
- Which existing addons should simply remain compatible rather than be replaced?

This gives Ultimate a cleaner foundation.

The first actual task should therefore be a **read-only audit of the live addon collection**, using a copied snapshot for Codex analysis so the working AddOns directory remains untouched. We should start by locating the authoritative AddOns path and generating the inventory before discussing any rewrites.

## User

I was also thinking that maybe we should just start a vanilla server, disable all addons. see what the baseline is for the system stats. look at the code for the first addon, see if codex can find a better way to implement the concept, and either create a new addon that functions better, which would probably make more sense, or, revamp the old addon

## Assistant

Yes. That is the strongest methodology: treat addon modernization as a controlled engineering experiment rather than auditing the entire folder abstractly.

## Establish two baselines

A completely addon-free client gives the cleanest measurement, but it may not represent how you actually play on the Steam Deck.

We should record:

### Baseline A — Pure client

- Vanilla realm only
- All third-party addons disabled
- Keyboard and mouse controls
- No addon SavedVariables loaded
- Standardized character, location, and test routine

This tells us what the unmodified 3.3.5a client and Vanilla server consume.

### Baseline B — Minimum playable Steam Deck client

- Vanilla realm only
- Only genuinely required controller/interface components enabled, probably ConsolePort and any hard dependencies
- Same character, location, and test routine

This becomes the practical baseline against which ordinary addons are judged.

That distinction prevents ConsolePort’s cost from being incorrectly attributed to every later addon while still giving us a realistic Steam Deck configuration.

## Do not alter the working addon collection directly

Because the current AddOns directory is shared among the realm clients, disabling, deleting, or rewriting files there could disrupt every profile.

We should create a dedicated addon laboratory client profile with:

- A clean `Interface/AddOns`
- Separate `WTF` and SavedVariables
- Its own realm/client configuration
- No edits to the working profiles
- A repeatable way to switch between baseline and test states

The existing Vanilla server can remain the reference server. There is no need to create another Vanilla realm.

## Use one standardized benchmark routine

Every baseline and addon test should follow the same sequence, for example:

1. Start only Vanilla and the shared services.
2. Launch the controlled test profile.
3. Log into the same character.
4. Remain idle in the same low-activity location.
5. Open bags, spellbook, quest log, character panel, and map.
6. Travel through a populated area.
7. Enter combat against the same type and number of enemies.
8. Loot, vendor, mail, and auction where relevant.
9. Log out and close the client.
10. Capture server and client measurements.

We should measure at several stages:

| Stage | Purpose |
|---|---|
| Character selection | Login/UI initialization |
| Immediately after login | Addon startup cost |
| Five-minute idle | Steady-state memory and CPU |
| UI interaction | Interface responsiveness |
| Combat | High-event-rate behavior |
| Logout | SavedVariables and shutdown behavior |

## Measure client and server separately

### Client measurements

- Frame rate and frame-time consistency
- Client CPU and memory
- Lua memory
- Addon CPU where profiling permits
- Login and loading time
- Lua errors
- Garbage-collection spikes
- SavedVariables size and growth
- UI delays
- Combat responsiveness
- Addon communication volume

### Server measurements

- Vanilla worldserver CPU and memory
- Database CPU and memory
- Authentication-server load
- Network traffic
- Player login duration
- Relevant warnings or errors
- Command or query activity generated by the addon

Most addons will primarily affect the client. An addon should only be blamed for server degradation when evidence shows excessive communication, queries, or command traffic.

## Evaluate one addon as a concept

For each addon, Codex should first determine what problem it is trying to solve.

The review should separate:

1. **Concept** — the useful player experience.
2. **Implementation** — how the current addon delivers it.
3. **Historical repair code** — later compatibility changes and workarounds.
4. **Dependencies** — libraries or other addons it requires.
5. **Performance behavior** — what it does during login, idle time, combat, and UI interaction.
6. **Server interaction** — messages, commands, inspection requests, or repeated polling.
7. **Provenance and license** — whether modification or reuse is appropriate.

Then we decide among three realistic outcomes.

### Preserve and patch

Use when the architecture is sound and the defects are limited.

### Refactor the existing addon

Use when the addon has a recognizable, maintainable design but accumulated inefficient or poorly integrated repairs.

### Create an original replacement

Use when the concept is valuable but the implementation is structurally poor, difficult to verify, overcomplicated, or dependent on obsolete assumptions.

I expect original replacements will often be cleaner, but we should not predetermine that result. Some mature addons may already be better than anything worth rebuilding.

## Test both implementations

When Codex recommends a rewrite, the old addon remains the reference implementation.

We compare:

```text
Pure baseline
    ↓
Original addon
    ↓
Patched/refactored or replacement addon
```

The replacement should have explicit acceptance criteria:

- Preserves the desired behavior
- Does not regress important features
- Produces fewer or no Lua errors
- Uses less CPU or memory where meaningful
- Avoids unnecessary polling and communication
- Produces smaller, controlled SavedVariables
- Remains maintainable
- Works with the other approved addons

An addon is not “improved” merely because Codex rewrote it. It must outperform or structurally improve upon the original under the same test.

## Addons should be processed in dependency order

We should not simply start alphabetically.

The likely order is:

1. Shared libraries and compatibility layers
2. Input and control addons
3. Core UI frameworks
4. Unit and party frames
5. Inventory and tooltip systems
6. Combat and information addons
7. Quest, map, mail, and auction systems
8. Cosmetic or convenience addons

That prevents us from judging a dependent addon before understanding the framework that drives it.

## The resulting workflow

For each addon:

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

After each accepted addon, that configuration becomes the new cumulative baseline. This matters because two addons may perform well independently but conflict when combined.

## How this eventually informs Ultimate

At the end, we will have evidence showing:

- Which addons should remain independent
- Which concepts deserve original ecosystem addons
- Which common facilities should become shared libraries
- Which features belong on the server instead
- Which addon/server communication would improve the experience
- Which obsolete addons Ultimate should supersede
- Which high-quality existing addons Ultimate should simply support

So the immediate project is not “build Ultimate.” It is:

> Build a verified, optimized addon ecosystem against the existing Vanilla reference realm, one capability at a time.

The first concrete operation should be creating the isolated Vanilla addon-lab client profile and capturing both the pure and minimum-playable baselines before Codex analyzes the first addon.

## User

honestly, I don't think I want to even really use ANYONE elses actual mods or addons, I think I want to reverse engineer my favorites into my own mods/addons. obviously Id like to start with the addons. maybe we should scan the addons folder, find the list of addons. and start compiling a list of what the intended purpose of those addons were, then start reverse engineering them?

## Assistant

Yes. Start with a **read-only behavioral inventory** of the existing addons, then treat each addon as a reference for a clean original implementation.

The process should be:

1. Identify every addon and dependency.
2. Record its stated purpose, author, version, and provenance.
3. Describe the useful behavior in implementation-neutral terms.
4. Decide which behaviors you actually want.
5. Write an original specification.
6. Build and benchmark your own addon without copying the original code.

Run this first inventory scan. It does not alter the live addon collection.

```bash
{
  echo "================================================================"
  echo "BEGIN ADDON BEHAVIOR INVENTORY"
  echo "================================================================"

  ADDONS="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns"
  LAB="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/addon-lab"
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

Paste the complete console output. From that inventory, we can organize the addons by purpose and dependency, then select the first concept to specify and rebuild.

## Assistant

The inventory succeeded. It found **160 addon folders**, but that is not 160 independent addon ideas. The count includes Blizzard’s stock load-on-demand UI packages, multi-folder suites, libraries, skins, compatibility shims, and probable duplicate installations. fileciteturn2file0

Before Codex studies source code, we should convert this raw folder list into a **behavioral concept catalog**.

## What the inventory already reveals

### Exclude from the addon-replacement project

The `Blizzard_*` folders are part of the original WoW interface architecture. They are useful API references, but they are not third-party addons we need to replace.

The `_Chayse_*` folders should remain private and isolated from any public repository or generalized rewrite work unless you deliberately choose to incorporate one of those ideas.

### Treat suites as single systems

Several apparent addons are actually one product split across many folders:

- **ConsolePort:** eight related folders
- **CTMod:** approximately a dozen components
- **DBM:** core, GUI, and encounter packs
- **Atlas/AtlasLoot:** core packages plus data modules
- **Masque:** one engine with many cosmetic skins
- **Titan Panel:** one framework with multiple information plugins
- **TradeSkillMaster:** one core with economy modules
- **Zygor:** viewer, faction guide data, and talent advisor

We should document each suite as a system first, then decide whether its individual concepts belong together in your implementation.

## Initial capability map

The installed collection breaks into roughly these functional areas:

| Area | Reference addons |
|---|---|
| Controller and input | ConsolePort, BindPad |
| Action bars and layout | ButtonForge, CT_BarMod, CT_BottomBar, MoveAnything |
| Unit and group interfaces | CT_UnitFrames, CT_PartyBuffs, CT_RaidAssist, HealBot |
| Combat information | DBM, Omen, Recount, Quartz, EclipseBar |
| Inventory and item knowledge | ArkInventory, BagSync, Pawn, RatingBuster, MoncaiCompare |
| Merchant automation | AutoRepair, CrapAway, TitanRepair |
| Professions and economy | TSM, AckisRecipeList, MillHelp, Molinari, FishingBuddy |
| Mail | CT_MailMod, TSM_Mailing |
| Maps and navigation | Atlas, Gatherer, Routes, TomTom, CT_MapMod |
| Rare detection | NPCScan, SilverDragon |
| Chat and social | Prat, GuildGreet |
| Progression and guidance | LearningAid, WhatsTraining, XP Timer, XToLevel, Zygor |
| Interface presentation | Masque, SexyMap, Titan Panel |
| Diagnostics and management | Swatter, ACP, TitanPerformance |

This also exposes duplicate concepts that should probably become **one coherent original feature**, rather than multiple separate replacements:

- AutoRepair and TitanRepair
- NPCScan and SilverDragon
- XP Timer, XToLevel, and TitanXP
- ArkInventory, BagSync, and TSM ItemTracker
- Pawn, RatingBuster, DruidStats, and equipment comparison
- CT mail features and TSM mail features
- Several action-bar and frame-management systems

## Clean-room development model

For each concept, we should create four artifacts before writing code:

### 1. Reference behavior report

Document what the existing addon does from the player’s perspective:

- Controls
- Display behavior
- Configuration
- Saved information
- Useful features
- Annoying behavior
- Errors and performance problems

### 2. Original product specification

State what **your** addon should do without referring to source functions, variable names, or internal structure.

Example:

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

### 3. Technical design

Codex designs an implementation from WoW 3.3.5a APIs and the specification:

- Events used
- Data model
- SavedVariables schema
- UI architecture
- Performance limits
- Error handling
- Compatibility boundaries

### 4. Acceptance benchmark

Compare:

- Addon-disabled baseline
- Existing reference addon
- New implementation

The new addon must match the selected behavior while reducing errors, complexity, unnecessary event work, or memory consumption.

## Best first pilot concept

I recommend beginning with **merchant automation**, using AutoRepair, CrapAway, and the relevant TitanRepair behavior only as references.

The original addon could be something like:

```text
BlaineMerchant
├── Automatic repair
├── Guild-fund preference
├── Automatic junk sale
├── Protected-item list
├── Transaction summary
└── Minimal settings panel
```

This is a strong first experiment because it has:

- A narrow and unambiguous purpose
- Few dependencies
- Simple event-driven behavior
- Easily verified outcomes
- Low risk to combat or controller functionality
- Clear opportunities to combine duplicated ideas cleanly

It lets us establish the full Codex workflow before tackling complex systems such as ConsolePort, ArkInventory, HealBot, DBM, or TradeSkillMaster.

The next step should be generating the normalized concept catalog and dependency groups from the detailed TSV, while leaving all addon source and live client files untouched.

## User

maybe blAIneBazzar

## Assistant

**blAIneBazzar** works well as the broader economy and merchant addon name.

It could begin with the first narrow feature set:

- Automatic repairs
- Guild-bank repair preference
- Automatic gray-item sales
- Protected-item list
- Transaction summaries
- Merchant-session history

Then expand later into:

- Auction-house tools
- Mail automation
- Profession and crafting support
- Inventory valuation
- Cross-character item tracking
- Vendor and recipe discovery

That gives us a clean architecture:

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

The first release should still stay small—probably **blAIneBazzar Merchant**—so we can prove the clean-room design and benchmarking process before touching auction or inventory systems.

The standard spelling is **Bazaar**. `blAIneBazzar` can be a deliberate branded spelling, but `blAIneBazaar` will be easier for people to recognize and search.

## User

so I don't really care what order we do things in, but I'd like to start drilling down through this project and see if we can't come up with some cool shit

## Assistant

That is the right framing: **an addon archaeology and invention project**, not a cleanup exercise.

The inventory gives us 160 folders, but many are suites, libraries, skins, Blizzard UI packages, or overlapping implementations of the same idea. fileciteturn3file0 The useful work is to extract the underlying gameplay concepts and rebuild the ones worth keeping into a coherent **blAIne addon ecosystem**.

## The project model

For every existing addon or addon family, we create a **concept dossier**:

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

We are not obligated to preserve the old addon’s interface, architecture, feature boundaries, or even its definition of the problem.

For example, AutoRepair, CrapAway, TitanRepair, CT Expense History, BagSync, and several TSM modules currently divide merchant and economy behavior across unrelated addons. The inventory confirms those overlapping functions. fileciteturn3file3turn3file2 We can ask what the **ideal economy experience** should be instead.

## Potential ecosystem families

### `blAIneBazzar`

A complete personal economy system rather than a collection of isolated merchant buttons.

Possible capabilities:

- Automatic repair with configurable funding priority
- Safe junk selling
- Item protection and permanent keep rules
- Merchant-session receipts
- Expense and income history
- Cross-character inventory knowledge
- Auction-price memory
- Crafting cost and profit estimates
- Mail and warehouse workflows
- “What should I do with this item?” recommendations

A merchant receipt could look like:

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

A later private-server version could communicate with an Ultimate server module and show real AHBot supply, demand, scarcity, and market movement.

### `blAIneAtlas`

Combine the useful concepts behind Atlas, AtlasLoot, Gatherer, Routes, TomTom, rare scanners, trainer information, and recipe discovery.

Instead of separate tools for maps, drops, nodes, travel, recipes, and rare NPCs:

- Search for an item, profession material, NPC, recipe, or destination
- See where it drops, who sells it, how to reach it, and what route is efficient
- Build an objective route across multiple tasks
- Record discoveries automatically
- Distinguish known information from personally discovered information

Example:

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

That becomes an actual **world knowledge and planning system**, not just a map addon.

### `blAIneForge`

A unified interface construction system inspired by MoveAnything, ButtonForge, CT bars, unit frames, buff frames, Masque, and Titan Panel.

Rather than several addons fighting over frame ownership:

- Drag-and-drop layout mode
- Controller-friendly navigation
- Reusable widgets
- Profiles by class, role, character, and screen resolution
- Contextual panels that appear only when relevant
- Integrated performance budget
- No skinning compatibility hacks between unrelated frameworks

The inventory currently has multiple action-bar, layout, frame, and skinning systems layered together, including ButtonForge, CTMod components, MoveAnything, Masque, and ConsolePort extensions. fileciteturn3file4 A single original framework could eliminate substantial duplication.

### `blAIneCombat`

Combine the concepts behind DBM, Omen, Recount, Quartz, class-resource displays, and raid monitoring.

Not necessarily one giant combat addon. It could provide a common event-processing engine with independent views:

- Encounter guidance
- Threat
- Damage and healing analysis
- Cast timing
- Buff/debuff priorities
- Class-resource tracking
- Post-fight explanation

A more interesting direction than a traditional damage meter would be:

> “What happened, why did it happen, and what could I do differently?”

Example:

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

That turns combat telemetry into coaching.

### `blAIneJourney`

The useful ideas from Zygor, LearningAid, What’s Training, XP Timer, XToLevel, Atlas, and quest information could become a non-linear progression assistant.

Instead of blindly following a fixed leveling arrow:

- Track what the player is trying to accomplish
- Suggest several viable paths
- Account for professions, exploration, reputation, gear, and class training
- Explain newly learned abilities
- Adapt when the player deviates
- Avoid repeating content the player dislikes

That aligns well with your broader compAInion idea: reduce monotony without replacing player agency.

### `blAIneDeck`

ConsolePort proves that controller-driven WoW is possible, but its current implementation has already produced a cursor/UI Lua failure in your environment. A future original controller layer could be designed specifically for your Steam Deck setup.

Potential features:

- Radial targeting and action menus
- Context-sensitive bindings
- Native navigation between blAIne addon panels
- Stable cursor stack
- Controller-first inventory, loot, mail, and auction interfaces
- On-screen action explanations
- Per-class layouts
- Steam Input coordination

This is a larger project and should not be the first build, but it could eventually become the connective tissue across the whole ecosystem.

## Keep the ecosystem modular

We should avoid recreating the current problem as one enormous addon.

A sensible structure would be:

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

Each product should work independently where practical. `blAIneCore` should remain small—communications, diagnostics, versioning, shared serialization, and perhaps common settings—not become a mandatory monolith.

## The clean-room boundary

We can inspect existing addons to understand:

- The visible behavior
- Which WoW APIs are required
- Edge cases exposed by years of use
- Performance failures
- Features people found valuable

Then we write an implementation-neutral specification and build original code from Blizzard’s 3.3.5a API behavior and our own design.

We should not casually copy:

- Lua source
- Artwork
- Icons
- Data tables
- Guide content
- Encounter scripts
- Proprietary leveling routes

Some concepts are generic; specific code, authored data, artwork, and guide text may not be.

## A practical first drilling session

`blAIneBazzar` is still the best pilot, but not because it must come first in some rigid order. It gives us a manageable place to establish the creative process.

The first concept dossier would study:

- AutoRepair
- CrapAway
- TitanRepair
- CT Expense History
- BagSync
- ArkInventory
- Relevant TSM economy and inventory modules

Then we define the first product boundary:

### `blAIneBazzar 0.1 — Merchant`

- Repair equipment
- Sell junk safely
- Protect items
- Summarize each transaction
- Track merchant income and expenses
- Work correctly with mouse, keyboard, and controller
- Perform no polling
- Perform no work outside merchant events
- Remain independent of auction and crafting features

Then we can deliberately add the cool parts instead of cloning old behavior:

- **Undo warning:** show exactly what was sold while the vendor buyback window remains available.
- **Smart protection:** automatically protect quest items, unusual quality items, equipment sets, crafting queues, and user-tagged items.
- **Reason display:** every sale recommendation explains why.
- **Learning rules:** “Always sell this item,” “Never sell this item,” or “Keep up to 20.”
- **Session accounting:** show the real net result after sales, repairs, and purchases.
- **Character-wide policy:** shared rules with optional per-character exceptions.
- **Dry-run mode:** preview what would happen without selling anything.

That is already materially better than simply combining AutoRepair and CrapAway.

The project can be exploratory: inspect one concept family, write down what is genuinely useful, discard assumptions, and design the version that should have existed.

## User

is it possible to create an addon that uses ai to help with maybe auto-acquiring the closest target when running through a field, instead of tab-targetting?

## Assistant

Yes—but **not as a completely autonomous stock 3.3.5 addon**.

WoW’s target-changing functions are protected. `TargetNearestEnemy()` can only execute through secure code initiated by a real user input, such as a key or controller button. An addon cannot simply run an `OnUpdate` loop and change your target while you move. citeturn541180search0turn541180search4

That restriction actually suggests a better experience than indiscriminate auto-targeting.

## A “smart target acquisition” system

The system could continuously determine the **best nearby target**, visually indicate it, and let one controller input confirm it.

Instead of repeatedly pressing Tab:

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

The candidate score could consider:

- Actual distance
- Whether the enemy is in front of you
- Line of sight
- Whether it is already attacking you
- Quest relevance
- Enemy health
- Elite or boss status
- Whether another player has tagged it
- Whether targeting it might pull a larger group
- Your current class and attack range
- Your personal targeting habits

That is more useful than “always target the geometrically closest mob.”

## What an addon alone could do

A pure addon could provide a simpler version:

- Detect visible hostile nameplates
- Emphasize the most likely candidate
- Avoid changing a living target unnecessarily
- Bind a controller button to `TargetNearestEnemy`
- Acquire only when your current target is dead, invalid, or absent
- Change nameplate appearance to guide your camera toward the preferred enemy

However, WotLK 3.3.5 does not provide the modern, clean nameplate-unit API or a reliable list of every nearby creature with exact coordinates. The old client therefore has limited information for identifying and ranking arbitrary world units. The stock nearest-enemy function also still requires a hardware event. citeturn569490search2turn541180search1

This version could improve Tab targeting, but it would not be a true intelligent targeting engine.

## The more interesting ecosystem version

Because you control the server, client package, and addons, responsibilities can be divided properly.

### Server module

The server already knows:

- Every creature near the player
- Exact coordinates
- Hostility
- Line of sight
- Combat state
- Creature type
- Quest involvement
- Spawn groups
- Threat relationships
- Whether a creature is tapped
- Whether attacking it would probably link nearby enemies

The module could score eligible targets and send the best candidate to the addon.

### Addon

The addon would:

- Display the suggested target
- Show why it was selected
- Highlight its nameplate
- Show an arrow when it is outside the camera
- Let the player alter targeting preferences
- Learn which suggestions the player accepts or rejects

### Ultimate client capability

The cleanest custom-client addition would be a protected function conceptually like:

```lua
BlaineTargetGUID(candidateGUID)
```

It would only work from a secure controller or keyboard action. The server/addon could recommend the exact creature, but the player must still confirm it.

That gives us intelligent selection without creating an unattended combat bot.

## Possible controller behavior

On the Steam Deck:

- **Tap right-stick:** acquire the recommended enemy.
- **Hold right-stick:** display nearby candidate indicators.
- **Right-stick plus direction:** prefer a target in that direction.
- **Double tap:** choose the nearest enemy currently attacking you.
- **Long press:** open a radial target selector.

The recommendation could also change by context:

| Situation | Preferred target |
|---|---|
| Traveling | Closest relevant quest enemy ahead |
| Already in combat | Enemy attacking the player |
| Tanking | Loose enemy attacking an ally |
| Healing | Injured friendly unit |
| Ranged class | Closest valid enemy within ranged distance |
| Melee class | Closest reachable enemy |
| Gathering | Relevant node or interactable object |

That points toward something larger than an enemy-target addon: a **contextual focus system**.

## Does it need AI?

Initially, no. A deterministic scoring engine would be faster, explainable, and easier to test:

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

Later, it could learn from your choices:

- Which enemies you repeatedly ignore
- Whether you prefer quest mobs or defensive targets
- How often you accept each recommendation
- Your preferred engagement range
- Whether you avoid elites or large groups
- Class-specific selection habits

The learned component would adjust the weights. It should not decide combat actions or play the character.

## Three possible levels

**Level 1 — Original addon:** improved nearest-target button, visual guidance, and controller integration.

**Level 2 — Addon plus server module:** authoritative nearby-unit scoring and exact recommendations.

**Level 3 — Addon, module, and custom client capability:** exact GUID targeting after one player input.

Level 3 is the version that could genuinely feel like a new way of playing WoW rather than a renamed Tab-target macro.
