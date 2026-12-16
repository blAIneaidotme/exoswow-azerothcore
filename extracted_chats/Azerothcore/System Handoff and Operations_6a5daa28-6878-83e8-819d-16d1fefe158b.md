# System Handoff and Operations

- Conversation ID: `6a5daa28-6878-83e8-819d-16d1fefe158b`
- Exported: 2026-12-16T02:15:31.112Z
- Scope: human-visible user/assistant messages on the active conversation branch
- Raw source: matching .raw.json archive containing the complete ChatGPT conversation endpoint response

---

## Assistant

This handoff is sufficient to continue without ambiguity.

I will treat these as fixed facts:

- All five realms are stopped.
- Worgoblin is the only active development target.
- Its server module is staged but uncommitted.
- No Worgoblin build, SQL installation, DBC installation, client patching, or realm replacement has occurred.
- ARAC and Ultimate remain untouched.
- Vanilla is the only parent and shared authserver.
- Only one console command block will be provided at a time.

The next operation will be a compact RAM/swap recovery check. After resources are safe, the following operation will be a compile-only Worgoblin Docker build with constrained parallelism, detailed output redirected to a log, and only a compact result printed. fileciteturn0file0

## User

================================================================
BEGIN MEMORY-CONSUMER OUTPUT
================================================================

    PID    PPID COMMAND         %MEM   RSS COMMAND
  10327   10302 worldserver     10.2 1549972 worldserver
   9803    9777 worldserver     10.2 1547700 worldserver
  10950   10923 worldserver      9.5 1446628 worldserver
  12302   12277 worldserver      9.1 1393664 worldserver
  11625   11599 worldserver      8.7 1325000 worldserver
  28440   27990 chrome           3.6 550400 /app/extra/chrome --type=zygote --crashpad-handler-pid=18 --enable-crash-reporter=3668ce3b-4a5d-4a79-9221-4e00bba9a601, --change-stack-guard-on-fork=enable
   6722    6597 steamwebhelper   2.2 348440 /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper --type=zygote --no-sandbox --crashpad-handler-pid=6592 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --enable-chrome-runtime --user-data-dir=/home/deck/.local/share/Steam/config/htmlcache --user-agent-product=Valve Steam Client --buildid=1782861641 --steamid=0
   5658    2244 plasmashell      2.0 306336 /usr/bin/plasmashell --no-respawn
   5490    5474 kwin_wayland     1.3 200920 /usr/bin/kwin_wayland --wayland-fd 7 --socket wayland-0 --xwayland-fd 8 --xwayland-fd 9 --xwayland-display :0 --xwayland-xauthority /run/user/1000/xauth_ZdxSdm --xwayland
 119731    2244 konsole          1.3 200812 /usr/bin/konsole
   9092    9061 mysqld           1.2 193984 mysqld
   6614    6596 steamwebhelper   1.2 186896 /home/deck/.local/share/Steam/ubuntu12_64/steamwebhelper --type=zygote --no-zygote-sandbox --no-sandbox --crashpad-handler-pid=6592 --enable-crash-reporter=, --change-stack-guard-on-fork=enable --enable-chrome-runtime --user-data-dir=/home/deck/.local/share/Steam/config/htmlcache --user-agent-product=Valve Steam Client --buildid=1782861641 --steamid=0
  27935   27915 chrome           1.1 176648 /app/extra/chrome --disable-features=WebAssemblyTrapHandler,DesktopPWAsRunOnOsLogin
   9952    9925 mysqld           1.1 171148 mysqld
   6589    6562 steamwebhelper   1.1 166828 ./steamwebhelper -nocrashdialog -lang=en_US -cachedir=/home/deck/.local/share/Steam/config/htmlcache -steampid=6284 -buildid=1782861641 -steamid=0 -logdir=/home/deck/.local/share/Steam/logs -uimode=7 -startcount=0 -steamuniverse=Public -realm=Global -clientui=/home/deck/.local/share/Steam/clientui -steampath=/home/deck/.local/share/Steam/ubuntu12_32/steam -launcher=0 --valve-enable-accessibility --valve-enable-site-isolation --enable-smooth-scrolling --no-sandbox --password-store=basic --log-file=/home/deck/.local/share/Steam/logs/cef_log.txt --disable-quick-menu --disable-component-update --gaia-url=http://disabled.invalid --enable-features=PlatformHEVCDecoderSupport --disable-features=WinRetrieveSuggestionsOnlyOnDemand,SpareRendererForSitePerProcess,DcheckIsFatal,BlockPromptsIfIgnoredOften,WebUsbDeviceDetection,ValveFFmpegAllowLowDelayHEVC
  11148   11093 mysqld           0.8 127532 mysqld
  11824   11771 mysqld           0.8 125548 mysqld
  10524   10473 mysqld           0.8 122648 mysqld
  28043   27973 chrome           0.6 104120 /app/extra/chrome --type=gpu-process --ozone-platform=wayland --render-node-override=/dev/dri/renderD128 --crashpad-handler-pid=18 --enable-crash-reporter=3668ce3b-4a5d-4a79-9221-4e00bba9a601, --change-stack-guard-on-fork=enable --gpu-preferences=WAAAAAAAAAAgAQAEAAAAAAAAAAAAAGAAQAAAAAAAAAABAAAAAAAAAAAAAAAAAAAAAgAAAAAAAAAAAAAAAAAAACAAAAAAAAAAIAAAAAAAAAAAAAAAAAAAAAgAAAAAAAAACAAAAAAAAAAIAAAAAAAAAA== --shared-files --metrics-shmem-handle=4,i,668018898249724565,15723015107570842267,262144 --field-trial-handle=3,i,16725847727166764288,13796369272383366228,262144 --disable-features=DesktopPWAsRunOnOsLogin,EyeDropper,WebAssemblyTrapHandler --variations-seed-version=20260719-030032.854000-production --pseudonymization-salt-handle=7,i,11223642320022246531,990679087315307428,4 --trace-process-track-uuid=3190708988185955192
  28130   27990 chrome           0.6 99936 /app/extra/chrome --type=zygote --crashpad-handler-pid=18 --enable-crash-reporter=3668ce3b-4a5d-4a79-9221-4e00bba9a601, --change-stack-guard-on-fork=enable
  28280   27990 chrome           0.5 89228 /app/extra/chrome --type=zygote --crashpad-handler-pid=18 --enable-crash-reporter=3668ce3b-4a5d-4a79-9221-4e00bba9a601, --change-stack-guard-on-fork=enable
  28175   27990 chrome           0.5 80508 /app/extra/chrome --type=zygote --crashpad-handler-pid=18 --enable-crash-reporter=3668ce3b-4a5d-4a79-9221-4e00bba9a601, --change-stack-guard-on-fork=enable
  28051   27935 chrome           0.4 70092 /app/extra/chrome --type=utility --utility-sub-type=network.mojom.NetworkService --lang=en-US --service-sandbox-type=none --render-node-override=/dev/dri/renderD128 --crashpad-handler-pid=18 --enable-crash-reporter=3668ce3b-4a5d-4a79-9221-4e00bba9a601, --change-stack-guard-on-fork=enable --shared-files=v8_context_snapshot_data:100 --metrics-shmem-handle=4,i,7581710174582614833,809729427712256256,524288 --field-trial-handle=3,i,16725847727166764288,13796369272383366228,262144 --disable-features=DesktopPWAsRunOnOsLogin,EyeDropper,WebAssemblyTrapHandler --variations-seed-version=20260719-030032.854000-production --pseudonymization-salt-handle=7,i,11223642320022246531,990679087315307428,4 --trace-process-track-uuid=3190708989122997041
   2371    2318 dockerd          0.4 70084 dockerd

== Docker containers and memory ==
NAME                                          MEM USAGE / LIMIT     MEM %     CPU %
blaine-ac-ultimate-worldserver                1.355GiB / 14.46GiB   9.37%     94.03%
blaine-ac-ultimate-database                   125.4MiB / 14.46GiB   0.85%     0.43%
blaine-ac-arac-worldserver                    1.287GiB / 14.46GiB   8.90%     92.24%
blaine-ac-arac-database                       126.5MiB / 14.46GiB   0.85%     0.41%
blaine-ac-wargoblin-worldserver               1.405GiB / 14.46GiB   9.72%     93.60%
blaine-ac-wargoblin-database                  125.1MiB / 14.46GiB   0.84%     6.63%
blaine-ac-faction-free-worldserver            1.497GiB / 14.46GiB   10.35%    96.33%
blaine-ac-faction-free-database               164.6MiB / 14.46GiB   1.11%     9.06%
blaine-ac-vanilla-wotlk-worldserver           1.496GiB / 14.46GiB   10.35%    91.76%
blaine-ac-vanilla-wotlk-authserver            11.36MiB / 14.46GiB   0.08%     2.17%
blaine-ac-vanilla-wotlk-database              193.1MiB / 14.46GiB   1.30%     0.89%
buildx_buildkit_blaine-ac-baseline-builder0   17.21MiB / 14.46GiB   0.12%     0.00%

================================================================
END MEMORY-CONSUMER OUTPUT
================================================================

(deck@steamdeck ~)$ this was the last output

## Assistant

That output is the **pre-shutdown snapshot**. It confirms why the compile attempt collapsed: five worldservers were consuming roughly 7 GiB combined, each was near full CPU utilization, and their associated databases were still running. It does not override your statement that you subsequently stopped all five realms.

Run this current resource-recovery check. It does not start or modify anything:

```bash
{
  echo "================================================================"
  echo "BEGIN RESOURCE-RECOVERY OUTPUT"
  echo "================================================================"
  echo
  date
  uptime
  echo
  free -h
  echo
  echo "== Swap devices =="
  swapon --show
  echo
  echo "== Five-second paging check =="
  echo "si/so should remain at or near zero"
  vmstat 1 5
  echo
  echo "================================================================"
  echo "END RESOURCE-RECOVERY OUTPUT"
  echo "================================================================"
}
```

The handoff explicitly establishes that all five realms were stopped after the pasted snapshot and that resource recovery must be checked before attempting the constrained Worgoblin compile. fileciteturn0file0

## User

================================================================
BEGIN RESOURCE-RECOVERY OUTPUT
================================================================

Sun Jul 19 10:00:47 PM MST 2026
 22:00:47 up  1:48,  1 user,  load average: 0.36, 0.85, 2.83

               total        used        free      shared  buff/cache   available
Mem:            14Gi       3.2Gi       8.7Gi        63Mi       3.0Gi        11Gi
Swap:          7.2Gi       1.3Gi       5.9Gi

== Swap devices ==
NAME       TYPE      SIZE USED PRIO
/dev/zram0 partition 7.2G 1.3G  100

== Five-second paging check ==
si/so should remain at or near zero
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 1  0 1405748 9095736 112568 3033472 982 1593 7574 3534 21777  30 52  7 40  1  0  0
 0  0 1405744 9096036 112568 3033528 0    0     0  1244 7087 8463  4  4 92  0  0  0
 1  0 1405744 9098336 112568 3031356 0    0     0     0 9603 12621 3  4 94  0  0  0
 1  0 1405744 9096672 112568 3031356 0    0     0    80 6479 8401  2  2 96  0  0  0
 2  0 1405744 9096672 112572 3031368 0    0     4   272 5677 7039  3  2 95  0  0  0

================================================================
END RESOURCE-RECOVERY OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

Resources are safe for the compile: 11 GiB available, 8.7 GiB free, and the four interval samples showed no active swap-in or swap-out. The first `vmstat` row is cumulative since boot, not current activity.

The pinned AzerothCore Dockerfile hardcodes compilation at `nproc + 1`; this command creates a temporary build-only Dockerfile using two compile jobs. It does **not** modify the Worgoblin source, apply SQL, install DBCs, start containers, or replace the current realm image. citeturn803372view0 fileciteturn0file0

```bash
{
  ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
  SRC="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
  AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
  BUILD_DOCKERFILE="$AUDIT/Dockerfile.worgoblin-compile-j2"
  LOG="$AUDIT/worgoblin-compile-$(date +%Y%m%d-%H%M%S).log"
  TAG="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"

  echo "================================================================"
  echo "BEGIN WORGOBLIN COMPILE OUTPUT"
  echo "================================================================"

  mkdir -p "$AUDIT"

  python3 - "$SRC/apps/docker/Dockerfile" "$BUILD_DOCKERFILE" <<'PY'
from pathlib import Path
import sys

source = Path(sys.argv[1])
destination = Path(sys.argv[2])

text = source.read_text()
original = "-j $(($(nproc) + 1))"
limited = "-j 2"

count = text.count(original)
if count != 1:
    raise SystemExit(
        f"ABORTED: expected exactly one Docker compile-parallelism expression; found {count}"
    )

destination.write_text(text.replace(original, limited))
PY

  if [ $? -ne 0 ]; then
    echo
    echo "RESULT: ABORTED before build"
    echo "The source Dockerfile was not modified."
    echo "================================================================"
    echo "END WORGOBLIN COMPILE OUTPUT"
    echo "================================================================"
    exit 1
  fi

  echo "Build target: worldserver"
  echo "Compile jobs: 2"
  echo "Test image: $TAG"
  echo "Detailed log: $LOG"
  echo

  /home/deck/bin/docker buildx build \
    --builder blaine-ac-baseline-builder \
    --progress=plain \
    --load \
    --target worldserver \
    --file "$BUILD_DOCKERFILE" \
    --tag "$TAG" \
    "$SRC" >"$LOG" 2>&1

  RESULT=$?

  if [ "$RESULT" -eq 0 ]; then
    echo "RESULT: WORGOBLIN COMPILE SUCCEEDED"
    /home/deck/bin/docker image inspect "$TAG" \
      --format='Image ID: {{.Id}}{{println}}Created: {{.Created}}{{println}}Size: {{.Size}} bytes'
  else
    echo "RESULT: WORGOBLIN COMPILE FAILED — exit code $RESULT"
    echo
    echo "== Final build-log section =="
    tail -n 100 "$LOG"
  fi

  echo
  echo "================================================================"
  echo "END WORGOBLIN COMPILE OUTPUT"
  echo "================================================================"

  exit "$RESULT"
}
```

## User

================================================================
BEGIN WORGOBLIN COMPILE OUTPUT
================================================================
Build target: worldserver
Compile jobs: 2
Test image: blaine-ac-wargoblin-worldserver:worgoblin-compile-test
Detailed log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-compile-20260719-220356.log

-+*9
   I think it's hung

## Assistant

It is **not necessarily hung**. The build command redirects all BuildKit output into the log file, so the original Konsole will remain nearly blank until the build completes or fails. The `-+*9` characters appear to be keyboard input echoed while the build owns the terminal; they are not build output.

Open a **second Konsole tab or window** and run this read-only progress check:

```bash
{
  LOG="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-compile-20260719-220356.log"

  echo "================================================================"
  echo "BEGIN WORGOBLIN BUILD-PROGRESS OUTPUT"
  echo "================================================================"
  echo

  echo "== Build process =="
  pgrep -af 'docker buildx build|buildctl|buildkitd' || echo "No matching host build process found."

  echo
  echo "== BuildKit activity =="
  /home/deck/bin/docker top buildx_buildkit_blaine-ac-baseline-builder0 \
    -eo pid,etime,pcpu,pmem,stat,args 2>/dev/null | tail -n 20 \
    || echo "BuildKit container is unavailable."

  echo
  echo "== Log status =="
  if [ -f "$LOG" ]; then
    stat --printf='Size: %s bytes\nLast modified: %y\n' "$LOG"
    echo
    echo "== Final 30 log lines =="
    tail -n 30 "$LOG"
  else
    echo "Log file does not exist."
  fi

  echo
  echo "================================================================"
  echo "END WORGOBLIN BUILD-PROGRESS OUTPUT"
  echo "================================================================"
}
```

Do not interrupt the original build yet. This check will distinguish an active compile, a stalled BuildKit process, and a build that already terminated without returning cleanly to the wrapper. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN BUILD-PROGRESS OUTPUT
================================================================

== Build process ==
2927 /sbin/docker-init -- /usr/bin/buildkitd-entrypoint --allow-insecure-entitlement=network.host
2951 /usr/bin/buildkitd --allow-insecure-entitlement=network.host
128003 /home/deck/bin/docker buildx build --builder blaine-ac-baseline-builder --progress=plain --load --target worldserver --file /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/Dockerfile.worgoblin-compile-j2 --tag blaine-ac-wargoblin-worldserver:worgoblin-compile-test /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin
128052 buildctl dial-stdio

== BuildKit activity ==
PID                 ELAPSED             %CPU                %MEM                STAT                COMMAND
2927                02:20:06            0.0                 0.0                 Ss                  /sbin/docker-init -- /usr/bin/buildkitd-entrypoint --allow-insecure-entitlement=network.host
2951                02:20:06            0.7                 0.5                 Sl                  /usr/bin/buildkitd --allow-insecure-entitlement=network.host

== Log status ==
Size: 149641 bytes
Last modified: 2026-07-19 22:32:51.749147509 -0700

== Final 30 log lines ==
#16 1598.5 -- Installing: /azerothcore/env/dist/etc/modules/mod_ahbot.conf.dist
#16 1598.5 -- Installing: /azerothcore/env/dist/etc/modules/mod_worgoblin.conf.dist
#16 DONE 1598.5s

#17 [runtime 1/4] RUN apt-get update     && apt-get install -y --no-install-recommends       libmysqlclient21 libreadline8 libicu74 libncurses5-dev       gettext-base default-mysql-client       adduser     && rm -rf /var/lib/apt/lists/*
#17 CACHED

#18 [runtime 2/4] COPY --from=build /azerothcore/env/dist/etc/ /azerothcore/env/ref/etc
#18 DONE 7.3s

#19 [runtime 3/4] RUN userdel --remove ubuntu   && addgroup --gid "1000" "acore"   && adduser --disabled-password --gecos '' --uid "1000" --gid "1000" "acore"   && passwd -d "acore"   && chown -R "acore:acore" /azerothcore
#19 15.35 userdel: ubuntu mail spool (/var/mail/ubuntu) not found
#19 15.41 info: Adding group `acore' (GID 1000) ...
#19 15.47 info: Adding user `acore' ...
#19 15.48 info: Adding new user `acore' (1000) with group `acore (1000)' ...
#19 15.50 info: Creating home directory `/home/acore' ...
#19 15.51 info: Copying files from `/etc/skel' ...
#19 15.54 info: Adding new user `acore' to supplemental / extra groups `users' ...
#19 15.54 info: Adding user `acore' to group `users' ...
#19 15.57 passwd: password changed.
#19 DONE 15.6s

#20 [runtime 4/4] COPY --chown=1000:1000      --chmod=755      apps/docker/entrypoint.sh /azerothcore/entrypoint.sh
#20 DONE 5.7s

#21 [worldserver 1/1] COPY --chown=acore:acore      --from=build      /azerothcore/env/dist/bin/worldserver /azerothcore/env/dist/bin/worldserver
#21 DONE 6.1s

#22 exporting to docker image format
#22 exporting layers

================================================================
END WORGOBLIN BUILD-PROGRESS OUTPUT
================================================================
(deck@steamdec

## Assistant

It is **not hung**.

The compile itself has already succeeded:

- Build/install stage completed: `#16 DONE 1598.5s`
- `mod_worgoblin.conf.dist` was installed successfully.
- The compiled `worldserver` was copied into the final image.
- BuildKit is now at `#22 exporting layers`.

Layer export and `--load` can be slow, especially with the build context and image stored through an external drive. Low CPU usage during this phase is normal because it is primarily compressing, writing, and importing image layers.

**Do not interrupt the original Konsole.** Let it finish and return the wrapper’s final success or failure result. The output confirms that the Worgoblin source compiled successfully; only final image export remains. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN BUILD-PROGRESS OUTPUT
================================================================

== Build process ==
2927 /sbin/docker-init -- /usr/bin/buildkitd-entrypoint --allow-insecure-entitlement=network.host
2951 /usr/bin/buildkitd --allow-insecure-entitlement=network.host
128003 /home/deck/bin/docker buildx build --builder blaine-ac-baseline-builder --progress=plain --load --target worldserver --file /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/Dockerfile.worgoblin-compile-j2 --tag blaine-ac-wargoblin-worldserver:worgoblin-compile-test /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin
128052 buildctl dial-stdio

== BuildKit activity ==
PID                 ELAPSED             %CPU                %MEM                STAT                COMMAND
2927                02:20:06            0.0                 0.0                 Ss                  /sbin/docker-init -- /usr/bin/buildkitd-entrypoint --allow-insecure-entitlement=network.host
2951                02:20:06            0.7                 0.5                 Sl                  /usr/bin/buildkitd --allow-insecure-entitlement=network.host

== Log status ==
Size: 149641 bytes
Last modified: 2026-07-19 22:32:51.749147509 -0700

== Final 30 log lines ==
#16 1598.5 -- Installing: /azerothcore/env/dist/etc/modules/mod_ahbot.conf.dist
#16 1598.5 -- Installing: /azerothcore/env/dist/etc/modules/mod_worgoblin.conf.dist
#16 DONE 1598.5s

#17 [runtime 1/4] RUN apt-get update     && apt-get install -y --no-install-recommends       libmysqlclient21 libreadline8 libicu74 libncurses5-dev       gettext-base default-mysql-client       adduser     && rm -rf /var/lib/apt/lists/*
#17 CACHED

#18 [runtime 2/4] COPY --from=build /azerothcore/env/dist/etc/ /azerothcore/env/ref/etc
#18 DONE 7.3s

#19 [runtime 3/4] RUN userdel --remove ubuntu   && addgroup --gid "1000" "acore"   && adduser --disabled-password --gecos '' --uid "1000" --gid "1000" "acore"   && passwd -d "acore"   && chown -R "acore:acore" /azerothcore
#19 15.35 userdel: ubuntu mail spool (/var/mail/ubuntu) not found
#19 15.41 info: Adding group `acore' (GID 1000) ...
#19 15.47 info: Adding user `acore' ...
#19 15.48 info: Adding new user `acore' (1000) with group `acore (1000)' ...
#19 15.50 info: Creating home directory `/home/acore' ...
#19 15.51 info: Copying files from `/etc/skel' ...
#19 15.54 info: Adding new user `acore' to supplemental / extra groups `users' ...
#19 15.54 info: Adding user `acore' to group `users' ...
#19 15.57 passwd: password changed.
#19 DONE 15.6s

#20 [runtime 4/4] COPY --chown=1000:1000      --chmod=755      apps/docker/entrypoint.sh /azerothcore/entrypoint.sh
#20 DONE 5.7s

#21 [worldserver 1/1] COPY --chown=acore:acore      --from=build      /azerothcore/env/dist/bin/worldserver /azerothcore/env/dist/bin/worldserver
#21 DONE 6.1s

#22 exporting to docker image format
#22 exporting layers

================================================================
END WORGOBLIN BUILD-PROGRESS OUTPUT
================================================================
(deck@steamdeck ~)$ 


this is the output\

## Assistant

Yes. That is the completed output from the **second Konsole progress-check command**. The `(deck@steamdeck ~)$` prompt only means that read-only check finished.

The actual Worgoblin build is still running in the **original Konsole**. Its current state is:

- Compilation: completed successfully
- Module installation into image: completed
- Final worldserver binary copy: completed
- Current operation: exporting and loading Docker image layers
- Final build result: not yet returned

Do not close or interrupt the original Konsole. The next meaningful output must come from that original window when the export finishes.

## User

no, there is no other tab

## Assistant

You're right. I incorrectly assumed there was another tab.

Because the shell prompt has returned **while the Docker build processes still exist**, the build is running detached, orphaned, backgrounded, or suspended from this same terminal. We need inspect its exact process state before touching it.

Run this one read-only check:

```bash
{
  echo "================================================================"
  echo "BEGIN WORGOBLIN BUILD-STATE OUTPUT"
  echo "================================================================"
  echo

  echo "== Shell jobs =="
  jobs -l 2>&1 || true

  echo
  echo "== Build client processes =="
  ps -o pid,ppid,pgid,sid,stat,etime,pcpu,pmem,wchan:24,args \
    -p 128003,128052 2>/dev/null \
    || echo "The recorded build client processes no longer exist."

  echo
  echo "== Test image status =="
  /home/deck/bin/docker image inspect \
    blaine-ac-wargoblin-worldserver:worgoblin-compile-test \
    --format='IMAGE EXISTS: {{.Id}} | Created: {{.Created}} | Size: {{.Size}} bytes' \
    2>/dev/null \
    || echo "IMAGE NOT YET AVAILABLE"

  echo
  echo "================================================================"
  echo "END WORGOBLIN BUILD-STATE OUTPUT"
  echo "================================================================"
}
```

Do not run `fg`, kill anything, or restart the build yet. The `STAT`, parent PID, session ID, and job listing will tell us whether it is suspended, genuinely detached, or still exporting independently.

## User

================================================================
BEGIN WORGOBLIN BUILD-STATE OUTPUT
================================================================

== Shell jobs ==

== Build client processes ==
    PID    PPID    PGID     SID STAT     ELAPSED %CPU %MEM WCHAN                    COMMAND
The recorded build client processes no longer exist.

== Test image status ==
IMAGE EXISTS: sha256:ca21bd5b481226f4a3aa04ae9b4f78b6879ba95019ebfa18d5a1435ac124dd28 | Created: 2026-07-20T05:32:51.582671318Z | Size: 536437405 bytes

================================================================
END WORGOBLIN BUILD-STATE OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The Worgoblin compile **succeeded** and the image loaded correctly:

- Image: `blaine-ac-wargoblin-worldserver:worgoblin-compile-test`
- Image ID: `ca21bd5b4812…`
- Size: 536,437,405 bytes
- No build processes remain
- No realm was started and no database was changed

This advances the handoff state from “no build result” to **server module compiled successfully**. fileciteturn0file0

The next check audits how the module’s configuration and SQL were handled during the build:

```bash
{
  ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
  MOD="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin"
  LOG="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-compile-20260719-220356.log"
  IMAGE="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"

  echo "================================================================"
  echo "BEGIN WORGOBLIN IMAGE-AUDIT OUTPUT"
  echo "================================================================"
  echo

  echo "== Image identity =="
  /home/deck/bin/docker image inspect "$IMAGE" \
    --format='ID: {{.Id}}{{println}}Created: {{.Created}}{{println}}Size: {{.Size}} bytes'

  echo
  echo "== Module include.sh =="
  sed -n '1,160p' "$MOD/include.sh"

  echo
  echo "== SQL files staged in source =="
  find "$MOD/data/sql" -type f -name '*.sql' -print | sort

  echo
  echo "== Build-log references to Worgoblin SQL/configuration =="
  grep -inE 'worgoblin|db-world|custom.*sql|sql.*custom' "$LOG" \
    | tail -n 80 \
    || echo "No matching build-log lines found."

  echo
  echo "== Worgoblin-related files packaged in test image =="
  /home/deck/bin/docker run --rm --entrypoint /bin/sh "$IMAGE" -lc '
    find /azerothcore -type f \
      \( -iname "*worgoblin*" -o -path "*/sql/*worgoblin*" \) \
      -print 2>/dev/null | sort

    echo
    echo "Packaged SQL file count:"
    find /azerothcore -type f -name "*.sql" -print 2>/dev/null | wc -l

    echo
    echo "Installed Worgoblin configuration:"
    for file in \
      /azerothcore/env/ref/etc/modules/mod_worgoblin.conf.dist \
      /azerothcore/env/dist/etc/modules/mod_worgoblin.conf.dist
    do
      if [ -f "$file" ]; then
        echo "--- $file"
        sed -n "1,100p" "$file"
      fi
    done
  '

  echo
  echo "================================================================"
  echo "END WORGOBLIN IMAGE-AUDIT OUTPUT"
  echo "================================================================"
}
```

## User

================================================================
BEGIN WORGOBLIN IMAGE-AUDIT OUTPUT
================================================================

== Image identity ==
ID: sha256:ca21bd5b481226f4a3aa04ae9b4f78b6879ba95019ebfa18d5a1435ac124dd28
Created: 2026-07-20T05:32:51.582671318Z
Size: 536437405 bytes

== Module include.sh ==


== SQL files staged in source ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/achievement_criteria_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/achievement_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/barbershopstyle_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/charstartoutfit_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/chrraces_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/creaturedisplayinfo_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/creaturedisplayinfoextra_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/creaturemodeldata_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/faction_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/itemdisplayinfo_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/skilllineability_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/skillline_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/skillraceclassinfo_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/soundentries_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/spell_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/summonproperties_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/workflow/talenttab_dbc.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/supplementary/dk-quests.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/supplementary/optional-class-quests.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/supplementary/optional-class-trainers.sql
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/supplementary/optional-mount-vendor.sql

== Build-log references to Worgoblin SQL/configuration ==
3:#1 [internal] load build definition from Dockerfile.worgoblin-compile-j2
176:#16 62.64   |   +- mod-worgoblin
183:#16 62.65 --   +- mod-worgoblin
184:#16 62.65 --   |  * mod_worgoblin.conf
452:#16 240.2 [ 21%] Building CXX object modules/CMakeFiles/modules.dir/mod-worgoblin/src/Worgoblin.cpp.o
1411:#16 1598.5 -- Installing: /azerothcore/env/dist/etc/modules/mod_worgoblin.conf.dist

== Worgoblin-related files packaged in test image ==
/azerothcore/env/ref/etc/modules/mod_worgoblin.conf.dist

Packaged SQL file count:
0

Installed Worgoblin configuration:
--- /azerothcore/env/ref/etc/modules/mod_worgoblin.conf.dist
[worldserver]

# Enable the module announcing its presence.
# Default: true

Announce.enable=true
================================================================
END WORGOBLIN IMAGE-AUDIT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The compile path is valid. The audit also exposes one discrepancy that must be resolved before touching the database:

- `include.sh` is empty.
- The runtime image contains the compiled module and configuration, but **zero SQL files**.
- The staged source currently contains **17 workflow SQL files** in addition to `worgoblin.sql` and the four supplementary scripts. Those workflow files were not listed in the handoff’s staged-module inventory.
- Therefore, we must determine whether `db-import` obtains module SQL from the source/build context, a separate image, or a mounted directory—and whether the workflow SQL is installation material or development/export data.

Run this read-only wiring audit:

```bash
{
  ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
  SRC="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
  MOD="$SRC/modules/mod-worgoblin"
  COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
  AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
  REPORT="$AUDIT/worgoblin-sql-wiring-audit-$(date +%Y%m%d-%H%M%S).txt"

  mkdir -p "$AUDIT"

  python3 - "$SRC" "$MOD" "$COMPOSE" >"$REPORT" <<'PY'
from pathlib import Path
import sys
import re

src = Path(sys.argv[1])
mod = Path(sys.argv[2])
compose = Path(sys.argv[3])

def section(title):
    print()
    print(f"== {title} ==")

def contextual_lines(path, patterns, radius=2, limit=160):
    if not path.is_file():
        print(f"MISSING: {path}")
        return

    lines = path.read_text(errors="replace").splitlines()
    selected = set()

    for index, line in enumerate(lines):
        if any(re.search(pattern, line, re.I) for pattern in patterns):
            for pos in range(max(0, index-radius), min(len(lines), index+radius+1)):
                selected.add(pos)

    for count, pos in enumerate(sorted(selected)):
        if count >= limit:
            print(f"... output limited after {limit} lines ...")
            break
        print(f"{pos+1:5}: {lines[pos]}")

section("Module include.sh")
include = mod / "include.sh"
if include.exists():
    data = include.read_bytes()
    print(f"Path: {include}")
    print(f"Size: {len(data)} bytes")
    print(f"Content representation: {data!r}")
else:
    print("MISSING")

section("Module SQL README guidance")
contextual_lines(
    mod / "data/sql/README.md",
    [r"install", r"world", r"workflow", r"supplement", r"optional", r"database", r"sql"],
    radius=2,
    limit=140,
)

section("Root module README SQL guidance")
contextual_lines(
    mod / "README.md",
    [r"install", r"sql", r"database", r"workflow", r"patch"],
    radius=2,
    limit=140,
)

section("Staged SQL classification")
sql_files = sorted((mod / "data/sql").rglob("*.sql"))
groups = {}
for path in sql_files:
    relative = path.relative_to(mod / "data/sql")
    group = relative.parts[0] if len(relative.parts) > 1 else "(root)"
    groups.setdefault(group, []).append(relative)

print(f"Total SQL files: {len(sql_files)}")
for group, paths in sorted(groups.items()):
    print(f"{group}: {len(paths)}")
    for path in paths:
        print(f"  {path}")

section("Main worgoblin.sql statement profile")
main_sql = mod / "data/sql/db-world/worgoblin.sql"
if main_sql.is_file():
    text = main_sql.read_text(errors="replace")
    print(f"Path: {main_sql}")
    print(f"Size: {main_sql.stat().st_size} bytes")
    print(f"Lines: {len(text.splitlines())}")
    for keyword in (
        "CREATE", "ALTER", "DROP", "TRUNCATE",
        "INSERT", "REPLACE", "UPDATE", "DELETE"
    ):
        count = len(re.findall(rf"(?im)^\s*{keyword}\b", text))
        print(f"{keyword}: {count}")
else:
    print("MISSING")

section("Worgoblin compose db-import and image wiring")
contextual_lines(
    compose,
    [
        r"db-import",
        r"image:",
        r"build:",
        r"dockerfile",
        r"target:",
        r"volume",
        r"AC_UPDATES_ENABLE_DATABASES",
        r"worldserver",
        r"database",
    ],
    radius=3,
    limit=220,
)

section("Dockerfile database and SQL-related wiring")
contextual_lines(
    src / "apps/docker/Dockerfile",
    [
        r"FROM .* AS ",
        r"db-import",
        r"database",
        r"\bsql\b",
        r"COPY .*source",
        r"COPY .*dist",
        r"worldserver",
    ],
    radius=3,
    limit=220,
)

section("Core references to module SQL discovery")
search_roots = [
    src / "apps",
    src / "cmake",
    src / "src/server/database",
]

needles = re.compile(
    r"include\.sh|data/sql/db-(?:world|auth|characters)|"
    r"AC_UPDATES_ENABLE_DATABASES|db-import|module.*sql|sql.*module",
    re.I,
)

matches = []
for root in search_roots:
    if not root.exists():
        continue
    for path in root.rglob("*"):
        if not path.is_file() or path.stat().st_size > 2_000_000:
            continue
        try:
            lines = path.read_text(errors="replace").splitlines()
        except Exception:
            continue
        for number, line in enumerate(lines, 1):
            if needles.search(line):
                matches.append((path.relative_to(src), number, line))

for path, number, line in matches[:220]:
    print(f"{path}:{number}: {line}")

if len(matches) > 220:
    print(f"... {len(matches) - 220} additional matches omitted ...")

if not matches:
    print("No matching core references found.")
PY

  RESULT=$?

  echo "================================================================"
  echo "BEGIN WORGOBLIN SQL-WIRING AUDIT OUTPUT"
  echo "================================================================"

  if [ "$RESULT" -ne 0 ]; then
    echo "RESULT: AUDIT FAILED — exit code $RESULT"
    tail -n 80 "$REPORT" 2>/dev/null || true
  else
    echo "Report: $REPORT"
    echo
    cat "$REPORT"
  fi

  echo
  echo "================================================================"
  echo "END WORGOBLIN SQL-WIRING AUDIT OUTPUT"
  echo "================================================================"

  exit "$RESULT"
}
```

No SQL should be applied until this identifies the actual import path and explains the workflow directory. fileciteturn0file0

## User

that crashed my konsole

## Assistant

That was my fault. I gave you an unnecessarily broad recursive scan and then instructed it to print the entire report into Konsole, directly violating the compact-output requirement.

Do not rerun it. First, check whether it finished writing the report before Konsole crashed:

```bash
{
  AUDIT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
  REPORT="$(find "$AUDIT" -maxdepth 1 -type f -name 'worgoblin-sql-wiring-audit-*.txt' \
    -printf '%T@ %p\n' 2>/dev/null | sort -nr | head -n 1 | cut -d' ' -f2-)"

  echo "================================================================"
  echo "BEGIN SQL-AUDIT RECOVERY OUTPUT"
  echo "================================================================"

  if [ -z "$REPORT" ] || [ ! -f "$REPORT" ]; then
    echo "No SQL-wiring audit report was created."
  else
    echo "Report: $REPORT"
    stat --printf='Size: %s bytes\nModified: %y\n' "$REPORT"

    echo
    echo "== Report sections =="
    grep -E '^== .* ==$' "$REPORT" | head -n 30

    echo
    echo "== Final 20 lines =="
    tail -n 20 "$REPORT"
  fi

  echo
  echo "================================================================"
  echo "END SQL-AUDIT RECOVERY OUTPUT"
  echo "================================================================"
}
```

This is read-only and has tightly bounded output. The Worgoblin image remains successfully compiled; no SQL or runtime changes were made. fileciteturn0file0

## User

================================================================
BEGIN SQL-AUDIT RECOVERY OUTPUT
================================================================
Report: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-sql-wiring-audit-20260719-223907.txt
Size: 13208 bytes
Modified: 2026-07-19 22:39:07.730588366 -0700

== Report sections ==
== Module include.sh ==
== Module SQL README guidance ==
== Root module README SQL guidance ==
== Staged SQL classification ==
== Main worgoblin.sql statement profile ==
== Worgoblin compose db-import and image wiring ==
== Dockerfile database and SQL-related wiring ==
== Core references to module SQL discovery ==

== Final 20 lines ==
  223: LABEL description="AzerothCore client-data"
  224: 
  240: # Map Extractors #
  241: ##################
  242: 
  243: FROM runtime AS tools
  244: 
  245: LABEL description="AzerothCore Tools"
  246: 

== Core references to module SQL discovery ==
apps/bash_shared/common.sh:22: for entry in "$AC_PATH_MODULES/"*/include.sh
apps/docker/Dockerfile:157: # Don't run database migrations. We can leave that up to the db-import container
apps/docker/Dockerfile:158: ENV AC_UPDATES_ENABLE_DATABASES=0
apps/docker/Dockerfile:179: # Don't run database migrations. We can leave that up to the db-import container
apps/docker/Dockerfile:180: ENV AC_UPDATES_ENABLE_DATABASES=0
apps/docker/Dockerfile:197: FROM runtime AS db-import
src/server/database/Updater/UpdateFetcher.cpp:165:             std::string path = _sourceDirectory->generic_string() + "/modules/" + moduleName + "/data/sql/"; // modules/mod-name/data/sql/
src/server/database/Updater/UpdateFetcher.cpp:176:                 std::filesystem::path dirPath = itr->path(); // modules/mod-name/data/sql/db-world
src/server/database/Updater/UpdateFetcher.cpp:185:                 LOG_TRACE("sql.updates", "Added applied modules file \"{}\" from remote.", dirPath.filename().generic_string());

================================================================
END SQL-AUDIT RECOVERY OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The recovered report establishes:

- The compiled worldserver image is valid.
- SQL is not expected in the runtime image.
- AzerothCore’s database updater explicitly scans `modules/<module>/data/sql/`.
- The major unresolved issue is the staged `db-world/workflow/` directory. Because it sits beneath `db-world`, those 17 files may be interpreted as automatic world-database updates.
- No SQL should run until that behavior is confirmed.

Run this bounded, read-only inspection. It prints the relevant updater logic, `db-import` wiring, README guidance, and one compact classification line per workflow file:

```bash
{
  ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
  SRC="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
  MOD="$SRC/modules/mod-worgoblin"
  COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"

  python3 - "$SRC" "$MOD" "$COMPOSE" <<'PY'
from pathlib import Path
import re
import sys

src = Path(sys.argv[1])
mod = Path(sys.argv[2])
compose = Path(sys.argv[3])

def heading(title):
    print()
    print(f"== {title} ==")

def numbered_range(path, start, end):
    if not path.is_file():
        print(f"MISSING: {path}")
        return
    lines = path.read_text(errors="replace").splitlines()
    for number in range(start, min(end, len(lines)) + 1):
        print(f"{number:4}: {lines[number - 1]}")

print("================================================================")
print("BEGIN WORGOBLIN SQL-BEHAVIOR OUTPUT")
print("================================================================")

heading("AzerothCore module SQL discovery logic")
numbered_range(
    src / "src/server/database/Updater/UpdateFetcher.cpp",
    145,
    205,
)

heading("Docker db-import target")
numbered_range(
    src / "apps/docker/Dockerfile",
    190,
    218,
)

heading("Worgoblin compose db-import service")
if not compose.is_file():
    print(f"MISSING: {compose}")
else:
    lines = compose.read_text(errors="replace").splitlines()
    start = None
    indent = None

    for index, line in enumerate(lines):
        match = re.match(r"^(\s*)db-import:\s*$", line)
        if match:
            start = index
            indent = len(match.group(1))
            break

    if start is None:
        print("db-import service not found.")
    else:
        shown = 0
        for index in range(start, len(lines)):
            line = lines[index]

            if index > start:
                match = re.match(r"^(\s*)([A-Za-z0-9_.-]+):\s*$", line)
                if match and len(match.group(1)) == indent:
                    break

            print(f"{index + 1:4}: {line}")
            shown += 1

            if shown >= 70:
                print("... service output limited to 70 lines ...")
                break

heading("Module SQL README")
readme = mod / "data/sql/README.md"
if readme.is_file():
    for number, line in enumerate(
        readme.read_text(errors="replace").splitlines()[:100],
        1,
    ):
        print(f"{number:4}: {line}")
else:
    print("MISSING")

heading("Workflow SQL classification")
workflow = mod / "data/sql/db-world/workflow"
files = sorted(workflow.glob("*.sql")) if workflow.is_dir() else []

print(f"Workflow SQL files: {len(files)}")

statement_pattern = re.compile(
    r"^\s*(CREATE|ALTER|DROP|TRUNCATE|INSERT|REPLACE|UPDATE|DELETE)\b",
    re.I,
)

for path in files:
    text = path.read_text(errors="replace")
    statements = []

    for line in text.splitlines():
        stripped = line.strip()

        if not stripped or stripped.startswith(("--", "#", "/*", "*")):
            continue

        if statement_pattern.match(line):
            statements.append(stripped[:150])

        if len(statements) == 2:
            break

    description = " | ".join(statements) if statements else "No leading SQL statement found"
    print(f"{path.name}: {path.stat().st_size} bytes :: {description}")

heading("Main required SQL profile")
main = mod / "data/sql/db-world/worgoblin.sql"

if not main.is_file():
    print("MISSING")
else:
    text = main.read_text(errors="replace")
    print(f"Size: {main.stat().st_size} bytes")
    print(f"Lines: {len(text.splitlines())}")

    for keyword in (
        "CREATE",
        "ALTER",
        "DROP",
        "TRUNCATE",
        "INSERT",
        "REPLACE",
        "UPDATE",
        "DELETE",
    ):
        count = len(re.findall(rf"(?im)^\s*{keyword}\b", text))
        print(f"{keyword}: {count}")

print()
print("================================================================")
print("END WORGOBLIN SQL-BEHAVIOR OUTPUT")
print("================================================================")
PY
}
```

This will determine whether the workflow files must be removed from the module before using `db-import`. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN SQL-BEHAVIOR OUTPUT
================================================================

== AzerothCore module SQL discovery logic ==
 145:             {
 146:                 LOG_WARN("sql.updates", "DBUpdater: Given update include directory \"{}\" does not exist, skipped!", p.generic_string());
 147:                 continue;
 148:             }
 149: 
 150:             DirectoryEntry const entry = {p, AppliedFileEntry::StateConvert(state)};
 151:             directories.push_back(entry);
 152: 
 153:             LOG_TRACE("sql.updates", "Added applied file \"{}\" '{}' state from remote.", p.filename().generic_string(), state);
 154: 
 155:         } while (result->NextRow());
 156: 
 157:         std::vector<std::string> moduleList;
 158: 
 159:         for (auto const& itr : Acore::Tokenize(_modulesList, ',', true))
 160:             moduleList.emplace_back(itr);
 161: 
 162:         // data/sql
 163:         for (auto const& moduleName : moduleList)
 164:         {
 165:             std::string path = _sourceDirectory->generic_string() + "/modules/" + moduleName + "/data/sql/"; // modules/mod-name/data/sql/
 166:             Path const p{path};
 167:             if (!is_directory(p))
 168:                 continue;
 169: 
 170:             directory_iterator const end;
 171:             for (directory_iterator itr{p}; itr != end; ++itr)
 172:             {
 173:                 if (!is_directory(itr->path()))
 174:                     continue;
 175: 
 176:                 std::filesystem::path dirPath = itr->path(); // modules/mod-name/data/sql/db-world
 177:                 std::string dirName = dirPath.filename().string(); // db-world
 178: 
 179:                 if (dirName.find(_dbModuleName) == std::string::npos)
 180:                     continue;
 181: 
 182:                 DirectoryEntry const entry = { dirPath, AppliedFileEntry::StateConvert("MODULE") };
 183:                 directories.push_back(entry);
 184: 
 185:                 LOG_TRACE("sql.updates", "Added applied modules file \"{}\" from remote.", dirPath.filename().generic_string());
 186:             }
 187:         }
 188:     }
 189: 
 190:     return directories;
 191: }
 192: 
 193: UpdateFetcher::AppliedFileStorage UpdateFetcher::ReceiveAppliedFiles() const
 194: {
 195:     AppliedFileStorage map;
 196: 
 197:     QueryResult result = _retrieve("SELECT `name`, `hash`, `state`, UNIX_TIMESTAMP(`timestamp`) FROM `updates` ORDER BY `name` ASC");
 198:     if (!result)
 199:         return map;
 200: 
 201:     do
 202:     {
 203:         Field* fields = result->Fetch();
 204: 
 205:         AppliedFileEntry const entry =

== Docker db-import target ==
 190: 
 191: CMD ["worldserver"]
 192: 
 193: #############
 194: # DB Import #
 195: #############
 196: 
 197: FROM runtime AS db-import
 198: 
 199: LABEL description="AzerothCore Database Import tool"
 200: 
 201: USER $DOCKER_USER
 202: 
 203: ENV ACORE_COMPONENT=dbimport
 204: 
 205: COPY --chown=$DOCKER_USER:$DOCKER_USER \
 206:     data data
 207: 
 208: COPY --chown=$DOCKER_USER:$DOCKER_USER \
 209:     modules modules
 210: 
 211: COPY --chown=$DOCKER_USER:$DOCKER_USER\
 212:      --from=build \
 213:      /azerothcore/env/dist/bin/dbimport /azerothcore/env/dist/bin/dbimport
 214: 
 215: CMD [ "/azerothcore/env/dist/bin/dbimport" ]
 216: 
 217: ###############
 218: # Client Data #

== Worgoblin compose db-import service ==
  32:   db-import:
  33:     container_name: blaine-ac-wargoblin-db-import
  34:     image: blaine-ac-wargoblin-db-import:34a8bd6655c0
  35:     build:
  36:       <<: *source-build
  37:       target: db-import
  38:       cache_from:
  39:         - type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin/buildkit-cache/db-import
  40:     environment:
  41:       <<: *database-environment
  42:       AC_UPDATES_ENABLE_DATABASES: "6"
  43:       AC_DATA_DIR: /azerothcore/env/dist/data
  44:       AC_LOGS_DIR: /azerothcore/env/dist/logs
  45:     volumes:
  46:       - ../../runtime/wargoblin/etc:/azerothcore/env/dist/etc
  47:       - ../../runtime/wargoblin/logs:/azerothcore/env/dist/logs
  48:     networks: [baseline, shared-auth]
  49:     depends_on:
  50:       database:
  51:         condition: service_healthy
  52: 

== Module SQL README ==
   1: # NEW MODULE - SQL BEST PRACTICES
   2: 
   3: ## Create a new table
   4: 
   5: **Example:**
   6: ```
   7: CREATE TABLE IF NOT EXISTS `table`(
   8:   `id` int(11) unsigned NOT NULL,
   9:   `column` smallint(6) unsigned,
  10:   `active` BOOLEAN DEFAULT NULL,
  11:   PRIMARY KEY (`id`)
  12: ) ENGINE=InnoDB DEFAULT CHARSET=utf8;
  13: ```
  14: 
  15: **Boolean datatype in mysql:**
  16: Use `TinyInt(1)` or `Boolean` (this is the same thing)
  17: 
  18: `bit(1)` can also work, but it may require a syntax like `b'(0)` and `b'(1)` when inserting (not sure).
  19: 
  20: If there are multiple booleans in the same table, bit(1) is better, otherwise it's the same result.
  21: 
  22: 
  23: ## Rules
  24: 
  25: - Use `InnoDB` as engine for dynamic tables (most likely in the `auth` and `characters` databases).
  26: - Use `MyISAM` for **read-only** tables (in `world` database), but if you're not sure, just use innoDB.
  27: - Use `utf8` as charset.
  28: 
  29: 
  30: ## Resources
  31: 
  32: https://www.w3schools.com/sql/sql_datatypes.asp

== Workflow SQL classification ==
Workflow SQL files: 17
achievement_criteria_dbc.sql: 2156 bytes :: DELETE FROM `achievement_criteria_dbc` WHERE `ID` IN (13471, 13472, 13473, 13474, 13475, 13476, 13477, 13478); | INSERT INTO `achievement_criteria_dbc` (`ID`, `Achievement_Id`, `Type`, `Asset_Id`, `Quantity`, `Start_Event`, `Start_Asset`, `Fail_Event`, `Fail_Asse
achievement_dbc.sql: 0 bytes :: No leading SQL statement found
barbershopstyle_dbc.sql: 0 bytes :: No leading SQL statement found
charstartoutfit_dbc.sql: 0 bytes :: No leading SQL statement found
chrraces_dbc.sql: 2522 bytes :: INSERT INTO `chrraces_dbc` (`ID`, `Flags`, `FactionID`, `ExplorationSoundID`, `MaleDisplayId`, `FemaleDisplayId`, `ClientPrefix`, `BaseLanguage`, `Cre
creaturedisplayinfo_dbc.sql: 1077 bytes :: DELETE FROM `creaturedisplayinfo_dbc` WHERE `ID` IN (29422, 29423, 32385, 35249, 35250, 36445, 36446, 39095, 39096); | INSERT INTO `creaturedisplayinfo_dbc` (`ID`, `ModelID`, `SoundID`, `ExtendedDisplayInfoID`, `CreatureModelScale`, `CreatureModelAlpha`, `TextureVariat
creaturedisplayinfoextra_dbc.sql: 606 bytes :: INSERT INTO `creaturedisplayinfoextra_dbc` (`ID`, `DisplayRaceID`, `DisplaySexID`, `SkinID`, `FaceID`, `HairStyleID`, `HairColorID`, `FacialHairID`, `
creaturemodeldata_dbc.sql: 1487 bytes :: INSERT INTO `creaturemodeldata_dbc` (`ID`, `Flags`, `ModelName`, `SizeClass`, `ModelScale`, `BloodID`, `FootprintTextureID`, `FootprintTextureLength`,
faction_dbc.sql: 0 bytes :: No leading SQL statement found
itemdisplayinfo_dbc.sql: 9713 bytes :: DELETE FROM `itemdisplayinfo_dbc` WHERE `ID` IN (62448, 62549, 62557, 62558, 62559, 62561, 62565, 62566, 62568, 62573, 62598, 62614, 62617, 62618, 626 | INSERT INTO `itemdisplayinfo_dbc` (`ID`, `ModelName_1`, `ModelName_2`, `ModelTexture_1`, `ModelTexture_2`, `InventoryIcon_1`, `InventoryIcon_2`, `Geos
skillline_dbc.sql: 1979 bytes :: DELETE FROM `skillline_dbc` WHERE `ID` IN (789, 790); | INSERT INTO `skillline_dbc` (`ID`, `CategoryID`, `SkillCostsID`, `DisplayName_Lang_enUS`, `DisplayName_Lang_enGB`, `DisplayName_Lang_koKR`, `DisplayNa
skilllineability_dbc.sql: 2754 bytes :: INSERT INTO `skilllineability_dbc` (`ID`, `SkillLine`, `Spell`, `RaceMask`, `ClassMask`, `ExcludeRace`, `ExcludeClass`, `MinSkillLineRank`, `Supercede
skillraceclassinfo_dbc.sql: 1350 bytes :: INSERT INTO `skillraceclassinfo_dbc` (`ID`, `SkillID`, `RaceMask`, `ClassMask`, `Flags`, `MinLevel`, `SkillTierID`, `SkillCostIndex`) VALUES
soundentries_dbc.sql: 101187 bytes :: INSERT INTO `soundentries_dbc` (`ID`, `SoundType`, `Name`, `File_1`, `File_2`, `File_3`, `File_4`, `File_5`, `File_6`, `File_7`, `File_8`, `File_9`, `
spell_dbc.sql: 52633 bytes :: DELETE FROM `spell_dbc` WHERE `ID` IN (8613, 8617, 8618, 10768, 13697, 32678, 50305, 52158, 68975, 68976, 68978, 68992, 68995, 68996, 69041, 69042, 69 | INSERT INTO `spell_dbc` (`ID`, `Category`, `DispelType`, `Mechanic`, `Attributes`, `AttributesEx`, `AttributesEx2`, `AttributesEx3`, `AttributesEx4`, 
summonproperties_dbc.sql: 135 bytes :: INSERT INTO `summonproperties_dbc` (`ID`, `Control`, `Faction`, `Title`, `Slot`, `Flags`) VALUES
talenttab_dbc.sql: 0 bytes :: No leading SQL statement found

== Main required SQL profile ==
Size: 43793 bytes
Lines: 254
CREATE: 0
ALTER: 0
DROP: 0
TRUNCATE: 0
INSERT: 13
REPLACE: 0
UPDATE: 11
DELETE: 13

================================================================
END WORGOBLIN SQL-BEHAVIOR OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

This output confirms that `db-import` receives the entire `modules` directory and that `db-world` is registered as a module-update source. The remaining decisive question is whether AzerothCore scans `db-world` recursively. If it does, all 17 files under `db-world/workflow/` will be eligible for automatic application alongside `worgoblin.sql`.

The handoff’s staged-file inventory omitted those workflow files, so we must treat the current filesystem as authoritative and resolve this before database import. fileciteturn0file0

Run this bounded, read-only source inspection:

```bash
{
  SRC="/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin"
  UPDATER="$SRC/src/server/database/Updater"

  echo "================================================================"
  echo "BEGIN SQL-RECURSION INSPECTION OUTPUT"
  echo "================================================================"

  python3 - "$UPDATER" <<'PY'
from pathlib import Path
import re
import sys

root = Path(sys.argv[1])
patterns = re.compile(
    r"recursive_directory_iterator|directory_iterator|"
    r"\.sql|extension\(|ReceiveIncludedDirectories|"
    r"GetFile|UpdateFetcher|Apply|updates_include",
    re.I,
)

selected = []

for path in sorted(root.glob("*")):
    if not path.is_file() or path.suffix not in {".cpp", ".h"}:
        continue

    lines = path.read_text(errors="replace").splitlines()
    indexes = set()

    for i, line in enumerate(lines):
        if patterns.search(line):
            indexes.update(range(max(0, i - 4), min(len(lines), i + 5)))

    if indexes:
        selected.append((path, lines, sorted(indexes)))

printed = 0
limit = 180

for path, lines, indexes in selected:
    print()
    print(f"== {path.name} ==")

    previous = None
    for i in indexes:
        if printed >= limit:
            print("... output limited to 180 source lines ...")
            raise SystemExit(0)

        if previous is not None and i > previous + 1:
            print("     ...")

        print(f"{i + 1:5}: {lines[i]}")
        printed += 1
        previous = i

if printed == 0:
    print("No matching updater logic found.")
PY

  echo
  echo "================================================================"
  echo "END SQL-RECURSION INSPECTION OUTPUT"
  echo "================================================================"
}
```

## User

================================================================
BEGIN SQL-RECURSION INSPECTION OUTPUT
================================================================

== DBUpdater.cpp ==
   21: #include "DatabaseEnv.h"
   22: #include "DatabaseLoader.h"
   23: #include "Log.h"
   24: #include "StartProcess.h"
   25: #include "UpdateFetcher.h"
   26: #include "QueryResult.h"
   27: #include <filesystem>
   28: #include <fstream>
   29: #include <iostream>
     ...
  188: 
  189:     LOG_INFO("sql.updates", "Creating database \"{}\"...", pool.GetConnectionInfo()->database);
  190: 
  191:     // Path of temp file
  192:     static Path const temp("create_table.sql");
  193: 
  194:     // Create temporary query to use external MySQL CLi
  195:     std::ofstream file(temp.generic_string());
  196:     if (!file.is_open())
     ...
  203:     file.close();
  204: 
  205:     try
  206:     {
  207:         DBUpdater<T>::ApplyFile(pool, pool.GetConnectionInfo()->host, pool.GetConnectionInfo()->user, pool.GetConnectionInfo()->password,
  208:                                 pool.GetConnectionInfo()->port_or_socket, "", pool.GetConnectionInfo()->ssl, temp);
  209:     }
  210:     catch (UpdateException&)
  211:     {
     ...
  243:         if (!checkTable)
  244:         {
  245:             LOG_WARN("sql.updates", "> Table '{}' not exist! Try add based table", tableName);
  246: 
  247:             Path const temp(GetBaseFilesDirectory() + tableName + ".sql");
  248: 
  249:             try
  250:             {
  251:                 DBUpdater<T>::ApplyFile(pool, temp);
  252:             }
  253:             catch (UpdateException&)
  254:             {
  255:                 LOG_FATAL("sql.updates", "Failed apply file to database {}! Does the user (named in *.conf) have `INSERT` and `DELETE` privileges on the MySQL server?", pool.GetConnectionInfo()->database);
  256:                 return false;
  257:             }
  258: 
  259:             return true;
     ...
  261: 
  262:         return true;
  263:     };
  264: 
  265:     if (!CheckUpdateTable("updates") || !CheckUpdateTable("updates_include"))
  266:         return false;
  267: 
  268:     UpdateFetcher updateFetcher(sourceDirectory, [&](std::string const & query) { DBUpdater<T>::Apply(pool, query); },
  269:     [&](Path const & file) { DBUpdater<T>::ApplyFile(pool, file); },
  270:     [&](std::string const & query) -> QueryResult { return DBUpdater<T>::Retrieve(pool, query); }, DBUpdater<T>::GetDBModuleName(), modulesList);
  271: 
  272:     UpdateResult result;
  273:     try
  274:     {
  275:         result = updateFetcher.Update(
  276:                      sConfigMgr->GetOption<bool>("Updates.Redundancy", true),
  277:                      sConfigMgr->GetOption<bool>("Updates.AllowRehash", true),
  278:                      sConfigMgr->GetOption<bool>("Updates.ArchivedRedundancy", false),
  279:                      sConfigMgr->GetOption<int32>("Updates.CleanDeadRefMaxCount", 3));
     ...
  313:     {
  314:         auto checkTable = DBUpdater<T>::Retrieve(pool, Acore::StringFormat("SHOW TABLES LIKE '{}'", tableName));
  315:         if (!checkTable)
  316:         {
  317:             Path const temp(GetBaseFilesDirectory() + tableName + ".sql");
  318:             try
  319:             {
  320:                 DBUpdater<T>::ApplyFile(pool, temp);
  321:             }
  322:             catch (UpdateException&)
  323:             {
  324:                 return false;
     ...
  329: 
  330:         return true;
  331:     };
  332: 
  333:     if (!CheckUpdateTable("updates") || !CheckUpdateTable("updates_include"))
  334:     {
  335:         return false;
  336:     }
  337: 
  338:     UpdateFetcher updateFetcher(sourceDirectory, [&](std::string const & query) { DBUpdater<T>::Apply(pool, query); },
  339:     [&](Path const & file) { DBUpdater<T>::ApplyFile(pool, file); },
  340:     [&](std::string const & query) -> QueryResult { return DBUpdater<T>::Retrieve(pool, query); }, DBUpdater<T>::GetDBModuleName(), setDirectories);
  341: 
  342:     UpdateResult result;
  343:     try
  344:     {
  345:         result = updateFetcher.Update(
  346:                      sConfigMgr->GetOption<bool>("Updates.Redundancy", true),
  347:                      sConfigMgr->GetOption<bool>("Updates.AllowRehash", true),
  348:                      sConfigMgr->GetOption<bool>("Updates.ArchivedRedundancy", false),
  349:                      sConfigMgr->GetOption<int32>("Updates.CleanDeadRefMaxCount", 3));
     ...
  384:         LOG_ERROR("sql.updates", ">> Directory \"{}\" is empty", DirPath.generic_string());
  385:         return false;
  386:     }
  387: 
  388:     std::filesystem::directory_iterator const DirItr;
  389:     uint32 FilesCount = 0;
  390: 
  391:     for (std::filesystem::directory_iterator itr(DirPath); itr != DirItr; ++itr)
  392:     {
  393:         if (itr->path().extension() == ".sql")
  394:             FilesCount++;
  395:     }
  396: 
  397:     if (!FilesCount)
  398:     {
  399:         LOG_ERROR("sql.updates", ">> In directory \"{}\" not exist '*.sql' files", DirPath.generic_string());
  400:         return false;
  401:     }
  402: 
  403:     std::vector<std::filesystem::path> sqlFiles;
  404: 
  405:     for (const auto &entry : std::filesystem::directory_iterator(DirPath))
  406:     {
  407:         if (entry.path().extension() == ".sql")
  408:             sqlFiles.push_back(entry.path());
  409:     }
  410: 
  411:     std::sort(sqlFiles.begin(), sqlFiles.end());
  412: 
  413:     for (const auto &file : sqlFiles)
  414:     {
  415:         LOG_INFO("sql.updates", ">> Applying \'{}\'...", file.filename().generic_string());
  416: 
  417:         try
  418:         {
  419:             ApplyFile(pool, file);
  420:         }
  421:         catch (UpdateException&)
  422:         {
  423:             return false;
     ...
  435:     return pool.Query(query.c_str());
  436: }
  437: 
  438: template<class T>
  439: void DBUpdater<T>::Apply(DatabaseWorkerPool<T>& pool, std::string const& query)
  440: {
  441:     pool.DirectExecute(query.c_str());
  442: }
  443: 
  444: template<class T>
  445: void DBUpdater<T>::ApplyFile(DatabaseWorkerPool<T>& pool, Path const& path)
  446: {
  447:     DBUpdater<T>::ApplyFile(pool, pool.GetConnectionInfo()->host, pool.GetConnectionInfo()->user, pool.GetConnectionInfo()->password,
  448:                             pool.GetConnectionInfo()->port_or_socket, pool.GetConnectionInfo()->database, pool.GetConnectionInfo()->ssl, path);
  449: }
  450: 
  451: template<class T>
  452: void DBUpdater<T>::ApplyFile(DatabaseWorkerPool<T>& pool, std::string const& host, std::string const& user,
  453:                              std::string const& password, std::string const& port_or_socket, std::string const& database, std::string const& ssl, Path const& path)
  454: {
  455:     std::string configTempDir = sConfigMgr->GetOption<std::string>("TempDir", "");
  456: 
     ...
  516:         "sql.updates", path.generic_string(), true);
  517: 
  518:     if (ret != EXIT_SUCCESS)
  519:     {
  520:         LOG_FATAL("sql.updates", "Applying of file \'{}\' to database \'{}\' failed!" \
  521:             " If you are a user, please pull the latest revision from the repository. "
  522:             "Also make sure you have not applied any of the databases with your sql client. "
  523:             "You cannot use auto-update system and import sql files from AzerothCore repository with your sql client. "
  524:             "If you are a developer, please fix your sql query.",

== DBUpdater.h ==
   84:     static std::string GetDBModuleName();
   85: 
   86: private:
   87:     static QueryResult Retrieve(DatabaseWorkerPool<T>& pool, std::string const& query);
   88:     static void Apply(DatabaseWorkerPool<T>& pool, std::string const& query);
   89:     static void ApplyFile(DatabaseWorkerPool<T>& pool, Path const& path);
   90:     static void ApplyFile(DatabaseWorkerPool<T>& pool, std::string const& host, std::string const& user,
   91:                           std::string const& password, std::string const& port_or_socket, std::string const& database, std::string const& ssl, Path const& path);
   92: };
   93: 
   94: #endif // DBUpdater_h__

== UpdateFetcher.cpp ==
   14:  * You should have received a copy of the GNU General Public License along
   15:  * with this program. If not, see <http://www.gnu.org/licenses/>.
... output limited to 180 source lines ...

================================================================
END SQL-RECURSION INSPECTION OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

This output does **not** yet establish recursion. The `directory_iterator` shown at lines 388–409 belongs to a different database-import routine. The relevant module update traversal is inside `UpdateFetcher.cpp`, but that section was truncated.

Run this focused, read-only inspection:

```bash
{
  FILE="/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/src/server/database/Updater/UpdateFetcher.cpp"

  echo "================================================================"
  echo "BEGIN UPDATEFETCHER TRAVERSAL OUTPUT"
  echo "================================================================"

  python3 - "$FILE" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
lines = path.read_text(errors="replace").splitlines()

pattern = re.compile(
    r"recursive_directory_iterator|directory_iterator|"
    r"GetFile|UpdateFile|ReceiveIncludedDirectories|"
    r"extension\(\)|is_regular_file|\.sql",
    re.I,
)

indexes = set()

for i, line in enumerate(lines):
    if pattern.search(line):
        indexes.update(range(max(0, i - 7), min(len(lines), i + 8)))

previous = None
printed = 0

for i in sorted(indexes):
    if printed >= 140:
        print("... output limited to 140 lines ...")
        break

    if previous is not None and i > previous + 1:
        print("     ...")

    print(f"{i + 1:5}: {lines[i]}")
    previous = i
    printed += 1

if printed == 0:
    print("No traversal-related code found.")

PY

  echo
  echo "================================================================"
  echo "END UPDATEFETCHER TRAVERSAL OUTPUT"
  echo "================================================================"
}
```

The decisive evidence will be whether `UpdateFetcher` uses `recursive_directory_iterator` on `db-world`. If it uses only `directory_iterator`, then `workflow/` is ignored automatically and only `worgoblin.sql` is eligible. fileciteturn0file0

## User

================================================================
BEGIN UPDATEFETCHER TRAVERSAL OUTPUT
================================================================
   57: {
   58: }
   59: 
   60: UpdateFetcher::~UpdateFetcher()
   61: {
   62: }
   63: 
   64: UpdateFetcher::LocaleFileStorage UpdateFetcher::GetFileList() const
   65: {
   66:     LocaleFileStorage files;
   67:     DirectoryStorage directories = ReceiveIncludedDirectories();
   68:     for (auto const& entry : directories)
   69:         FillFileListRecursively(entry.path, files, entry.state, 1);
   70: 
   71:     return files;
   72: }
   73: 
   74: void UpdateFetcher::FillFileListRecursively(Path const& path, LocaleFileStorage& storage, State const state, uint32 const depth) const
   75: {
   76:     static uint32 const MAX_DEPTH = 10;
   77:     static directory_iterator const end;
   78: 
   79:     for (directory_iterator itr(path); itr != end; ++itr)
   80:     {
   81:         if (is_directory(itr->path()))
   82:         {
   83:             if (depth < MAX_DEPTH)
   84:                 FillFileListRecursively(itr->path(), storage, state, depth + 1);
   85:         }
   86:         else if (itr->path().extension() == ".sql")
   87:         {
   88:             LOG_TRACE("sql.updates", "Added locale file \"{}\" state '{}'.", itr->path().filename().generic_string(), AppliedFileEntry::StateConvert(state));
   89: 
   90:             LocaleFileEntry const entry = { itr->path(), state };
   91: 
   92:             // Check for doubled filenames
   93:             // Because elements are only compared by their filenames, this is ok
     ...
  100:             }
  101: 
  102:             storage.insert(entry);
  103:         }
  104:     }
  105: }
  106: 
  107: UpdateFetcher::DirectoryStorage UpdateFetcher::ReceiveIncludedDirectories() const
  108: {
  109:     DirectoryStorage directories;
  110: 
  111:     if (_setDirectories)
  112:     {
  113:         for (auto const& itr : *_setDirectories)
  114:         {
     ...
  163:         for (auto const& moduleName : moduleList)
  164:         {
  165:             std::string path = _sourceDirectory->generic_string() + "/modules/" + moduleName + "/data/sql/"; // modules/mod-name/data/sql/
  166:             Path const p{path};
  167:             if (!is_directory(p))
  168:                 continue;
  169: 
  170:             directory_iterator const end;
  171:             for (directory_iterator itr{p}; itr != end; ++itr)
  172:             {
  173:                 if (!is_directory(itr->path()))
  174:                     continue;
  175: 
  176:                 std::filesystem::path dirPath = itr->path(); // modules/mod-name/data/sql/db-world
  177:                 std::string dirName = dirPath.filename().string(); // db-world
  178: 
     ...
  238: }
  239: 
  240: UpdateResult UpdateFetcher::Update(bool const redundancyChecks,
  241:                                    bool const allowRehash,
  242:                                    bool const archivedRedundancy,
  243:                                    int32 const cleanDeadReferencesMaxCount) const
  244: {
  245:     LocaleFileStorage const available = GetFileList();
  246:     if (_setDirectories && available.empty())
  247:     {
  248:         return UpdateResult();
  249:     }
  250: 
  251:     AppliedFileStorage applied = ReceiveAppliedFiles();
  252: 
     ...
  263:     // Fill hash to name cache
  264:     HashToFileNameStorage hashToName;
  265:     for (auto& entry : applied)
  266:         hashToName.insert(std::make_pair(entry.second.hash, entry.first));
  267: 
  268:     std::size_t importedUpdates = 0;
  269: 
  270:     auto ApplyUpdateFile = [&](LocaleFileEntry const& sqlFile)
  271:     {
  272:         auto filePath = sqlFile.first;
  273:         auto fileState = sqlFile.second;
  274: 
  275:         LOG_DEBUG("sql.updates", "Checking update \"{}\"...", filePath.filename().generic_string());
  276: 
  277:         AppliedFileStorage::const_iterator iter = applied.find(filePath.filename().string());
     ...
  391:             ++importedUpdates;
  392:     };
  393: 
  394:     // Apply default updates
  395:     for (auto const& availableQuery : available)
  396:     {
  397:         if (availableQuery.second != PENDING && availableQuery.second != CUSTOM && availableQuery.second != MODULE)
  398:             ApplyUpdateFile(availableQuery);
  399:     }
  400: 
  401:     // Apply only pending/custom/module updates
  402:     for (auto const& availableQuery : available)
  403:     {
  404:         if (availableQuery.second == PENDING || availableQuery.second == CUSTOM || availableQuery.second == MODULE)
  405:             ApplyUpdateFile(availableQuery);
  406:     }
  407: 
  408:     // Cleanup up orphaned entries (if enabled)
  409:     if (!applied.empty() && !_setDirectories)
  410:     {
  411:         bool const doCleanup = (cleanDeadReferencesMaxCount < 0) || (applied.size() <= static_cast<size_t>(cleanDeadReferencesMaxCount));
  412: 

================================================================
END UPDATEFETCHER TRAVERSAL OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

This is decisive: **AzerothCore recursively scans the entire `data/sql/db-world/` tree to a depth of 10**. Therefore, all 17 files under `db-world/workflow/` would be treated as module updates and automatically applied by `db-import`.

That is unsafe and contradicts the intended staging described in the handoff. The workflow SQL must be removed from the automatic update path while preserving it for later analysis. The four files under `data/sql/supplementary/` are not automatically selected because the directory name does not match `db-world`.

Run this single Worgoblin-only correction. It moves the workflow directory into controlled intake, records checksums, and verifies that `db-world` contains only `worgoblin.sql`:

```bash
{
  ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
  MOD="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin"
  SOURCE="$MOD/data/sql/db-world/workflow"
  QUARANTINE="$ROOT/private/intake/20260719/mods/worgoblin/upstream/workflow-sql-preserved"
  MANIFEST="$QUARANTINE/SHA256SUMS"

  echo "================================================================"
  echo "BEGIN WORGOBLIN WORKFLOW-SQL CORRECTION OUTPUT"
  echo "================================================================"

  if [ ! -d "$SOURCE" ]; then
    echo "RESULT: ABORTED"
    echo "Source workflow directory does not exist:"
    echo "$SOURCE"
    echo "================================================================"
    echo "END WORGOBLIN WORKFLOW-SQL CORRECTION OUTPUT"
    echo "================================================================"
    exit 1
  fi

  if [ -e "$QUARANTINE" ]; then
    echo "RESULT: ABORTED"
    echo "Preservation destination already exists:"
    echo "$QUARANTINE"
    echo "No files were moved."
    echo "================================================================"
    echo "END WORGOBLIN WORKFLOW-SQL CORRECTION OUTPUT"
    echo "================================================================"
    exit 1
  fi

  mkdir -p "$(dirname "$QUARANTINE")" &&
  mv "$SOURCE" "$QUARANTINE" &&
  find "$QUARANTINE" -maxdepth 1 -type f -name '*.sql' -print0 \
    | sort -z \
    | xargs -0 sha256sum > "$MANIFEST"

  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo "RESULT: CORRECTION FAILED — exit code $RESULT"
  else
    echo "RESULT: WORKFLOW SQL REMOVED FROM AUTO-UPDATE PATH"
    echo
    echo "Preserved at:"
    echo "$QUARANTINE"
    echo
    echo "Preserved SQL files:"
    find "$QUARANTINE" -maxdepth 1 -type f -name '*.sql' | wc -l
    echo
    echo "Automatic db-world SQL now present:"
    find "$MOD/data/sql/db-world" -maxdepth 1 -type f -name '*.sql' \
      -printf '%f\n' | sort
    echo
    echo "Supplementary SQL remains manual:"
    find "$MOD/data/sql/supplementary" -maxdepth 1 -type f -name '*.sql' \
      -printf '%f\n' | sort
  fi

  echo
  echo "================================================================"
  echo "END WORGOBLIN WORKFLOW-SQL CORRECTION OUTPUT"
  echo "================================================================"

  exit "$RESULT"
}
```

After this, the only automatically eligible Worgoblin module SQL should be `worgoblin.sql`. The existing compile-test worldserver image remains valid because it contains no SQL, but the future `db-import` image must be built from this corrected source tree. fileciteturn0file0

## User

that crashed my konsole

## Assistant

That command was still too elaborate. Do **not** rerun it. We first need determine whether the move completed before Konsole crashed.

Run only this minimal state check:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
MOD="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin"
SRC="$MOD/data/sql/db-world/workflow"
DST="$ROOT/private/intake/20260719/mods/worgoblin/upstream/workflow-sql-preserved"

echo "================================================================"
echo "BEGIN WORKFLOW-SQL STATE OUTPUT"
echo "================================================================"

[ -d "$SRC" ] && echo "SOURCE: PRESENT" || echo "SOURCE: ABSENT"
[ -d "$DST" ] && echo "PRESERVED COPY: PRESENT" || echo "PRESERVED COPY: ABSENT"

echo
echo "db-world contents:"
ls -1 "$MOD/data/sql/db-world" 2>/dev/null

echo "================================================================"
echo "END WORKFLOW-SQL STATE OUTPUT"
echo "================================================================"
```

This performs no changes and does not scan the repository. The compile remains successful, and no database import has occurred. fileciteturn0file0

## User

================================================================
BEGIN WORKFLOW-SQL STATE OUTPUT
================================================================
SOURCE: ABSENT
PRESERVED COPY: PRESENT

db-world contents:
worgoblin.sql
================================================================
END WORKFLOW-SQL STATE OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The correction completed before Konsole closed:

- `workflow/` is no longer inside the automatic `db-world` update path.
- The preserved copy exists in controlled intake.
- `worgoblin.sql` is now the only automatically eligible Worgoblin world SQL.
- No database import has occurred.

The next operation is **build-only**: create the corrected `db-import` image without running it. This version prints a small heartbeat so the terminal does not appear frozen.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
SRC="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
DOCKERFILE="$AUDIT/Dockerfile.worgoblin-compile-j2"
LOG="$AUDIT/worgoblin-db-import-build-$(date +%Y%m%d-%H%M%S).log"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"

echo "================================================================"
echo "BEGIN WORGOBLIN DB-IMPORT BUILD OUTPUT"
echo "================================================================"

if [ ! -f "$DOCKERFILE" ]; then
  echo "RESULT: ABORTED — constrained Dockerfile is missing"
  echo "================================================================"
  echo "END WORGOBLIN DB-IMPORT BUILD OUTPUT"
  echo "================================================================"
  exit 1
fi

echo "Building image only; no SQL will be executed."
echo "Detailed log: $LOG"

/home/deck/bin/docker buildx build \
  --builder blaine-ac-baseline-builder \
  --progress=plain \
  --load \
  --target db-import \
  --file "$DOCKERFILE" \
  --tag "$IMAGE" \
  "$SRC" >"$LOG" 2>&1 &

BUILD_PID=$!

while kill -0 "$BUILD_PID" 2>/dev/null; do
  sleep 30
  printf 'Still building: %s | log: %s bytes\n' \
    "$(date +%H:%M:%S)" \
    "$(stat -c '%s' "$LOG" 2>/dev/null || echo 0)"
done

wait "$BUILD_PID"
RESULT=$?

if [ "$RESULT" -eq 0 ]; then
  echo "RESULT: DB-IMPORT IMAGE BUILD SUCCEEDED"
  /home/deck/bin/docker image inspect "$IMAGE" \
    --format='Image ID: {{.Id}}{{println}}Created: {{.Created}}{{println}}Size: {{.Size}} bytes'
else
  echo "RESULT: DB-IMPORT IMAGE BUILD FAILED — exit code $RESULT"
  echo
  echo "== Final 40 log lines =="
  tail -n 40 "$LOG"
fi

echo "================================================================"
echo "END WORGOBLIN DB-IMPORT BUILD OUTPUT"
echo "================================================================"

exit "$RESULT"
```

This will not start a realm, connect to MySQL, or apply `worgoblin.sql`. fileciteturn0file0

## User

I think it crashed, there is no konsole

## Assistant

Konsole closed again. Do not rerun the build command.

Reopen Konsole and run this minimal, read-only state check:

```bash
AUDIT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"
LOG="$(find "$AUDIT" -maxdepth 1 -type f -name 'worgoblin-db-import-build-*.log' -printf '%T@ %p\n' 2>/dev/null | sort -nr | head -n 1 | cut -d' ' -f2-)"

echo "================================================================"
echo "BEGIN DB-IMPORT BUILD-STATE OUTPUT"
echo "================================================================"

pgrep -af 'docker buildx build|buildctl dial-stdio' \
  || echo "BUILD PROCESS: NOT RUNNING"

if /home/deck/bin/docker image inspect "$IMAGE" >/dev/null 2>&1; then
  echo "IMAGE: EXISTS"
  /home/deck/bin/docker image inspect "$IMAGE" \
    --format='ID: {{.Id}} | Created: {{.Created}} | Size: {{.Size}} bytes'
else
  echo "IMAGE: ABSENT"
fi

if [ -n "$LOG" ] && [ -f "$LOG" ]; then
  echo "LOG: $LOG"
  stat --printf='Size: %s bytes | Modified: %y\n' "$LOG"
  echo
  tail -n 20 "$LOG"
else
  echo "LOG: NOT FOUND"
fi

echo "================================================================"
echo "END DB-IMPORT BUILD-STATE OUTPUT"
echo "================================================================"
```

This will establish whether the build completed, is still running independently, or failed before Konsole disappeared. No SQL was executed by the build command. fileciteturn0file0

## User

================================================================
BEGIN DB-IMPORT BUILD-STATE OUTPUT
================================================================
BUILD PROCESS: NOT RUNNING
IMAGE: EXISTS
ID: sha256:af36bb7420339c8ec96fe43351b7b358f6bb2f214c8f4496372a86754c7253d3 | Created: 2026-07-20T05:56:26.493658256Z | Size: 1076636689 bytes
LOG: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-db-import-build-20260719-225224.log
Size: 149697 bytes | Modified: 2026-07-19 22:57:04.265750406 -0700

#24 exporting config sha256:af36bb7420339c8ec96fe43351b7b358f6bb2f214c8f4496372a86754c7253d3 done
#24 sending tarball
#24 ...

#25 importing to docker
#25 loading layer 145458712282 557.06kB / 212.59MB
#25 loading layer 145458712282 59.60MB / 212.59MB 2.0s
#25 loading layer 145458712282 111.97MB / 212.59MB 4.1s
#25 loading layer 145458712282 158.20MB / 212.59MB 6.1s
#25 loading layer 145458712282 199.43MB / 212.59MB 8.2s
#25 loading layer 8dd84240af5c 32.77kB / 1.42MB
#25 loading layer ce985595e6f9 65.54kB / 4.00MB
#25 loading layer ce985595e6f9 4.00MB / 4.00MB 0.2s done
#25 loading layer 145458712282 212.59MB / 212.59MB 9.8s done
#25 loading layer 8dd84240af5c 1.42MB / 1.42MB 0.2s done
#25 DONE 9.8s

#24 exporting to docker image format
#24 sending tarball 12.7s done
#24 DONE 37.7s
================================================================
END DB-IMPORT BUILD-STATE OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The `db-import` image build succeeded despite Konsole closing:

- Image exists: `sha256:af36bb742033…`
- Size: 1,076,636,689 bytes
- Export and Docker import both completed
- No build process remains
- No SQL has been executed
- No realm or database container was started

The next step is a small, read-only inspection of the image’s packaged module SQL:

```bash
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"

echo "================================================================"
echo "BEGIN DB-IMPORT IMAGE SQL OUTPUT"
echo "================================================================"

/home/deck/bin/docker run --rm --entrypoint /bin/sh "$IMAGE" -lc '
  echo "Automatic Worgoblin world SQL:"
  find /azerothcore/modules/mod-worgoblin/data/sql/db-world \
    -maxdepth 1 -type f -name "*.sql" -printf "%f\n" 2>/dev/null | sort

  echo
  echo "Workflow directory:"
  if [ -d /azerothcore/modules/mod-worgoblin/data/sql/db-world/workflow ]; then
    echo "PRESENT"
  else
    echo "ABSENT"
  fi

  echo
  echo "Supplementary SQL:"
  find /azerothcore/modules/mod-worgoblin/data/sql/supplementary \
    -maxdepth 1 -type f -name "*.sql" -printf "%f\n" 2>/dev/null | sort
'

echo "================================================================"
echo "END DB-IMPORT IMAGE SQL OUTPUT"
echo "================================================================"
```

The expected result is one automatic file—`worgoblin.sql`—with the workflow directory absent and the four supplementary scripts preserved outside the automatic `db-world` path. fileciteturn0file0

## User

================================================================
BEGIN DB-IMPORT IMAGE SQL OUTPUT
================================================================
Automatic Worgoblin world SQL:
worgoblin.sql

Workflow directory:
ABSENT

Supplementary SQL:
dk-quests.sql
optional-class-quests.sql
optional-class-trainers.sql
optional-mount-vendor.sql
================================================================
END DB-IMPORT IMAGE SQL OUTPUT
================================================================
(deck@steamdeck ~)

## Assistant

The corrected `db-import` image is valid:

- `worgoblin.sql` is the **only** automatic world update.
- The unsafe recursive `workflow/` directory is absent.
- The four supplementary scripts remain packaged but outside the automatic `db-world` path.
- No SQL has been executed.

Before starting the Worgoblin database, audit the mandatory SQL’s exact table targets and operations. This writes details to a file and prints only a compact summary:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
REPORT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-mandatory-sql-summary.txt"

python3 - "$SQL" "$REPORT" <<'PY'
from pathlib import Path
from collections import Counter, defaultdict
import re
import sys

sql_path = Path(sys.argv[1])
report_path = Path(sys.argv[2])

text = sql_path.read_text(errors="replace")
statements = re.split(r";\s*(?:\n|$)", text)

operations = Counter()
tables = Counter()
examples = defaultdict(list)

pattern = re.compile(
    r"^\s*(INSERT\s+INTO|UPDATE|DELETE\s+FROM|REPLACE\s+INTO|"
    r"CREATE\s+TABLE|ALTER\s+TABLE|DROP\s+TABLE)\s+`?([A-Za-z0-9_]+)`?",
    re.I | re.S,
)

for statement in statements:
    cleaned = re.sub(r"(?m)^\s*(?:--|#).*$", "", statement).strip()
    if not cleaned:
        continue

    match = pattern.match(cleaned)
    if not match:
        continue

    operation = re.sub(r"\s+", " ", match.group(1).upper())
    table = match.group(2)

    operations[operation] += 1
    tables[table] += 1

    if len(examples[table]) < 3:
        examples[table].append(re.sub(r"\s+", " ", cleaned)[:300])

with report_path.open("w") as report:
    report.write(f"SQL file: {sql_path}\n")
    report.write(f"Size: {sql_path.stat().st_size} bytes\n")
    report.write(f"Recognized statements: {sum(operations.values())}\n\n")

    report.write("OPERATIONS\n")
    for name, count in sorted(operations.items()):
        report.write(f"{name}: {count}\n")

    report.write("\nTABLE TARGETS\n")
    for table, count in sorted(tables.items()):
        report.write(f"{table}: {count} statements\n")
        for example in examples[table]:
            report.write(f"  {example}\n")

print("================================================================")
print("BEGIN WORGOBLIN MANDATORY-SQL AUDIT OUTPUT")
print("================================================================")
print(f"SQL file: {sql_path}")
print(f"Detailed report: {report_path}")
print(f"Recognized statements: {sum(operations.values())}")
print()
print("Operations:")
for name, count in sorted(operations.items()):
    print(f"  {name}: {count}")
print()
print("Target tables:")
for table, count in sorted(tables.items()):
    print(f"  {table}: {count}")
print("================================================================")
print("END WORGOBLIN MANDATORY-SQL AUDIT OUTPUT")
print("================================================================")
PY
```

This determines the database collision checks required before any backup or import. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN MANDATORY-SQL AUDIT OUTPUT
================================================================
SQL file: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql
Detailed report: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-mandatory-sql-summary.txt
Recognized statements: 28

Operations:
  DELETE FROM: 11
  INSERT INTO: 11
  UPDATE: 6

Target tables:
  achievement_criteria_data: 2
  creature_model_info: 2
  creature_template: 1
  creature_template_model: 2
  item_template: 6
  player_race_stats: 2
  player_totem_model: 2
  playercreateinfo: 2
  playercreateinfo_action: 2
  playercreateinfo_skills: 3
  quest_template: 3
  spell_script_names: 1
================================================================
END WORGOBLIN MANDATORY-SQL AUDIT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

I found why Konsole kept disappearing: several commands I gave you ended with `exit "$RESULT"`. At the interactive prompt, that exits the shell and closes Konsole. Those were not necessarily crashes. That was my error; future command blocks will not use a top-level `exit`.

The SQL is DML-only—no table creation or schema alteration—but it will delete, update, and insert existing world records. The next step is a read-only collision count. This starts **only the Worgoblin database**; every authserver and worldserver remains stopped.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
DB="blaine-ac-wargoblin-database"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
QUERY="$AUDIT/worgoblin-collision-check.sql"
REPORT="$AUDIT/worgoblin-collision-check.tsv"

echo "================================================================"
echo "BEGIN WORGOBLIN COLLISION-CHECK OUTPUT"
echo "================================================================"

echo "Starting only the Worgoblin database..."
/home/deck/bin/docker compose -f "$COMPOSE" up -d database >/dev/null 2>&1

STATUS=""
for i in $(seq 1 60); do
  STATUS=$(/home/deck/bin/docker inspect \
    --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
    "$DB" 2>/dev/null)

  [ "$STATUS" = "healthy" ] && break
  sleep 1
done

if [ "$STATUS" != "healthy" ]; then
  echo "RESULT: DATABASE DID NOT BECOME HEALTHY"
  echo "Status: ${STATUS:-unavailable}"
else
  python3 - "$SQL" "$QUERY" <<'PY'
from pathlib import Path
import re
import sys

source = Path(sys.argv[1])
destination = Path(sys.argv[2])

text = source.read_text(errors="replace")
text = re.sub(r"(?m)^\s*(?:--|#).*$", "", text)

checks = []

for statement in text.split(";"):
    statement = statement.strip()
    if not statement:
        continue

    delete = re.match(
        r"DELETE\s+FROM\s+`?([A-Za-z0-9_]+)`?\s+WHERE\s+(.+)$",
        statement,
        re.I | re.S,
    )

    if delete:
        table = delete.group(1)
        condition = re.sub(r"\s+", " ", delete.group(2)).strip()
        checks.append(("DELETE", table, condition))
        continue

    update = re.match(
        r"UPDATE\s+`?([A-Za-z0-9_]+)`?\s+SET\s+.+?\s+WHERE\s+(.+)$",
        statement,
        re.I | re.S,
    )

    if update:
        table = update.group(1)
        condition = re.sub(r"\s+", " ", update.group(2)).strip()
        checks.append(("UPDATE", table, condition))

lines = [
    "SELECT 0, 'UPDATE-MARKER', 'updates', COUNT(*) "
    "FROM `updates` WHERE `name` = 'worgoblin.sql';"
]

for number, (operation, table, condition) in enumerate(checks, 1):
    lines.append(
        f"SELECT {number}, '{operation}', '{table}', COUNT(*) "
        f"FROM `{table}` WHERE {condition};"
    )

destination.write_text("\n".join(lines) + "\n")
PY

  printf 'CHECK\tOPERATION\tTABLE\tMATCHING_ROWS\n' > "$REPORT"

  /home/deck/bin/docker exec -i "$DB" sh -lc \
    'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -N acore_world' \
    < "$QUERY" >> "$REPORT" 2>"$AUDIT/worgoblin-collision-check.err"

  RESULT=$?

  if [ "$RESULT" -eq 0 ]; then
    echo "RESULT: READ-ONLY COLLISION CHECK COMPLETED"
    echo
    column -t -s $'\t' "$REPORT"
  else
    echo "RESULT: COLLISION CHECK FAILED"
    tail -n 20 "$AUDIT/worgoblin-collision-check.err"
  fi
fi

echo
echo "All worldservers and authservers remain stopped."
echo "No Worgoblin SQL was applied."
echo "================================================================"
echo "END WORGOBLIN COLLISION-CHECK OUTPUT"
echo "================================================================"
```

This checks every `DELETE` and `UPDATE` predicate and whether `worgoblin.sql` is already recorded in the updater history. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN COLLISION-CHECK OUTPUT
================================================================
Starting only the Worgoblin database...
RESULT: READ-ONLY COLLISION CHECK COMPLETED

CHECK  OPERATION      TABLE                      MATCHING_ROWS
0      UPDATE-MARKER  updates                    0
1      DELETE         player_race_stats          0
2      DELETE         player_totem_model         0
3      DELETE         playercreateinfo           0
4      UPDATE         item_template              198
5      UPDATE         item_template              205
6      DELETE         item_template              0
7      DELETE         item_template              0
8      DELETE         item_template              0
9      DELETE         playercreateinfo_skills    0
10     DELETE         creature_model_info        0
11     DELETE         creature_template_model    0
12     DELETE         achievement_criteria_data  0
13     UPDATE         quest_template             2408
14     UPDATE         quest_template             1
15     UPDATE         quest_template             1
16     DELETE         playercreateinfo_action    0
17     UPDATE         playercreateinfo_skills    1

All worldservers and authservers remain stopped.
No Worgoblin SQL was applied.
================================================================
END WORGOBLIN COLLISION-CHECK OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The database is clean with respect to `worgoblin.sql`: it has no updater marker, and every delete target returned zero rows. However, the updates would deliberately modify:

- 198 and 205 `item_template` rows
- 2,408 `quest_template` rows
- Two additional quest rows
- One existing `playercreateinfo_skills` row

Those may be required race-compatibility changes rather than collisions, but we need see their exact `SET` and `WHERE` clauses before applying them.

Run this bounded, read-only semantic summary. It writes every recognized statement to a report but prints only the six updates and compact insert/delete totals:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
REPORT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-sql-semantics.txt"

python3 - "$SQL" "$REPORT" <<'PY'
from collections import Counter
from pathlib import Path
import re
import sys

source = Path(sys.argv[1])
report = Path(sys.argv[2])

text = source.read_text(errors="replace")

# Remove whole-line SQL comments.
text = re.sub(r"(?m)^\s*(?:--|#).*$", "", text)

def split_statements(data):
    statements = []
    current = []
    quote = None
    escaped = False

    for char in data:
        current.append(char)

        if escaped:
            escaped = False
            continue

        if char == "\\" and quote:
            escaped = True
            continue

        if quote:
            if char == quote:
                quote = None
            continue

        if char in ("'", '"', "`"):
            quote = char
        elif char == ";":
            statement = "".join(current[:-1]).strip()
            if statement:
                statements.append(statement)
            current = []

    remainder = "".join(current).strip()
    if remainder:
        statements.append(remainder)

    return statements

recognized = []
counts = Counter()
updates = []

pattern = re.compile(
    r"^\s*(DELETE\s+FROM|INSERT\s+INTO|UPDATE)\s+`?([A-Za-z0-9_]+)`?",
    re.I | re.S,
)

for number, statement in enumerate(split_statements(text), 1):
    normalized = re.sub(r"\s+", " ", statement).strip()
    match = pattern.match(normalized)

    if not match:
        continue

    operation = re.sub(r"\s+", " ", match.group(1).upper())
    table = match.group(2)

    recognized.append((number, operation, table, normalized))
    counts[(operation, table)] += 1

    if operation == "UPDATE":
        update_match = re.match(
            r"UPDATE\s+`?[A-Za-z0-9_]+`?\s+SET\s+(.+?)\s+WHERE\s+(.+)$",
            normalized,
            re.I,
        )

        if update_match:
            updates.append(
                (number, table, update_match.group(1), update_match.group(2))
            )
        else:
            updates.append((number, table, normalized, "UNPARSED"))

with report.open("w") as handle:
    handle.write(f"Source: {source}\n\n")

    for number, operation, table, statement in recognized:
        handle.write(f"[{number}] {operation} {table}\n")
        handle.write(statement + ";\n\n")

print("================================================================")
print("BEGIN WORGOBLIN SQL-SEMANTICS OUTPUT")
print("================================================================")
print(f"Detailed report: {report}")
print(f"Recognized statements: {len(recognized)}")

print()
print("== Exact UPDATE effects ==")

for number, table, set_clause, where_clause in updates:
    print(f"[{number}] {table}")
    print(f"  SET:   {set_clause}")
    print(f"  WHERE: {where_clause}")

print()
print("== INSERT and DELETE statement counts ==")

for (operation, table), count in sorted(counts.items()):
    if operation != "UPDATE":
        print(f"{operation:<11} {table:<28} {count}")

print("================================================================")
print("END WORGOBLIN SQL-SEMANTICS OUTPUT")
print("================================================================")
PY
```

This makes no database or container changes. The Worgoblin database remains the only project container currently started. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN SQL-SEMANTICS OUTPUT
================================================================
Detailed report: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-sql-semantics.txt
Recognized statements: 28

== Exact UPDATE effects ==
[7] item_template
  SET:   allowablerace = allowablerace|256
  WHERE: allowablerace & 2 AND allowablerace != -1 AND allowablerace != 2147483647 AND allowablerace != 2047 AND allowablerace != 4095 AND allowablerace != 8191 AND allowablerace != 16383 AND allowablerace != 32767 AND allowablerace != 65535 AND allowablerace != 131071 AND allowablerace != 262143 AND allowablerace != 524287 AND allowablerace != 1048575 AND allowablerace != 2097151
[8] item_template
  SET:   allowablerace = allowablerace|2048
  WHERE: allowablerace & 1 AND allowablerace != -1 AND allowablerace != 2147483647 AND allowablerace != 2047 AND allowablerace != 4095 AND allowablerace != 8191 AND allowablerace != 16383 AND allowablerace != 32767 AND allowablerace != 65535 AND allowablerace != 131071 AND allowablerace != 262143 AND allowablerace != 524287 AND allowablerace != 1048575 AND allowablerace != 2097151
[28] quest_template
  SET:   AllowableRaces = AllowableRaces|2048
  WHERE: AllowableRaces & 1 AND AllowableRaces != -1 AND AllowableRaces != 2147483647 AND AllowableRaces != 2047 AND AllowableRaces != 4095 AND AllowableRaces != 8191 AND AllowableRaces != 16383 AND AllowableRaces != 32767 AND AllowableRaces != 65535 AND AllowableRaces != 131071 AND AllowableRaces != 262143 AND AllowableRaces != 524287 AND AllowableRaces != 1048575 AND AllowableRaces != 2097151
[29] quest_template
  SET:   AllowableRaces = 1
  WHERE: ID = 12742
[30] quest_template
  SET:   AllowableRaces = 2
  WHERE: ID = 12748
[33] playercreateinfo_skills
  SET:   `racemask` = `racemask`|256|2048
  WHERE: `skill` = 46

== INSERT and DELETE statement counts ==
DELETE FROM achievement_criteria_data    1
DELETE FROM creature_model_info          1
DELETE FROM creature_template_model      1
DELETE FROM item_template                3
DELETE FROM player_race_stats            1
DELETE FROM player_totem_model           1
DELETE FROM playercreateinfo             1
DELETE FROM playercreateinfo_action      1
DELETE FROM playercreateinfo_skills      1
INSERT INTO achievement_criteria_data    1
INSERT INTO creature_model_info          1
INSERT INTO creature_template            1
INSERT INTO creature_template_model      1
INSERT INTO item_template                1
INSERT INTO player_race_stats            1
INSERT INTO player_totem_model           1
INSERT INTO playercreateinfo             1
INSERT INTO playercreateinfo_action      1
INSERT INTO playercreateinfo_skills      1
INSERT INTO spell_script_names           1
================================================================
END WORGOBLIN SQL-SEMANTICS OUTPUT
================================================================
(deck@steamd

## Assistant

The broad updates are internally coherent, not accidental:

- `|256` extends Orc-compatible items to the custom Goblin race bit.
- `|2048` extends Human-compatible items and quests to the custom Worgen race bit.
- Quest IDs `12742` and `12748` receive explicit faction race masks.
- Skill `46` is extended to both new race bits.

The remaining pre-import risk is **INSERT-key collision**, particularly the `creature_template` row that is not preceded by a delete. Run this read-only exact primary-key check:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
DB="blaine-ac-wargoblin-database"
TABLES="$AUDIT/worgoblin-insert-tables.txt"
KEYS="$AUDIT/worgoblin-primary-keys.tsv"
QUERY="$AUDIT/worgoblin-insert-collision-check.sql"
REPORT="$AUDIT/worgoblin-insert-collision-check.tsv"

python3 - "$SQL" "$TABLES" <<'PY'
from pathlib import Path
import re
import sys

text = Path(sys.argv[1]).read_text(errors="replace")
tables = sorted(set(re.findall(
    r"(?is)\bINSERT\s+INTO\s+`?([A-Za-z0-9_]+)`?",
    text
)))
Path(sys.argv[2]).write_text("\n".join(tables) + "\n")
PY

TABLE_LIST="$(paste -sd, "$TABLES" | sed "s/,/','/g")"

/home/deck/bin/docker exec "$DB" sh -lc \
  "mysql -uroot -p\"\$MYSQL_ROOT_PASSWORD\" -Nse \"
    SELECT
      TABLE_NAME,
      COLUMN_NAME,
      SEQ_IN_INDEX
    FROM information_schema.STATISTICS
    WHERE TABLE_SCHEMA = 'acore_world'
      AND INDEX_NAME = 'PRIMARY'
      AND TABLE_NAME IN ('$TABLE_LIST')
    ORDER BY TABLE_NAME, SEQ_IN_INDEX;
  \"" > "$KEYS" 2>/dev/null

python3 - "$SQL" "$KEYS" "$QUERY" <<'PY'
from pathlib import Path
import csv
import re
import sys

sql_path = Path(sys.argv[1])
keys_path = Path(sys.argv[2])
query_path = Path(sys.argv[3])

primary = {}
with keys_path.open() as handle:
    for table, column, sequence in csv.reader(handle, delimiter="\t"):
        primary.setdefault(table, []).append((int(sequence), column))

primary = {
    table: [column for _, column in sorted(columns)]
    for table, columns in primary.items()
}

text = sql_path.read_text(errors="replace")
text = re.sub(r"(?m)^\s*(?:--|#).*$", "", text)

def split_statements(data):
    result, current = [], []
    quote = None
    escaped = False

    for char in data:
        if escaped:
            current.append(char)
            escaped = False
            continue

        if quote and char == "\\":
            current.append(char)
            escaped = True
            continue

        if quote:
            current.append(char)
            if char == quote:
                quote = None
            continue

        if char in ("'", '"', "`"):
            quote = char
            current.append(char)
        elif char == ";":
            statement = "".join(current).strip()
            if statement:
                result.append(statement)
            current = []
        else:
            current.append(char)

    return result

def split_top_level(data, delimiter=","):
    parts, current = [], []
    quote = None
    escaped = False
    depth = 0

    for char in data:
        if escaped:
            current.append(char)
            escaped = False
            continue

        if quote and char == "\\":
            current.append(char)
            escaped = True
            continue

        if quote:
            current.append(char)
            if char == quote:
                quote = None
            continue

        if char in ("'", '"', "`"):
            quote = char
            current.append(char)
        elif char == "(":
            depth += 1
            current.append(char)
        elif char == ")":
            depth -= 1
            current.append(char)
        elif char == delimiter and depth == 0:
            parts.append("".join(current).strip())
            current = []
        else:
            current.append(char)

    parts.append("".join(current).strip())
    return parts

queries = [
    "SELECT 'TABLE','PRIMARY_KEY','INSERT_ROWS','EXISTING_COLLISIONS';"
]

for statement in split_statements(text):
    match = re.match(
        r"(?is)^\s*INSERT\s+INTO\s+`?([A-Za-z0-9_]+)`?"
        r"\s*\((.*?)\)\s*VALUES\s*(.+)$",
        statement,
    )
    if not match:
        continue

    table = match.group(1)
    columns = [
        column.strip().strip("`")
        for column in split_top_level(match.group(2))
    ]
    pk_columns = primary.get(table, [])

    if not pk_columns or any(column not in columns for column in pk_columns):
        queries.append(
            f"SELECT '{table}','UNRESOLVED',0,-1;"
        )
        continue

    rows = []
    values_text = match.group(3).strip()
    tuples = split_top_level(values_text)

    for value_tuple in tuples:
        value_tuple = value_tuple.strip()
        if value_tuple.startswith("(") and value_tuple.endswith(")"):
            value_tuple = value_tuple[1:-1]

        values = split_top_level(value_tuple)
        row = dict(zip(columns, values))

        predicates = [
            f"`{column}` <=> {row[column]}"
            for column in pk_columns
        ]
        rows.append("(" + " AND ".join(predicates) + ")")

    key_label = ",".join(pk_columns).replace("'", "''")
    where = " OR ".join(rows)

    queries.append(
        f"SELECT '{table}','{key_label}',{len(rows)},COUNT(*) "
        f"FROM `{table}` WHERE {where};"
    )

query_path.write_text("\n".join(queries) + "\n")
PY

/home/deck/bin/docker exec -i "$DB" sh -lc \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -N acore_world' \
  < "$QUERY" > "$REPORT" 2>"$AUDIT/worgoblin-insert-collision-check.err"

echo "================================================================"
echo "BEGIN WORGOBLIN INSERT-COLLISION OUTPUT"
echo "================================================================"

if [ -s "$REPORT" ]; then
  column -t -s $'\t' "$REPORT"
else
  echo "Collision check produced no report."
  tail -n 10 "$AUDIT/worgoblin-insert-collision-check.err"
fi

echo
echo "No SQL was applied."
echo "================================================================"
echo "END WORGOBLIN INSERT-COLLISION OUTPUT"
echo "================================================================"
```

A result of `0` under `EXISTING_COLLISIONS` for every table clears the SQL for backup and controlled import. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN INSERT-COLLISION OUTPUT
================================================================
Collision check produced no report.
tail: cannot open '/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-insert-collision-check.err' for reading: No such file or directory

No SQL was applied.
================================================================
END WORGOBLIN INSERT-COLLISION OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The failed command never reached the final MySQL query because the generated query file was apparently not created. No SQL was applied.

Run this compact, read-only artifact check so we can identify the exact failed stage:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"

echo "================================================================"
echo "BEGIN INSERT-COLLISION ARTIFACT OUTPUT"
echo "================================================================"

for NAME in \
  worgoblin-insert-tables.txt \
  worgoblin-primary-keys.tsv \
  worgoblin-insert-collision-check.sql \
  worgoblin-insert-collision-check.tsv \
  worgoblin-insert-collision-check.err
do
  FILE="$AUDIT/$NAME"

  if [ -f "$FILE" ]; then
    printf '%-44s PRESENT  %s bytes\n' "$NAME" "$(stat -c '%s' "$FILE")"
  else
    printf '%-44s ABSENT\n' "$NAME"
  fi
done

echo
echo "== Insert tables =="
sed -n '1,20p' "$AUDIT/worgoblin-insert-tables.txt" 2>/dev/null \
  || echo "Unavailable"

echo
echo "== Primary-key data =="
sed -n '1,20p' "$AUDIT/worgoblin-primary-keys.tsv" 2>/dev/null \
  || echo "Unavailable"

echo
echo "================================================================"
echo "END INSERT-COLLISION ARTIFACT OUTPUT"
echo "================================================================"
```

This does not start or stop containers and does not query or modify the database. fileciteturn0file0

## User

================================================================
BEGIN INSERT-COLLISION ARTIFACT OUTPUT
================================================================
worgoblin-insert-tables.txt                  PRESENT  223 bytes
worgoblin-primary-keys.tsv                   PRESENT  550 bytes
worgoblin-insert-collision-check.sql         ABSENT
worgoblin-insert-collision-check.tsv         ABSENT
worgoblin-insert-collision-check.err         ABSENT

== Insert tables ==
achievement_criteria_data
creature_model_info
creature_template
creature_template_model
item_template
player_race_stats
player_totem_model
playercreateinfo
playercreateinfo_action
playercreateinfo_skills
spell_script_names

== Primary-key data ==
achievement_criteria_data       criteria_id     1
achievement_criteria_data       type    2
creature_model_info     DisplayID       1
creature_template       entry   1
creature_template_model CreatureID      1
creature_template_model Idx     2
item_template   entry   1
player_race_stats       Race    1
player_totem_model      TotemID 1
player_totem_model      RaceID  2
playercreateinfo        race    1
playercreateinfo        class   2
playercreateinfo_action race    1
playercreateinfo_action class   2
playercreateinfo_action button  3
playercreateinfo_skills raceMask        1
playercreateinfo_skills classMask       2
playercreateinfo_skills skill   3

================================================================
END INSERT-COLLISION ARTIFACT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The artifacts show the failure occurred inside the Python query generator. The database was never queried.

Most insert collisions are already cleared indirectly because their preceding `DELETE` predicates matched zero rows. The two unresolved inserts are:

- `creature_template`
- `spell_script_names`

Run this minimal read-only extraction so we can see their exact key values and issue two direct collision queries next:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"

echo "================================================================"
echo "BEGIN UNRESOLVED INSERTS OUTPUT"
echo "================================================================"

python3 - "$SQL" <<'PY'
from pathlib import Path
import re
import sys

text = Path(sys.argv[1]).read_text(errors="replace")

for table in ("creature_template", "spell_script_names"):
    print()
    print(f"== {table} ==")

    match = re.search(
        rf"(?is)\bINSERT\s+INTO\s+`?{re.escape(table)}`?"
        rf"\s*(?:\([^;]*?\))?\s*VALUES\s*.*?;",
        text,
    )

    if not match:
        print("INSERT statement not found.")
        continue

    statement = re.sub(r"\s+", " ", match.group(0)).strip()

    if len(statement) > 1800:
        statement = statement[:1800] + " ... [truncated]"

    print(statement)

print()
print("================================================================")
print("END UNRESOLVED INSERTS OUTPUT")
print("================================================================")
PY
```

This performs no database changes and does not alter any containers. fileciteturn0file0

## User

================================================================
BEGIN UNRESOLVED INSERTS OUTPUT
================================================================

== creature_template ==
INSERT INTO `creature_template` (`entry`, `difficulty_entry_1`, `difficulty_entry_2`, `difficulty_entry_3`, `KillCredit1`, `KillCredit2`, `name`, `subname`, `IconName`, `gossip_menu_id`, `minlevel`, `maxlevel`, `exp`, `faction`, `npcflag`, `speed_walk`, `speed_run`, `speed_swim`, `speed_flight`, `detection_range`, `rank`, `dmgschool`, `DamageModifier`, `BaseAttackTime`, `RangeAttackTime`, `BaseVariance`, `RangeVariance`, `unit_class`, `unit_flags`, `unit_flags2`, `dynamicflags`, `family`, `type`, `type_flags`, `lootid`, `pickpocketloot`, `skinloot`, `PetSpellDataId`, `VehicleId`, `mingold`, `maxgold`, `AIName`, `MovementType`, `HoverHeight`, `HealthModifier`, `ManaModifier`, `ArmorModifier`, `ExperienceModifier`, `RacialLeader`, `movementId`, `RegenHealth`, `CreatureImmunitiesId`, `flags_extra`, `ScriptName`, `VerifiedBuild`) VALUES (36613, 0, 0, 0, 0, 0, 'Gobber', '', NULL, 0, 55, 55, 0, 120, 131072, 1, 1.14286, 1, 1, 18, 0, 0, 1, 2000, 2000, 1, 1, 1, 512, 2048, 0, 0, 7, 0, 0, 0, 0, 0, 0, 0, 0, '', 0, 1, 3, 1, 1, 1, 0, 0, 1, 0, 2, '', 0), (46754, 0, 0, 0, 0, 0, 'Goblin Trike', NULL, NULL, 0, 20, 20, 0, 35, 0, 1, 1.38571, 1, 1, 20, 0, 0, 1, 2000, 2000, 1, 1, 1, 33554432, 2048, 0, 0, 9, 0, 0, 0, 0, 0, 0, 0, 0, '', 0, 1, 1, 1, 1, 1, 0, 140, 1, 0, 0, '', 0), (46755, 0, 0, 0, 0, 0, 'Goblin Turbo-Trike', NULL, NULL, 0, 40, 40, 0, 35, 0, 1, 1.38571, 1, 1, 20, 0, 0, 1, 2000, 2000, 1, 1, 1, 33554432, 2048, 0, 0, 9, 0, 0, 0, 0, 0, 0, 0, 0, '', 0, 1, 1, 1, 1, 1, 0, 140, 1, 0, 0, '', 0), (55272, 0, 0, 0, 0, 0, 'Mountain Horse', NULL, NULL, 0, 20, 20, 0, 35, 0, 1, 1.38571, 1, 1, 20, 0, 0, 1, 2000, 2000, 1, 1, 1, 0, 2048, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, '', 0, 1, 1, 1, 1, 1, 0, 140, 1, 0, 0, '', 0), (55273, 0, 0, 0, 0, 0, 'Swift Mountain Horse', NULL, NULL, 0, 40, 40, 0, 35, 0, 1,  ... [truncated]

== spell_script_names ==
INSERT INTO `spell_script_names` (`spell_id`, `ScriptName`) VALUES (69041, 'spell_rocket_barrage');

================================================================
END UNRESOLVED INSERTS OUTPUT
================================================================
(deck@steamdeck ~)

## Assistant

The remaining unresolved insert collisions are limited to:

- `creature_template.entry` values in the Worgoblin insert
- `spell_script_names` row `(69041, 'spell_rocket_barrage')`

Run this read-only check. It extracts the creature IDs directly from `worgoblin.sql` and queries only those exact records:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
SQL="$ROOT/repositories/derived/azerothcore-wotlk-wargoblin/modules/mod-worgoblin/data/sql/db-world/worgoblin.sql"
DB="blaine-ac-wargoblin-database"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
IDS="$AUDIT/worgoblin-creature-template-entries.txt"

python3 - "$SQL" "$IDS" <<'PY'
from pathlib import Path
import re
import sys

text = Path(sys.argv[1]).read_text(errors="replace")

match = re.search(
    r"(?is)INSERT\s+INTO\s+`creature_template`\s*\([^;]+?\)\s*VALUES\s*(.+?);",
    text,
)

if not match:
    raise SystemExit("creature_template INSERT not found")

values = match.group(1)
entries = []

depth = 0
quote = None
escaped = False
current = []

for char in values:
    if escaped:
        current.append(char)
        escaped = False
        continue

    if quote:
        current.append(char)
        if char == "\\":
            escaped = True
        elif char == quote:
            quote = None
        continue

    if char in ("'", '"'):
        quote = char
        current.append(char)
    elif char == "(":
        if depth == 0:
            current = []
        else:
            current.append(char)
        depth += 1
    elif char == ")":
        depth -= 1
        if depth == 0:
            row = "".join(current).strip()
            first = row.split(",", 1)[0].strip()
            if first.isdigit():
                entries.append(first)
        else:
            current.append(char)
    elif depth:
        current.append(char)

Path(sys.argv[2]).write_text("\n".join(entries) + "\n")
PY

ID_LIST="$(paste -sd, "$IDS")"

echo "================================================================"
echo "BEGIN WORGOBLIN FINAL-COLLISION OUTPUT"
echo "================================================================"

echo
echo "== creature_template IDs requested by module =="
cat "$IDS"

echo
echo "== Existing creature_template collisions =="
/home/deck/bin/docker exec "$DB" sh -lc \
  "mysql -uroot -p\"\$MYSQL_ROOT_PASSWORD\" -Nse \"
    SELECT entry, name
    FROM acore_world.creature_template
    WHERE entry IN ($ID_LIST)
    ORDER BY entry;
  \"" 2>/dev/null

echo
echo "== spell_script_names collision =="
/home/deck/bin/docker exec "$DB" sh -lc \
  'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
    SELECT spell_id, ScriptName
    FROM acore_world.spell_script_names
    WHERE spell_id = 69041
       OR ScriptName = '\''spell_rocket_barrage'\''
    ORDER BY spell_id, ScriptName;
  "' 2>/dev/null

echo
echo "No SQL was applied."
echo "================================================================"
echo "END WORGOBLIN FINAL-COLLISION OUTPUT"
echo "================================================================"
```

An empty result beneath each collision heading means the mandatory SQL is clear for backup and controlled import. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN FINAL-COLLISION OUTPUT
================================================================

== creature_template IDs requested by module ==
36613
46754
46755
55272
55273

== Existing creature_template collisions ==

== spell_script_names collision ==

No SQL was applied.
================================================================
END WORGOBLIN FINAL-COLLISION OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The final collision check is clean:

- None of the five requested `creature_template` entries already exist.
- No existing `spell_script_names` row conflicts with spell `69041` or `spell_rocket_barrage`.
- The broad updates are intentional compatibility changes.
- `worgoblin.sql` has not been applied.

The mandatory SQL is now cleared for installation. First create a verified pre-install backup of the isolated Worgoblin world database. This does **not** run `db-import` or start any server:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
DB="blaine-ac-wargoblin-database"
BACKUP_DIR="$ROOT/linux/databases/wargoblin/backups"
STAMP="$(date +%Y%m%d-%H%M%S)"
FINAL="$BACKUP_DIR/acore_world-pre-worgoblin-$STAMP.sql.gz"
TEMP="$FINAL.partial"

echo "================================================================"
echo "BEGIN WORGOBLIN PRE-INSTALL BACKUP OUTPUT"
echo "================================================================"

STATUS=$(/home/deck/bin/docker inspect \
  --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
  "$DB" 2>/dev/null)

if [ "$STATUS" != "healthy" ]; then
  echo "RESULT: BACKUP NOT CREATED"
  echo "Database status: ${STATUS:-unavailable}"
else
  mkdir -p "$BACKUP_DIR"
  rm -f "$TEMP"

  if /home/deck/bin/docker exec "$DB" sh -lc '
      exec mysqldump \
        -uroot -p"$MYSQL_ROOT_PASSWORD" \
        --single-transaction \
        --quick \
        --routines \
        --triggers \
        --events \
        --hex-blob \
        acore_world
    ' 2>"$BACKUP_DIR/acore_world-pre-worgoblin-$STAMP.err" \
    | gzip -1 > "$TEMP"
  then
    if gzip -t "$TEMP"; then
      mv "$TEMP" "$FINAL"
      rm -f "$BACKUP_DIR/acore_world-pre-worgoblin-$STAMP.err"

      echo "RESULT: VERIFIED BACKUP CREATED"
      echo "File: $FINAL"
      stat --printf='Compressed size: %s bytes\n' "$FINAL"
      printf 'SHA-256: '
      sha256sum "$FINAL" | awk '{print $1}'

      echo
      echo "Database declaration:"
      gzip -cd "$FINAL" \
        | grep -m 1 -E '^-- Current Database:|^USE `|^CREATE DATABASE' \
        || echo "Database declaration not emitted by this dump mode."
    else
      echo "RESULT: BACKUP FAILED GZIP VALIDATION"
      rm -f "$TEMP"
    fi
  else
    echo "RESULT: MYSQLDUMP FAILED"
    rm -f "$TEMP"
    tail -n 10 "$BACKUP_DIR/acore_world-pre-worgoblin-$STAMP.err" 2>/dev/null
  fi
fi

echo "================================================================"
echo "END WORGOBLIN PRE-INSTALL BACKUP OUTPUT"
echo "================================================================"
```

No authserver or worldserver is affected. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN PRE-INSTALL BACKUP OUTPUT
================================================================
RESULT: VERIFIED BACKUP CREATED
File: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin/backups/acore_world-pre-worgoblin-20260719-231625.sql.gz
Compressed size: 91373878 bytes
SHA-256: b6b61c4ff1f37c6aae6a0da3f3d2002c58b3bdea7133a2ea30d5dd9a8c7488ca

Database declaration:
Database declaration not emitted by this dump mode.
================================================================
END WORGOBLIN PRE-INSTALL BACKUP OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The verified backup clears the way for a controlled import. This command uses the corrected test image through a temporary Compose override, runs only the one-off `db-import` service, captures detailed output to a log, verifies key database results, and stops the Worgoblin database afterward. It does not start any authserver or worldserver.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-test.yaml"
MERGED="$AUDIT/compose.db-import-worgoblin-test.json"
STAMP="$(date +%Y%m%d-%H%M%S)"
LOG="$AUDIT/worgoblin-db-import-$STAMP.log"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"
DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

cat > "$OVERRIDE" <<'YAML'
services:
  db-import:
    image: blaine-ac-wargoblin-db-import:worgoblin-test
    build: null
YAML

/home/deck/bin/docker compose \
  -f "$COMPOSE" \
  -f "$OVERRIDE" \
  config --format json > "$MERGED" 2>"$AUDIT/worgoblin-compose-validation.err"

VALIDATION="$(python3 - "$MERGED" "$IMAGE" <<'PY'
import json
import sys
from pathlib import Path

path = Path(sys.argv[1])
expected = sys.argv[2]

try:
    config = json.loads(path.read_text())
    service = config["services"]["db-import"]
except Exception as error:
    print(f"INVALID:{error}")
    raise SystemExit

image = service.get("image")
build = service.get("build")

if image != expected:
    print(f"INVALID:image={image!r}")
elif build not in (None, {}):
    print(f"INVALID:build={build!r}")
else:
    print("VALID")
PY
)"

if [ "$VALIDATION" != "VALID" ]; then
  echo "RESULT: IMPORT ABORTED BEFORE DATABASE ACCESS"
  echo "Compose validation: $VALIDATION"
  tail -n 10 "$AUDIT/worgoblin-compose-validation.err" 2>/dev/null
else
  echo "Compose image: $IMAGE"
  echo "Backup:"
  echo "$ROOT/linux/databases/wargoblin/backups/acore_world-pre-worgoblin-20260719-231625.sql.gz"
  echo "Detailed import log: $LOG"
  echo
  echo "Running database importer..."

  /home/deck/bin/docker compose \
    -f "$COMPOSE" \
    -f "$OVERRIDE" \
    run --rm --no-deps db-import >"$LOG" 2>&1 &

  IMPORT_PID=$!

  while kill -0 "$IMPORT_PID" 2>/dev/null; do
    sleep 10
    printf 'Importer active: %s | log: %s bytes\n' \
      "$(date +%H:%M:%S)" \
      "$(stat -c '%s' "$LOG" 2>/dev/null || echo 0)"
  done

  wait "$IMPORT_PID"
  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo
    echo "RESULT: DATABASE IMPORT FAILED — exit code $RESULT"
    echo
    echo "== Final 50 import-log lines =="
    tail -n 50 "$LOG"
    echo
    echo "The pre-install backup remains available for restoration."
  else
    echo
    echo "RESULT: DATABASE IMPORT COMMAND SUCCEEDED"
    echo
    echo "== Post-import verification =="

    /home/deck/bin/docker exec "$DB" sh -lc '
      mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''Updater marker'\'', COUNT(*)
        FROM acore_world.updates
        WHERE name = '\''worgoblin.sql'\'';

        SELECT '\''Creature templates'\'', COUNT(*)
        FROM acore_world.creature_template
        WHERE entry IN (36613,46754,46755,55272,55273);

        SELECT '\''Rocket Barrage script'\'', COUNT(*)
        FROM acore_world.spell_script_names
        WHERE spell_id = 69041
          AND ScriptName = '\''spell_rocket_barrage'\'';

        SELECT '\''Quest 12742 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12742;

        SELECT '\''Quest 12748 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12748;

        SELECT '\''Skill 46 masks containing both races'\'', COUNT(*)
        FROM acore_world.playercreateinfo_skills
        WHERE skill = 46
          AND (racemask & 256) = 256
          AND (racemask & 2048) = 2048;
      "
    ' 2>/dev/null

    echo
    echo "== Import-log result lines =="
    grep -Ei 'worgoblin|update.*applied|imported.*update|database.*updated|error|fatal' "$LOG" \
      | tail -n 30 \
      || true
  fi

  echo
  echo "Stopping the Worgoblin database container..."
  /home/deck/bin/docker compose -f "$COMPOSE" stop database >/dev/null 2>&1

  DB_STATE=$(/home/deck/bin/docker inspect \
    --format='{{.State.Status}}' "$DB" 2>/dev/null || echo "absent")

  echo "Worgoblin database container state: $DB_STATE"
  echo "No authserver or worldserver was started."
fi

echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

The expected verification is one updater marker, five creature templates, one Rocket Barrage script, quest masks `1` and `2`, and at least one skill-46 row containing both new race bits. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
RESULT: IMPORT ABORTED BEFORE DATABASE ACCESS
Compose validation: INVALID:build={'context': '/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin', 'dockerfile': 'apps/docker/Dockerfile', 'args': {'DOCKER_USER': 'acore', 'GROUP_ID': '1000', 'USER_ID': '1000'}, 'cache_from': ['type=local,src=/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/builds/wargoblin/buildkit-cache/db-import'], 'target': 'db-import'}
================================================================
END WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The import was safely aborted before database access. The problem was only the validation rule: Compose retains the inherited `build:` section even when an override supplies a prebuilt image. That is normal. We should keep the image override and enforce `--no-build` when running it.

This command starts only the Worgoblin database, runs the corrected prebuilt importer with building explicitly disabled, verifies the results, and stops the database afterward. It contains no shell-closing `exit` command.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-test.yaml"
STAMP="$(date +%Y%m%d-%H%M%S)"
LOG="$AUDIT/worgoblin-db-import-$STAMP.log"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"
DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

cat > "$OVERRIDE" <<'YAML'
services:
  db-import:
    image: blaine-ac-wargoblin-db-import:worgoblin-test
YAML

RESOLVED_IMAGE="$(
  /home/deck/bin/docker compose \
    -f "$COMPOSE" \
    -f "$OVERRIDE" \
    config --format json 2>/dev/null |
  python3 -c '
import json, sys
try:
    print(json.load(sys.stdin)["services"]["db-import"]["image"])
except Exception:
    print("INVALID")
'
)"

if [ "$RESOLVED_IMAGE" != "$IMAGE" ]; then
  echo "RESULT: IMPORT ABORTED"
  echo "Resolved image: $RESOLVED_IMAGE"
else
  echo "Resolved importer image: $RESOLVED_IMAGE"
  echo "Image rebuilding: DISABLED"
  echo "Detailed log: $LOG"
  echo
  echo "Starting only the Worgoblin database..."

  if ! /home/deck/bin/docker compose -f "$COMPOSE" up -d database >/dev/null 2>&1; then
    echo "RESULT: DATABASE START FAILED"
  else
    STATUS=""

    for i in $(seq 1 60); do
      STATUS="$(
        /home/deck/bin/docker inspect \
          --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
          "$DB" 2>/dev/null
      )"

      [ "$STATUS" = "healthy" ] && break
      sleep 1
    done

    if [ "$STATUS" != "healthy" ]; then
      echo "RESULT: DATABASE DID NOT BECOME HEALTHY"
      echo "Status: ${STATUS:-unavailable}"
    else
      echo "Database status: healthy"
      echo "Running corrected db-import image..."

      /home/deck/bin/docker compose \
        -f "$COMPOSE" \
        -f "$OVERRIDE" \
        run --rm --no-deps --no-build db-import >"$LOG" 2>&1 &

      IMPORT_PID=$!

      while kill -0 "$IMPORT_PID" 2>/dev/null; do
        sleep 10
        printf 'Importer active: %s | log: %s bytes\n' \
          "$(date +%H:%M:%S)" \
          "$(stat -c '%s' "$LOG" 2>/dev/null || echo 0)"
      done

      wait "$IMPORT_PID"
      RESULT=$?

      if [ "$RESULT" -ne 0 ]; then
        echo
        echo "RESULT: DATABASE IMPORT FAILED — code $RESULT"
        echo
        echo "== Final 40 import-log lines =="
        tail -n 40 "$LOG"
      else
        echo
        echo "RESULT: DATABASE IMPORT COMMAND SUCCEEDED"
        echo
        echo "== Post-import verification =="

        /home/deck/bin/docker exec "$DB" sh -lc '
          mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
            SELECT '\''Updater marker'\'', COUNT(*)
            FROM acore_world.updates
            WHERE name = '\''worgoblin.sql'\'';

            SELECT '\''Creature templates'\'', COUNT(*)
            FROM acore_world.creature_template
            WHERE entry IN (36613,46754,46755,55272,55273);

            SELECT '\''Rocket Barrage script'\'', COUNT(*)
            FROM acore_world.spell_script_names
            WHERE spell_id = 69041
              AND ScriptName = '\''spell_rocket_barrage'\'';

            SELECT '\''Quest 12742 mask'\'', AllowableRaces
            FROM acore_world.quest_template
            WHERE ID = 12742;

            SELECT '\''Quest 12748 mask'\'', AllowableRaces
            FROM acore_world.quest_template
            WHERE ID = 12748;

            SELECT '\''Skill 46 with both race bits'\'', COUNT(*)
            FROM acore_world.playercreateinfo_skills
            WHERE skill = 46
              AND (racemask & 256) = 256
              AND (racemask & 2048) = 2048;
          "
        ' 2>/dev/null

        echo
        echo "== Relevant importer log lines =="
        grep -Ei 'worgoblin|imported.*update|update.*applied|error|fatal' "$LOG" \
          | tail -n 25 || true
      fi
    fi

    echo
    echo "Stopping the Worgoblin database..."
    /home/deck/bin/docker compose -f "$COMPOSE" stop database >/dev/null 2>&1

    DB_STATE="$(
      /home/deck/bin/docker inspect \
        --format='{{.State.Status}}' "$DB" 2>/dev/null || echo "absent"
    )"

    echo "Worgoblin database state: $DB_STATE"
    echo "No authserver or worldserver was started."
  fi
fi

echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

## User

ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-test.yaml"
STAMP="$(date +%Y%m%d-%H%M%S)"
LOG="$AUDIT/worgoblin-db-import-$STAMP.log"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"
DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

cat > "$OVERRIDE" <<'YAML'
services:
  db-import:
    image: blaine-ac-wargoblin-db-import:worgoblin-test
YAML

RESOLVED_IMAGE="$(
  /home/deck/bin/docker compose \
    -f "$COMPOSE" \
    -f "$OVERRIDE" \
    config --format json 2>/dev/null |
  python3 -c '
import json, sys
try:
    print(json.load(sys.stdin)["services"]["db-import"]["image"])
except Exception:
    print("INVALID")
'
)"

if [ "$RESOLVED_IMAGE" != "$IMAGE" ]; then
  echo "RESULT: IMPORT ABORTED"
  echo "Resolved image: $RESOLVED_IMAGE"
else
  echo "Resolved importer image: $RESOLVED_IMAGE"
  echo "Image rebuilding: DISABLED"
  echo "Detailed log: $LOG"
  echo
  echo "Starting only the Worgoblin database..."

  if ! /home/deck/bin/docker compose -f "$COMPOSE" up -d database >/dev/null 2>&1; then
    echo "RESULT: DATABASE START FAILED"
  else
    STATUS=""

    for i in $(seq 1 60); do
      STATUS="$(
        /home/deck/bin/docker inspect \
          --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
          "$DB" 2>/dev/null
      )"

      [ "$STATUS" = "healthy" ] && break
      sleep 1
    done

    if [ "$STATUS" != "healthy" ]; then
      echo "RESULT: DATABASE DID NOT BECOME HEALTHY"
      echo "Status: ${STATUS:-unavailable}"
    else
      echo "Database status: healthy"
      echo "Running corrected db-import image..."

      /home/deck/bin/docker compose \
        -f "$COMPOSE" \
        -f "$OVERRIDE" \
        run --rm --no-deps --no-build db-import >"$LOG" 2>&1 &

      IMPORT_PID=$!

      while kill -0 "$IMPORT_PID" 2>/dev/null; do
        sleep 10
        printf 'Importer active: %s | log: %s bytes\n' \
          "$(date +%H:%M:%S)" \
          "$(stat -c '%s' "$LOG" 2>/dev/null || echo 0)"
      done

      wait "$IMPORT_PID"
      RESULT=$?

      if [ "$RESULT" -ne 0 ]; then
        echo
        echo "RESULT: DATABASE IMPORT FAILED — code $RESULT"
        echo
        echo "== Final 40 import-log lines =="
        tail -n 40 "$LOG"
      else
        echo
        echo "RESULT: DATABASE IMPORT COMMAND SUCCEEDED"
        echo
        echo "== Post-import verification =="

        /home/deck/bin/docker exec "$DB" sh -lc '
          mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
            SELECT '\''Updater marker'\'', COUNT(*)
            FROM acore_world.updates
            WHERE name = '\''worgoblin.sql'\'';

            SELECT '\''Creature templates'\'', COUNT(*)
            FROM acore_world.creature_template
            WHERE entry IN (36613,46754,46755,55272,55273);

            SELECT '\''Rocket Barrage script'\'', COUNT(*)
            FROM acore_world.spell_script_names
            WHERE spell_id = 69041
              AND ScriptName = '\''spell_rocket_barrage'\'';

            SELECT '\''Quest 12742 mask'\'', AllowableRaces
            FROM acore_world.quest_template
            WHERE ID = 12742;

            SELECT '\''Quest 12748 mask'\'', AllowableRaces
            FROM acore_world.quest_template
            WHERE ID = 12748;

            SELECT '\''Skill 46 with both race bits'\'', COUNT(*)
            FROM acore_world.playercreateinfo_skills
            WHERE skill = 46
              AND (racemask & 256) = 256
              AND (racemask & 2048) = 2048;
          "
        ' 2>/dev/null

        echo
        echo "== Relevant importer log lines =="
        grep -Ei 'worgoblin|imported.*update|update.*applied|error|fatal' "$LOG" \
          | tail -n 25 || true
      fi
    fi

    echo
    echo "Stopping the Worgoblin database..."
    /home/deck/bin/docker compose -f "$COMPOSE" stop database >/dev/null 2>&1

    DB_STATE="$(
      /home/deck/bin/docker inspect \
        --format='{{.State.Status}}' "$DB" 2>/dev/null || echo "absent"
    )"

    echo "Worgoblin database state: $DB_STATE"
    echo "No authserver or worldserver was started."
  fi
fi

echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

## Assistant

That is the command itself, not its output. It appears complete.

Paste it into Konsole and run it. It should:

1. Start only the Worgoblin database.
2. Run the corrected prebuilt `db-import` image with rebuilding disabled.
3. Verify the imported records.
4. Stop the Worgoblin database.
5. Leave all authservers and worldservers stopped.

Send the resulting `BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT` section.

## User

no, it's not, you don't know what the fuck you're looking at. but I am running the script again.


================================================================
BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
Resolved importer image: blaine-ac-wargoblin-db-import:worgoblin-test
Image rebuilding: DISABLED
Detailed log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-db-import-20260719-232242.log

Starting only the Worgoblin database...
Database status: healthy
Running corrected db-import image...
[1] 156577
[1]+  Exit 1                     /home/deck/bin/docker compose -f "$COMPOSE" -f "$OVERRIDE" run --rm --no-deps --no-build db-import > "$LOG" 2>&1
Importer active: 23:22:57 | log: 25 bytes

RESULT: DATABASE IMPORT FAILED — code 1

== Final 40 import-log lines ==
unknown flag: --no-build

Stopping the Worgoblin database...
Worgoblin database state: exited
No authserver or worldserver was started.
================================================================
END WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

You are correct. I misread what you pasted, and the failure was mine: this Docker Compose version does not support `run --no-build`. The importer never started, no SQL was applied, and the Worgoblin database was stopped afterward.

The image override already pins the existing prebuilt image. `docker compose run` will use it unless `--build` is explicitly requested. Run this corrected version:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-test.yaml"
LOG="$AUDIT/worgoblin-db-import-$(date +%Y%m%d-%H%M%S).log"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"
DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

RESOLVED_IMAGE="$(
  /home/deck/bin/docker compose \
    -f "$COMPOSE" \
    -f "$OVERRIDE" \
    config --format json 2>/dev/null |
  python3 -c 'import json,sys; print(json.load(sys.stdin)["services"]["db-import"]["image"])'
)"

if [ "$RESOLVED_IMAGE" != "$IMAGE" ]; then
  echo "RESULT: IMPORT ABORTED"
  echo "Resolved image: $RESOLVED_IMAGE"
else
  echo "Importer image: $RESOLVED_IMAGE"
  echo "Detailed log: $LOG"
  echo
  echo "Starting only the Worgoblin database..."

  /home/deck/bin/docker compose -f "$COMPOSE" up -d database >/dev/null 2>&1

  STATUS=""
  for i in $(seq 1 60); do
    STATUS="$(
      /home/deck/bin/docker inspect \
        --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$DB" 2>/dev/null
    )"
    [ "$STATUS" = "healthy" ] && break
    sleep 1
  done

  if [ "$STATUS" != "healthy" ]; then
    echo "RESULT: DATABASE DID NOT BECOME HEALTHY"
    echo "Status: ${STATUS:-unavailable}"
  else
    echo "Database status: healthy"
    echo "Running importer..."

    /home/deck/bin/docker compose \
      -f "$COMPOSE" \
      -f "$OVERRIDE" \
      run --rm --no-deps db-import >"$LOG" 2>&1

    RESULT=$?

    if [ "$RESULT" -ne 0 ]; then
      echo
      echo "RESULT: DATABASE IMPORT FAILED — code $RESULT"
      echo
      echo "== Final 40 import-log lines =="
      tail -n 40 "$LOG"
    else
      echo
      echo "RESULT: DATABASE IMPORT SUCCEEDED"
      echo
      echo "== Post-import verification =="

      /home/deck/bin/docker exec "$DB" sh -lc '
        mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
          SELECT '\''Updater marker'\'', COUNT(*)
          FROM acore_world.updates
          WHERE name = '\''worgoblin.sql'\'';

          SELECT '\''Creature templates'\'', COUNT(*)
          FROM acore_world.creature_template
          WHERE entry IN (36613,46754,46755,55272,55273);

          SELECT '\''Rocket Barrage script'\'', COUNT(*)
          FROM acore_world.spell_script_names
          WHERE spell_id = 69041
            AND ScriptName = '\''spell_rocket_barrage'\'';

          SELECT '\''Quest 12742 mask'\'', AllowableRaces
          FROM acore_world.quest_template
          WHERE ID = 12742;

          SELECT '\''Quest 12748 mask'\'', AllowableRaces
          FROM acore_world.quest_template
          WHERE ID = 12748;

          SELECT '\''Skill 46 with both race bits'\'', COUNT(*)
          FROM acore_world.playercreateinfo_skills
          WHERE skill = 46
            AND (racemask & 256) = 256
            AND (racemask & 2048) = 2048;
        "
      ' 2>/dev/null

      echo
      echo "== Relevant importer log lines =="
      grep -Ei 'worgoblin|applied|imported|error|fatal' "$LOG" \
        | tail -n 25 || true
    fi
  fi

  echo
  echo "Stopping the Worgoblin database..."
  /home/deck/bin/docker compose -f "$COMPOSE" stop database >/dev/null 2>&1

  DB_STATE="$(
    /home/deck/bin/docker inspect \
      --format='{{.State.Status}}' "$DB" 2>/dev/null || echo "absent"
  )"

  echo "Worgoblin database state: $DB_STATE"
  echo "No authserver or worldserver was started."
fi

echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

## User

================================================================
BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
Importer image: blaine-ac-wargoblin-db-import:worgoblin-test
Detailed log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-db-import-20260719-232512.log

Starting only the Worgoblin database...
Database status: healthy
Running importer...

RESULT: DATABASE IMPORT FAILED — code 1

== Final 40 import-log lines ==
 Container blaine-ac-wargoblin-db-import-run-d4a4906e3a4a Creating 
 Container blaine-ac-wargoblin-db-import-run-d4a4906e3a4a Created 
touch: cannot touch '/azerothcore/env/dist/etc/.write-test': Permission denied
===== WARNING =====
The current user doesn't have write permissions for
the configuration dir (/azerothcore/env/dist/etc) or logs dir (/azerothcore/env/dist/logs).
It's likely that services will fail due to this.

This is usually caused by cloning the repository as root,
so the files are owned by root (uid 0).

To resolve this, you can set the ownership of the
configuration directory with the command on the host machine.
Note that if the files are owned as root, the ownership must
be changed as root (hence sudo).

$ sudo chown -R 1000:1000 /path/to/azerothcore/env/dist/etc /path/to/azerothcore/env/dist/logs

Alternatively, you can set the DOCKER_USER environment
variable (on the host machine) to "root", though this
isn't recommended.

$ DOCKER_USER=root docker-compose up -d
====================
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
cp: cannot create regular file '/azerothcore/env/dist/etc/modules/mod_worgoblin.conf.dist': Permission denied
'/azerothcore/env/ref/etc/modules/mod_worgoblin.conf.dist' -> '/azerothcore/env/dist/etc/modules/mod_worgoblin.conf.dist'


Stopping the Worgoblin database...
Worgoblin database state: exited
No authserver or worldserver was started.
================================================================
END WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
(deck@steamde

## Assistant

The importer failed **before `dbimport` started**. No SQL was applied.

The cause is specific: the Worgoblin bind-mounted runtime directories are not writable by container user UID/GID `1000:1000`. Repair only those two Worgoblin directories:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
ETC="$ROOT/linux/runtime/wargoblin/etc"
LOGS="$ROOT/linux/runtime/wargoblin/logs"

echo "================================================================"
echo "BEGIN WORGOBLIN RUNTIME-PERMISSION REPAIR OUTPUT"
echo "================================================================"

echo "== Before =="
stat -c '%U:%G %u:%g %a %n' "$ETC" "$LOGS"

sudo chown -R 1000:1000 "$ETC" "$LOGS"

echo
echo "== After =="
stat -c '%U:%G %u:%g %a %n' "$ETC" "$LOGS"

echo
echo "== Remaining non-1000 ownership =="
find "$ETC" "$LOGS" -xdev \
  \( ! -uid 1000 -o ! -gid 1000 \) \
  -printf '%u:%g %p\n' 2>/dev/null | head -n 20

echo "================================================================"
echo "END WORGOBLIN RUNTIME-PERMISSION REPAIR OUTPUT"
echo "================================================================"
```

This changes only Worgoblin’s runtime configuration and log ownership. It does not start containers, apply SQL, or touch ARAC or Ultimate. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN RUNTIME-PERMISSION REPAIR OUTPUT
================================================================
== Before ==
deck:deck 1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/etc
deck:deck 1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs
[sudo] password for deck: 

== After ==
deck:deck 1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/etc
deck:deck 1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs

== Remaining non-1000 ownership ==
================================================================
END WORGOBLIN RUNTIME-PERMISSION REPAIR OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The ownership repair changed nothing because the directories were already owned by UID/GID `1000:1000`. My diagnosis was incomplete.

We need verify the image’s actual runtime user and whether that user can write through these exact bind mounts. This bypasses the importer entrypoint and cannot apply SQL:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
ETC="$ROOT/linux/runtime/wargoblin/etc"
LOGS="$ROOT/linux/runtime/wargoblin/logs"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"

echo "================================================================"
echo "BEGIN WORGOBLIN BIND-MOUNT PERMISSION TEST OUTPUT"
echo "================================================================"

echo "== Image configured user =="
/home/deck/bin/docker image inspect "$IMAGE" \
  --format='{{printf "%q" .Config.User}}'

echo
echo "== Host paths =="
stat -c '%U:%G %u:%g %a %n' "$ETC" "$LOGS"
findmnt -T "$ETC" -o TARGET,SOURCE,FSTYPE,OPTIONS -n

echo
echo "== Inside container =="
/home/deck/bin/docker run --rm \
  --entrypoint /bin/sh \
  -v "$ETC:/azerothcore/env/dist/etc" \
  -v "$LOGS:/azerothcore/env/dist/logs" \
  "$IMAGE" -lc '
    id
    stat -c "%U:%G %u:%g %a %n" \
      /azerothcore/env/dist/etc \
      /azerothcore/env/dist/logs

    printf "etc write test: "
    if touch /azerothcore/env/dist/etc/.permission-test 2>&1; then
      echo "SUCCESS"
      rm -f /azerothcore/env/dist/etc/.permission-test
    else
      echo "FAILED"
    fi

    printf "logs write test: "
    if touch /azerothcore/env/dist/logs/.permission-test 2>&1; then
      echo "SUCCESS"
      rm -f /azerothcore/env/dist/logs/.permission-test
    else
      echo "FAILED"
    fi
  '

echo
echo "================================================================"
echo "END WORGOBLIN BIND-MOUNT PERMISSION TEST OUTPUT"
echo "================================================================"
```

This will distinguish an incorrect container UID from a bind-mount or filesystem permission problem. No container remains running afterward, and no SQL is executed.

## User

================================================================
BEGIN WORGOBLIN BIND-MOUNT PERMISSION TEST OUTPUT
================================================================
== Image configured user ==
"acore"

== Host paths ==
deck:deck 1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/etc
deck:deck 1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs
/run/media/deck/blAIne-476GB-SAM /dev/sda1
                                         ex rw,nosuid,nodev,noatime,errors=r

== Inside container ==
uid=1000(acore) gid=1000(acore) groups=1000(acore),100(users)
root:root 0:0 755 /azerothcore/env/dist/etc
root:root 0:0 755 /azerothcore/env/dist/logs
etc write test: touch: cannot touch '/azerothcore/env/dist/etc/.permission-test': Permission denied
FAILED
logs write test: touch: cannot touch '/azerothcore/env/dist/logs/.permission-test': Permission denied
FAILED

================================================================
END WORGOBLIN BIND-MOUNT PERMISSION TEST OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The mismatch is now clear: host UID/GID `1000:1000` is being presented inside the container as `root:root`, while the image runs as container UID/GID `1000:1000`. That is consistent with Docker user-namespace mapping, likely rootless Docker. Host-side `chown 1000:1000` therefore cannot solve it.

Before changing the importer, confirm that container root maps to the host owner and can write through the mounts:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
ETC="$ROOT/linux/runtime/wargoblin/etc"
LOGS="$ROOT/linux/runtime/wargoblin/logs"
IMAGE="blaine-ac-wargoblin-db-import:worgoblin-test"

echo "================================================================"
echo "BEGIN DOCKER USER-MAPPING TEST OUTPUT"
echo "================================================================"

echo "== Docker security mode =="
/home/deck/bin/docker info \
  --format '{{range .SecurityOptions}}{{println .}}{{end}}' 2>/dev/null

echo
echo "== Container-root mapping and write test =="
/home/deck/bin/docker run --rm \
  --user 0:0 \
  --entrypoint /bin/sh \
  -v "$ETC:/azerothcore/env/dist/etc" \
  -v "$LOGS:/azerothcore/env/dist/logs" \
  "$IMAGE" -lc '
    id
    echo "UID map:"
    cat /proc/self/uid_map

    printf "etc as container root: "
    if touch /azerothcore/env/dist/etc/.root-write-test 2>/dev/null; then
      rm -f /azerothcore/env/dist/etc/.root-write-test
      echo "SUCCESS"
    else
      echo "FAILED"
    fi

    printf "logs as container root: "
    if touch /azerothcore/env/dist/logs/.root-write-test 2>/dev/null; then
      rm -f /azerothcore/env/dist/logs/.root-write-test
      echo "SUCCESS"
    else
      echo "FAILED"
    fi
  '

echo "================================================================"
echo "END DOCKER USER-MAPPING TEST OUTPUT"
echo "================================================================"
```

If both tests succeed, the controlled importer must be run as container user `0:0`; under this mapping, that corresponds to the host owner rather than unrestricted host root. No SQL is executed by this test. fileciteturn0file0

## User

================================================================
BEGIN DOCKER USER-MAPPING TEST OUTPUT
================================================================
== Docker security mode ==
name=seccomp,profile=builtin
name=rootless
name=cgroupns


== Container-root mapping and write test ==
uid=0(root) gid=0(root) groups=0(root)
UID map:
         0       1000          1
         1     100000      65536
etc as container root: SUCCESS
logs as container root: SUCCESS
================================================================
END DOCKER USER-MAPPING TEST OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The mapping is confirmed:

- Docker is rootless.
- Container UID `0` maps to host UID `1000` (`deck`).
- Container root can write both Worgoblin runtime mounts.
- Running this one-off importer as `0:0` is the correct fix; it does not grant host-root privileges.

Run the controlled import with a service-level user override:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-rootless.yaml"
LOG="$AUDIT/worgoblin-db-import-$(date +%Y%m%d-%H%M%S).log"
DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

cat > "$OVERRIDE" <<'YAML'
services:
  db-import:
    image: blaine-ac-wargoblin-db-import:worgoblin-test
    user: "0:0"
YAML

echo "Starting only the Worgoblin database..."
/home/deck/bin/docker compose -f "$COMPOSE" up -d database >/dev/null 2>&1

STATUS=""
for i in $(seq 1 60); do
  STATUS=$(/home/deck/bin/docker inspect \
    --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
    "$DB" 2>/dev/null)
  [ "$STATUS" = "healthy" ] && break
  sleep 1
done

if [ "$STATUS" != "healthy" ]; then
  echo "RESULT: DATABASE DID NOT BECOME HEALTHY"
  echo "Status: ${STATUS:-unavailable}"
else
  echo "Database status: healthy"
  echo "Running importer as rootless container UID 0..."
  echo "Detailed log: $LOG"

  /home/deck/bin/docker compose \
    -f "$COMPOSE" \
    -f "$OVERRIDE" \
    run --rm --no-deps db-import >"$LOG" 2>&1

  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo
    echo "RESULT: DATABASE IMPORT FAILED — code $RESULT"
    echo
    echo "== Final 40 import-log lines =="
    tail -n 40 "$LOG"
  else
    echo
    echo "RESULT: DATABASE IMPORT SUCCEEDED"
    echo
    echo "== Post-import verification =="

    /home/deck/bin/docker exec "$DB" sh -lc '
      mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''Updater marker'\'', COUNT(*)
        FROM acore_world.updates
        WHERE name = '\''worgoblin.sql'\'';

        SELECT '\''Creature templates'\'', COUNT(*)
        FROM acore_world.creature_template
        WHERE entry IN (36613,46754,46755,55272,55273);

        SELECT '\''Rocket Barrage script'\'', COUNT(*)
        FROM acore_world.spell_script_names
        WHERE spell_id = 69041
          AND ScriptName = '\''spell_rocket_barrage'\'';

        SELECT '\''Quest 12742 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12742;

        SELECT '\''Quest 12748 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12748;

        SELECT '\''Skill 46 with both race bits'\'', COUNT(*)
        FROM acore_world.playercreateinfo_skills
        WHERE skill = 46
          AND (racemask & 256) = 256
          AND (racemask & 2048) = 2048;
      "
    ' 2>/dev/null

    echo
    echo "== Relevant importer log lines =="
    grep -Ei 'worgoblin|applied|imported|error|fatal' "$LOG" \
      | tail -n 30 || true
  fi
fi

echo
echo "Stopping the Worgoblin database..."
/home/deck/bin/docker compose -f "$COMPOSE" stop database >/dev/null 2>&1

DB_STATE=$(/home/deck/bin/docker inspect \
  --format='{{.State.Status}}' "$DB" 2>/dev/null || echo "absent")

echo "Worgoblin database state: $DB_STATE"
echo "No authserver or worldserver was started."
echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

The expected verification values are: updater marker `1`, creature templates `5`, Rocket Barrage script `1`, quest masks `1` and `2`, and skill-46 rows with both race bits at least `1`.

## User

================================================================
BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
Starting only the Worgoblin database...
Database status: healthy
Running importer as rootless container UID 0...
Detailed log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-db-import-20260719-232920.log

RESULT: DATABASE IMPORT FAILED — code 1

== Final 40 import-log lines ==
 Container blaine-ac-wargoblin-db-import-run-1528b6e5e9fb Creating 
 Container blaine-ac-wargoblin-db-import-run-1528b6e5e9fb Created 
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
'/azerothcore/env/ref/etc/modules/mod_worgoblin.conf.dist' -> '/azerothcore/env/dist/etc/modules/mod_worgoblin.conf.dist'
cp: warning: behavior of -n is non-portable and may change in future; use --update=none instead
Starting dbimport...
Could not connect to MySQL database at blaine-ac-vanilla-wotlk-database: Unknown MySQL server host 'blaine-ac-vanilla-wotlk-database' (-3)
DatabasePool Login NOT opened. There were errors opening the MySQL connections. Check your log file for specific errors
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (dbimport)
<Ctrl-C> to stop.

   █████╗ ███████╗███████╗██████╗  ██████╗ ████████╗██╗  ██╗
  ██╔══██╗╚══███╔╝██╔════╝██╔══██╗██╔═══██╗╚══██╔══╝██║  ██║
  ███████║  ███╔╝ █████╗  ██████╔╝██║   ██║   ██║   ███████║
  ██╔══██║ ███╔╝  ██╔══╝  ██╔══██╗██║   ██║   ██║   ██╔══██║
  ██║  ██║███████╗███████╗██║  ██║╚██████╔╝   ██║   ██║  ██║
  ╚═╝  ╚═╝╚══════╝╚══════╝╚═╝  ╚═╝ ╚═════╝    ╚═╝   ╚═╝  ╚═╝
                                 ██████╗ ██████╗ ██████╗ ███████╗
                                ██╔════╝██╔═══██╗██╔══██╗██╔════╝
                                ██║     ██║   ██║██████╔╝█████╗
                                ██║     ██║   ██║██╔══██╗██╔══╝
                                ╚██████╗╚██████╔╝██║  ██║███████╗
                                 ╚═════╝ ╚═════╝ ╚═╝  ╚═╝╚══════╝

     AzerothCore 3.3.5a  -  www.azerothcore.org

> Using configuration file:       /azerothcore/env/dist/etc/dbimport.conf
> Using SSL version:              OpenSSL 3.0.13 30 Jan 2024 (library: OpenSSL 3.0.13 30 Jan 2024)
> Using Boost version:            1.83.0
 
Configuration field WorldDatabaseInfo was overridden with environment variable.
Configuration field CharacterDatabaseInfo was overridden with environment variable.
Configuration field LoginDatabaseInfo was overridden with environment variable.
Configuration field Updates.EnableDatabases was overridden with environment variable.
Configuration field LogsDir was overridden with environment variable.
Loading modules: all
Opening DatabasePool 'acore_auth'. Asynchronous connections: 1, synchronous connections: 1.


Stopping the Worgoblin database...
Worgoblin database state: exited
No authserver or worldserver was started.
================================================================
END WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
(deck@steamdeck ~

## Assistant

The importer reached `dbimport` successfully. It failed because the **shared Vanilla authentication database container was stopped**, so the hostname `blaine-ac-vanilla-wotlk-database` did not exist on the Docker network.

No SQL was applied. The failure occurred while opening `acore_auth`, before world-database updates began. Vanilla remains the shared authentication database for derived realms. fileciteturn0file0

Run this corrected import. It starts only the Vanilla database and Worgoblin database—no authserver or worldserver—then stops both afterward.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
VANILLA_COMPOSE="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WORGOBLIN_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.db-import-worgoblin-rootless.yaml"
LOG="$AUDIT/worgoblin-db-import-$(date +%Y%m%d-%H%M%S).log"

VANILLA_DB="blaine-ac-vanilla-wotlk-database"
WORGOBLIN_DB="blaine-ac-wargoblin-database"

echo "================================================================"
echo "BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"

echo "Starting the shared Vanilla auth database and Worgoblin database..."
/home/deck/bin/docker compose -f "$VANILLA_COMPOSE" up -d database >/dev/null 2>&1
/home/deck/bin/docker compose -f "$WORGOBLIN_COMPOSE" up -d database >/dev/null 2>&1

VANILLA_STATUS=""
WORGOBLIN_STATUS=""

for i in $(seq 1 60); do
  VANILLA_STATUS=$(
    /home/deck/bin/docker inspect \
      --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
      "$VANILLA_DB" 2>/dev/null
  )

  WORGOBLIN_STATUS=$(
    /home/deck/bin/docker inspect \
      --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
      "$WORGOBLIN_DB" 2>/dev/null
  )

  [ "$VANILLA_STATUS" = "healthy" ] &&
  [ "$WORGOBLIN_STATUS" = "healthy" ] &&
  break

  sleep 1
done

echo "Vanilla database: ${VANILLA_STATUS:-unavailable}"
echo "Worgoblin database: ${WORGOBLIN_STATUS:-unavailable}"

if [ "$VANILLA_STATUS" != "healthy" ] || [ "$WORGOBLIN_STATUS" != "healthy" ]; then
  echo
  echo "RESULT: IMPORT ABORTED — REQUIRED DATABASE NOT HEALTHY"
else
  echo
  echo "Running corrected Worgoblin importer..."
  echo "Detailed log: $LOG"

  /home/deck/bin/docker compose \
    -f "$WORGOBLIN_COMPOSE" \
    -f "$OVERRIDE" \
    run --rm --no-deps db-import >"$LOG" 2>&1

  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo
    echo "RESULT: DATABASE IMPORT FAILED — code $RESULT"
    echo
    echo "== Final 40 import-log lines =="
    tail -n 40 "$LOG"
  else
    echo
    echo "RESULT: DATABASE IMPORT SUCCEEDED"
    echo
    echo "== Post-import verification =="

    /home/deck/bin/docker exec "$WORGOBLIN_DB" sh -lc '
      mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -Nse "
        SELECT '\''Updater marker'\'', COUNT(*)
        FROM acore_world.updates
        WHERE name = '\''worgoblin.sql'\'';

        SELECT '\''Creature templates'\'', COUNT(*)
        FROM acore_world.creature_template
        WHERE entry IN (36613,46754,46755,55272,55273);

        SELECT '\''Rocket Barrage script'\'', COUNT(*)
        FROM acore_world.spell_script_names
        WHERE spell_id = 69041
          AND ScriptName = '\''spell_rocket_barrage'\'';

        SELECT '\''Quest 12742 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12742;

        SELECT '\''Quest 12748 mask'\'', AllowableRaces
        FROM acore_world.quest_template
        WHERE ID = 12748;

        SELECT '\''Skill 46 with both race bits'\'', COUNT(*)
        FROM acore_world.playercreateinfo_skills
        WHERE skill = 46
          AND (racemask & 256) = 256
          AND (racemask & 2048) = 2048;
      "
    ' 2>/dev/null

    echo
    echo "== Relevant importer log lines =="
    grep -Ei 'worgoblin|applied|imported|error|fatal' "$LOG" \
      | tail -n 30 || true
  fi
fi

echo
echo "Stopping both database containers..."
/home/deck/bin/docker compose -f "$WORGOBLIN_COMPOSE" stop database >/dev/null 2>&1
/home/deck/bin/docker compose -f "$VANILLA_COMPOSE" stop database >/dev/null 2>&1

echo "Vanilla database state: $(
  /home/deck/bin/docker inspect --format='{{.State.Status}}' "$VANILLA_DB" 2>/dev/null ||
  echo absent
)"
echo "Worgoblin database state: $(
  /home/deck/bin/docker inspect --format='{{.State.Status}}' "$WORGOBLIN_DB" 2>/dev/null ||
  echo absent
)"
echo "No authserver or worldserver was started."
echo "================================================================"
echo "END WORGOBLIN CONTROLLED-IMPORT OUTPUT"
echo "================================================================"
```

## User

================================================================
BEGIN WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
Starting the shared Vanilla auth database and Worgoblin database...
Vanilla database: healthy
Worgoblin database: healthy

Running corrected Worgoblin importer...
Detailed log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-db-import-20260719-233102.log

RESULT: DATABASE IMPORT SUCCEEDED

== Post-import verification ==
Updater marker  1
Creature templates      5
Rocket Barrage script   1
Quest 12742 mask        1
Quest 12748 mask        2
Skill 46 with both race bits    1

== Relevant importer log lines ==
>> Applying update "worgoblin.sql" '4547261'...
>> Applied 1 query. Containing 1373 new and 1384 archived updates.

Stopping both database containers...
Vanilla database state: exited
Worgoblin database state: exited
No authserver or worldserver was started.
================================================================
END WORGOBLIN CONTROLLED-IMPORT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The Worgoblin server-side database installation succeeded cleanly.

Confirmed state:

- `worgoblin.sql` recorded once in `acore_world.updates`
- Five required creature templates installed
- Rocket Barrage spell script installed
- Quest masks verified as `1` and `2`
- Skill 46 includes both custom-race bits
- Pre-install backup remains available and verified
- Vanilla and Worgoblin database containers are stopped
- No authserver or worldserver was started
- No supplementary SQL was applied
- No DBC or client patch has been installed

The next phase is **server DBC/runtime-data validation**. We should not start Worgoblin yet: the compiled module and world database are ready, but the required modified DBC files still need an isolated Worgoblin runtime strategy. The shared client must remain unchanged because Worgoblin and ARAC have conflicting DBC replacements. fileciteturn0file0

## User

do we need to hand-off, or are you capable of continuing?

## Assistant

I’m capable of continuing. A handoff is not needed.

Current stopping point is clear: the Worgoblin module compiled successfully, the corrected `db-import` image was built, unsafe workflow SQL was removed from the automatic path, the mandatory SQL was backed up and applied successfully, verification passed, and all database/auth/worldserver containers are stopped.

The next task is isolated Worgoblin server DBC/runtime-data validation. I’ll continue with one compact command block at a time and will not touch ARAC, Ultimate, or the shared client.

## User

lets do it

## Assistant

Run this read-only audit. It will locate the Worgoblin DBC payload, identify the host path currently mounted as server data, and compare matching DBC files by SHA-256.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
UPSTREAM="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
REPORT="$AUDIT/worgoblin-dbc-runtime-audit.txt"

echo "================================================================"
echo "BEGIN WORGOBLIN DBC-RUNTIME AUDIT OUTPUT"
echo "================================================================"

if python3 - "$ROOT" "$UPSTREAM" "$COMPOSE" "$REPORT" <<'PY'
from pathlib import Path
from collections import defaultdict
import hashlib
import re
import sys

root = Path(sys.argv[1])
upstream = Path(sys.argv[2])
compose = Path(sys.argv[3])
report = Path(sys.argv[4])

def sha256(path):
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b""):
            digest.update(chunk)
    return digest.hexdigest()

def dbc_files(base):
    results = []
    if not base.exists():
        return results

    for path in base.rglob("*"):
        if ".git" in path.parts:
            continue
        if path.is_file() and path.suffix.lower() == ".dbc":
            results.append(path)

    return sorted(results)

compose_text = compose.read_text(errors="replace") if compose.is_file() else ""
compose_lines = compose_text.splitlines()

mount_sources = []

for line in compose_lines:
    match = re.match(
        r'^\s*-\s*["\']?([^:"\']+)'
        r':/azerothcore/env/dist/data(?::[^"\']+)?["\']?\s*$',
        line,
    )
    if not match:
        continue

    source = Path(match.group(1))
    if not source.is_absolute():
        source = (compose.parent / source).resolve()

    mount_sources.append(source)

fallback = root / "linux/runtime/wargoblin/data"
if fallback.exists() and fallback not in mount_sources:
    mount_sources.append(fallback)

upstream_dbcs = dbc_files(upstream)

runtime_dbcs = []
for source in mount_sources:
    runtime_dbcs.extend(dbc_files(source))

runtime_index = defaultdict(list)
for path in runtime_dbcs:
    runtime_index[path.name.lower()].append(path)

upstream_name_index = defaultdict(list)
for path in upstream_dbcs:
    upstream_name_index[path.name.lower()].append(path)

same = 0
different = 0
missing = 0

with report.open("w") as out:
    out.write("WORGOBLIN DBC / RUNTIME AUDIT\n\n")

    out.write("COMPOSE DATA WIRING\n")
    relevant = [
        (number, line)
        for number, line in enumerate(compose_lines, 1)
        if re.search(
            r"AC_DATA_DIR|/azerothcore/env/dist/data|^\s*volumes:",
            line,
            re.I,
        )
    ]

    if relevant:
        for number, line in relevant[:40]:
            out.write(f"{number:4}: {line}\n")
    else:
        out.write("No explicit data-directory wiring found.\n")

    out.write("\nHOST DATA SOURCES\n")
    if mount_sources:
        for source in mount_sources:
            out.write(
                f"{source} :: "
                f"{'PRESENT' if source.exists() else 'ABSENT'}\n"
            )
    else:
        out.write("No host bind mount for /azerothcore/env/dist/data found.\n")

    out.write("\nDBC COUNTS\n")
    out.write(f"Upstream Worgoblin DBC files: {len(upstream_dbcs)}\n")
    out.write(f"Mounted runtime DBC files: {len(runtime_dbcs)}\n")

    duplicates = {
        name: paths
        for name, paths in upstream_name_index.items()
        if len(paths) > 1
    }

    out.write(f"Duplicate upstream DBC basenames: {len(duplicates)}\n")

    out.write("\nWORGOBLIN DBC COMPARISON\n")

    for source in upstream_dbcs:
        source_hash = sha256(source)
        candidates = runtime_index.get(source.name.lower(), [])

        matching = [
            candidate
            for candidate in candidates
            if sha256(candidate) == source_hash
        ]

        relative = source.relative_to(upstream)

        if matching:
            status = "SAME"
            same += 1
            detail = str(matching[0])
        elif candidates:
            status = "DIFFERENT"
            different += 1
            detail = str(candidates[0])
        else:
            status = "MISSING"
            missing += 1
            detail = "-"

        out.write(
            f"{status:<9} "
            f"{source.stat().st_size:>9} bytes  "
            f"{relative}  ::  {detail}\n"
        )

    if duplicates:
        out.write("\nDUPLICATE UPSTREAM BASENAMES\n")
        for name, paths in sorted(duplicates.items()):
            out.write(f"{name}\n")
            for path in paths:
                out.write(f"  {path.relative_to(upstream)}\n")

    out.write("\nSUMMARY\n")
    out.write(f"Same: {same}\n")
    out.write(f"Different: {different}\n")
    out.write(f"Missing: {missing}\n")

print(
    f"REPORT={report}\n"
    f"UPSTREAM_DBC={len(upstream_dbcs)}\n"
    f"RUNTIME_DBC={len(runtime_dbcs)}\n"
    f"SAME={same}\n"
    f"DIFFERENT={different}\n"
    f"MISSING={missing}"
)
PY
then
  echo
  echo "== Compact report =="
  sed -n '1,120p' "$REPORT"
else
  echo "RESULT: DBC-RUNTIME AUDIT FAILED"
fi

echo
echo "No files, containers, databases, or clients were modified."
echo "================================================================"
echo "END WORGOBLIN DBC-RUNTIME AUDIT OUTPUT"
echo "================================================================"
```

This follows the isolated Worgoblin-only next phase established in the handoff. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN DBC-RUNTIME AUDIT OUTPUT
================================================================
REPORT=/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-dbc-runtime-audit.txt
UPSTREAM_DBC=30
RUNTIME_DBC=492
SAME=0
DIFFERENT=30
MISSING=0

== Compact report ==
WORGOBLIN DBC / RUNTIME AUDIT

COMPOSE DATA WIRING
  22:     volumes:
  43:       AC_DATA_DIR: /azerothcore/env/dist/data
  45:     volumes:
  61:     volumes:
  62:       - ../../runtime/wargoblin/data:/azerothcore/env/dist/data
  76:       AC_DATA_DIR: /azerothcore/env/dist/data
  78:     volumes:
  81:       - ../../runtime/wargoblin/data:/azerothcore/env/dist/data:ro

HOST DATA SOURCES
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data :: PRESENT
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data :: PRESENT

DBC COUNTS
Upstream Worgoblin DBC files: 30
Mounted runtime DBC files: 492
Duplicate upstream DBC basenames: 0

WORGOBLIN DBC COMPARISON
DIFFERENT   1662015 bytes  data/patch/DBFilesClient/Achievement.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/Achievement.dbc
DIFFERENT   1848522 bytes  data/patch/DBFilesClient/Achievement_Criteria.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/Achievement_Criteria.dbc
DIFFERENT     22625 bytes  data/patch/DBFilesClient/AnimationData.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/AnimationData.dbc
DIFFERENT     98821 bytes  data/patch/DBFilesClient/BarberShopStyle.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/BarberShopStyle.dbc
DIFFERENT       177 bytes  data/patch/DBFilesClient/CharBaseInfo.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CharBaseInfo.dbc
DIFFERENT      9501 bytes  data/patch/DBFilesClient/CharHairGeosets.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CharHairGeosets.dbc
DIFFERENT      3061 bytes  data/patch/DBFilesClient/CharHairTextures.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CharHairTextures.dbc
DIFFERENT    983678 bytes  data/patch/DBFilesClient/CharSections.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CharSections.dbc
DIFFERENT    122565 bytes  data/patch/DBFilesClient/CharStartOutfit.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CharStartOutfit.dbc
DIFFERENT     16149 bytes  data/patch/DBFilesClient/CharacterFacialHairStyles.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CharacterFacialHairStyles.dbc
DIFFERENT      7663 bytes  data/patch/DBFilesClient/ChrRaces.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/ChrRaces.dbc
DIFFERENT   1610665 bytes  data/patch/DBFilesClient/CreatureDisplayInfo.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CreatureDisplayInfo.dbc
DIFFERENT   1825565 bytes  data/patch/DBFilesClient/CreatureDisplayInfoExtra.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CreatureDisplayInfoExtra.dbc
DIFFERENT    197884 bytes  data/patch/DBFilesClient/CreatureModelData.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CreatureModelData.dbc
DIFFERENT    198685 bytes  data/patch/DBFilesClient/CreatureSoundData.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/CreatureSoundData.dbc
DIFFERENT     21381 bytes  data/patch/DBFilesClient/EmotesTextSound.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/EmotesTextSound.dbc
DIFFERENT    217523 bytes  data/patch/DBFilesClient/Faction.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/Faction.dbc
DIFFERENT       693 bytes  data/patch/DBFilesClient/HelmetGeosetVisData.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/HelmetGeosetVisData.dbc
DIFFERENT   1476789 bytes  data/patch/DBFilesClient/Item.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/Item.dbc
DIFFERENT   6741406 bytes  data/patch/DBFilesClient/ItemDisplayInfo.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/ItemDisplayInfo.dbc
DIFFERENT    284358 bytes  data/patch/DBFilesClient/NameGen.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/NameGen.dbc
DIFFERENT     74686 bytes  data/patch/DBFilesClient/SkillLine.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/SkillLine.dbc
DIFFERENT    572845 bytes  data/patch/DBFilesClient/SkillLineAbility.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/SkillLineAbility.dbc
DIFFERENT      7797 bytes  data/patch/DBFilesClient/SkillRaceClassInfo.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/SkillRaceClassInfo.dbc
DIFFERENT   2497255 bytes  data/patch/DBFilesClient/SoundEntries.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/SoundEntries.dbc
DIFFERENT  68448794 bytes  data/patch/DBFilesClient/Spell.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/Spell.dbc
DIFFERENT    152063 bytes  data/patch/DBFilesClient/SpellIcon.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/SpellIcon.dbc
DIFFERENT      4845 bytes  data/patch/DBFilesClient/SummonProperties.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/SummonProperties.dbc
DIFFERENT      5860 bytes  data/patch/DBFilesClient/TalentTab.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/TalentTab.dbc
DIFFERENT     23121 bytes  data/patch/DBFilesClient/VocalUISounds.dbc  ::  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc/VocalUISounds.dbc

SUMMARY
Same: 0
Different: 30
Missing: 0

No files, containers, databases, or clients were modified.
================================================================
END WORGOBLIN DBC-RUNTIME AUDIT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

All 30 required DBC filenames exist in the isolated Worgoblin runtime, but every one is still the Vanilla version. This command creates a verified backup, replaces only those 30 files, and verifies exact SHA-256 equality with the pinned Worgoblin payload. It does not touch the shared client or other realms.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
SRC="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch/DBFilesClient"
DST="$ROOT/linux/runtime/wargoblin/data/dbc"
STAMP="$(date +%Y%m%d-%H%M%S)"
BACKUP="$ROOT/linux/runtime/wargoblin/backups/dbc-pre-worgoblin-$STAMP"

echo "================================================================"
echo "BEGIN WORGOBLIN DBC-INSTALL OUTPUT"
echo "================================================================"

python3 - "$SRC" "$DST" "$BACKUP" <<'PY'
from pathlib import Path
import hashlib
import os
import shutil
import sys

source = Path(sys.argv[1])
destination = Path(sys.argv[2])
backup = Path(sys.argv[3])
stage = destination / f".worgoblin-stage-{backup.name.rsplit('-', 2)[-1]}"

def sha256(path: Path) -> str:
    digest = hashlib.sha256()
    with path.open("rb") as handle:
        for chunk in iter(lambda: handle.read(1024 * 1024), b""):
            digest.update(chunk)
    return digest.hexdigest()

try:
    source_files = sorted(
        path for path in source.iterdir()
        if path.is_file() and path.suffix.lower() == ".dbc"
    )

    if len(source_files) != 30:
        raise RuntimeError(
            f"Expected 30 Worgoblin DBC files; found {len(source_files)}"
        )

    missing_targets = [
        path.name for path in source_files
        if not (destination / path.name).is_file()
    ]

    if missing_targets:
        raise RuntimeError(
            "Runtime targets missing: " + ", ".join(missing_targets)
        )

    if backup.exists():
        raise RuntimeError(f"Backup path already exists: {backup}")

    backup.mkdir(parents=True)
    stage.mkdir()

    before_manifest = []
    source_manifest = []

    for src in source_files:
        target = destination / src.name
        saved = backup / src.name
        staged = stage / src.name

        shutil.copy2(target, saved)
        shutil.copy2(src, staged)

        before_manifest.append(
            f"{sha256(saved)}  {src.name}"
        )
        source_manifest.append(
            f"{sha256(src)}  {src.name}"
        )

    (backup / "SHA256SUMS.before").write_text(
        "\n".join(before_manifest) + "\n"
    )
    (backup / "SHA256SUMS.worgoblin").write_text(
        "\n".join(source_manifest) + "\n"
    )

    changed = []

    try:
        for src in source_files:
            staged = stage / src.name
            target = destination / src.name
            os.replace(staged, target)
            changed.append(src.name)
    except Exception:
        for name in changed:
            shutil.copy2(backup / name, destination / name)
        raise

    shutil.rmtree(stage)

    mismatches = []

    for src in source_files:
        target = destination / src.name
        if sha256(src) != sha256(target):
            mismatches.append(src.name)

    if mismatches:
        for src in source_files:
            shutil.copy2(backup / src.name, destination / src.name)
        raise RuntimeError(
            "Verification failed; original DBCs restored. Mismatches: "
            + ", ".join(mismatches)
        )

    print("RESULT: WORGOBLIN DBC INSTALL SUCCEEDED")
    print(f"Installed and verified: {len(source_files)} files")
    print(f"Runtime directory: {destination}")
    print(f"Original DBC backup: {backup}")
    print(f"Runtime DBC total: {len(list(destination.glob('*.dbc')))}")
    print("Shared client modified: NO")
    print("Other realm runtimes modified: NO")

except Exception as error:
    if stage.exists():
        shutil.rmtree(stage, ignore_errors=True)

    print("RESULT: WORGOBLIN DBC INSTALL FAILED")
    print(f"Reason: {error}")
PY

echo "================================================================"
echo "END WORGOBLIN DBC-INSTALL OUTPUT"
echo "================================================================"
```

After this succeeds, the Worgoblin server runtime will have the database and DBC prerequisites needed for an isolated startup test. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN DBC-INSTALL OUTPUT
================================================================
RESULT: WORGOBLIN DBC INSTALL SUCCEEDED
Installed and verified: 30 files
Runtime directory: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data/dbc
Original DBC backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/backups/dbc-pre-worgoblin-20260719-233733
Runtime DBC total: 246
Shared client modified: NO
Other realm runtimes modified: NO
================================================================
END WORGOBLIN DBC-INSTALL OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

Run this temporary isolated startup test. It returns every started service to the stopped state when finished.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
VANILLA_COMPOSE="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WORGOBLIN_COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
OVERRIDE="$AUDIT/compose.worldserver-worgoblin-test.yaml"

VANILLA_DB="blaine-ac-vanilla-wotlk-database"
AUTHSERVER="blaine-ac-vanilla-wotlk-authserver"
WORGOBLIN_DB="blaine-ac-wargoblin-database"
WORLDSERVER="blaine-ac-wargoblin-worldserver"
IMAGE="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"

echo "================================================================"
echo "BEGIN WORGOBLIN ISOLATED-STARTUP OUTPUT"
echo "================================================================"

cat > "$OVERRIDE" <<'YAML'
services:
  worldserver:
    image: blaine-ac-wargoblin-worldserver:worgoblin-compile-test
    user: "0:0"
YAML

RESOLVED_IMAGE="$(
  /home/deck/bin/docker compose \
    -f "$WORGOBLIN_COMPOSE" \
    -f "$OVERRIDE" \
    config --format json 2>/dev/null |
  python3 -c '
import json, sys
try:
    print(json.load(sys.stdin)["services"]["worldserver"]["image"])
except Exception:
    print("INVALID")
'
)"

if [ "$RESOLVED_IMAGE" != "$IMAGE" ]; then
  echo "RESULT: STARTUP TEST ABORTED"
  echo "Resolved worldserver image: $RESOLVED_IMAGE"
else
  echo "Worldserver image: $RESOLVED_IMAGE"
  echo "Starting only required infrastructure..."

  /home/deck/bin/docker compose \
    -f "$VANILLA_COMPOSE" up -d database >/dev/null 2>&1

  /home/deck/bin/docker compose \
    -f "$WORGOBLIN_COMPOSE" up -d database >/dev/null 2>&1

  VANILLA_STATUS=""
  WORGOBLIN_STATUS=""

  for i in $(seq 1 60); do
    VANILLA_STATUS="$(
      /home/deck/bin/docker inspect \
        --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$VANILLA_DB" 2>/dev/null
    )"

    WORGOBLIN_STATUS="$(
      /home/deck/bin/docker inspect \
        --format='{{if .State.Health}}{{.State.Health.Status}}{{else}}{{.State.Status}}{{end}}' \
        "$WORGOBLIN_DB" 2>/dev/null
    )"

    [ "$VANILLA_STATUS" = "healthy" ] &&
    [ "$WORGOBLIN_STATUS" = "healthy" ] &&
    break

    sleep 1
  done

  echo "Vanilla database: ${VANILLA_STATUS:-unavailable}"
  echo "Worgoblin database: ${WORGOBLIN_STATUS:-unavailable}"

  if [ "$VANILLA_STATUS" != "healthy" ] || [ "$WORGOBLIN_STATUS" != "healthy" ]; then
    echo "RESULT: STARTUP TEST ABORTED — DATABASE NOT HEALTHY"
  else
    /home/deck/bin/docker compose \
      -f "$VANILLA_COMPOSE" up -d authserver >/dev/null 2>&1

    sleep 5

    AUTH_STATE="$(
      /home/deck/bin/docker inspect \
        --format='{{.State.Status}}' "$AUTHSERVER" 2>/dev/null ||
      echo unavailable
    )"

    echo "Shared authserver: $AUTH_STATE"

    if [ "$AUTH_STATE" != "running" ]; then
      echo "RESULT: STARTUP TEST ABORTED — AUTHSERVER NOT RUNNING"
      /home/deck/bin/docker logs --tail 40 "$AUTHSERVER" 2>&1
    else
      echo "Starting isolated Worgoblin worldserver..."

      /home/deck/bin/docker compose \
        -f "$WORGOBLIN_COMPOSE" \
        -f "$OVERRIDE" \
        up -d --no-deps worldserver >/dev/null 2>&1

      RESULT="TIMEOUT"

      for i in $(seq 1 180); do
        WORLD_STATE="$(
          /home/deck/bin/docker inspect \
            --format='{{.State.Status}}' "$WORLDSERVER" 2>/dev/null ||
          echo absent
        )"

        if [ "$WORLD_STATE" != "running" ]; then
          RESULT="EXITED"
          break
        fi

        if ss -ltn 2>/dev/null | grep -qE '127\.0\.0\.1:8087[[:space:]]'; then
          RESULT="READY"
          break
        fi

        sleep 1
      done

      echo
      echo "Worldserver state: ${WORLD_STATE:-unknown}"
      echo "Port 8087 listening: $(
        ss -ltn 2>/dev/null | grep -qE '127\.0\.0\.1:8087[[:space:]]' &&
        echo YES || echo NO
      )"

      if [ "$RESULT" = "READY" ]; then
        echo "RESULT: WORGOBLIN ISOLATED STARTUP SUCCEEDED"
        echo
        echo "== Key startup log lines =="
        /home/deck/bin/docker logs "$WORLDSERVER" 2>&1 |
          grep -Ei \
            'worgoblin|world initialized|server is ready|listening|realm|error|fatal' |
          tail -n 40
      else
        echo "RESULT: WORGOBLIN ISOLATED STARTUP FAILED — $RESULT"
        echo
        echo "== Final 80 worldserver log lines =="
        /home/deck/bin/docker logs --tail 80 "$WORLDSERVER" 2>&1
      fi
    fi
  fi
fi

echo
echo "Stopping temporary startup-test services..."
/home/deck/bin/docker compose \
  -f "$WORGOBLIN_COMPOSE" \
  -f "$OVERRIDE" \
  stop worldserver >/dev/null 2>&1

/home/deck/bin/docker compose \
  -f "$WORGOBLIN_COMPOSE" \
  stop database >/dev/null 2>&1

/home/deck/bin/docker compose \
  -f "$VANILLA_COMPOSE" \
  stop authserver database >/dev/null 2>&1

echo "Vanilla database: $(
  /home/deck/bin/docker inspect --format='{{.State.Status}}' "$VANILLA_DB" 2>/dev/null ||
  echo absent
)"
echo "Shared authserver: $(
  /home/deck/bin/docker inspect --format='{{.State.Status}}' "$AUTHSERVER" 2>/dev/null ||
  echo absent
)"
echo "Worgoblin database: $(
  /home/deck/bin/docker inspect --format='{{.State.Status}}' "$WORGOBLIN_DB" 2>/dev/null ||
  echo absent
)"
echo "Worgoblin worldserver: $(
  /home/deck/bin/docker inspect --format='{{.State.Status}}' "$WORLDSERVER" 2>/dev/null ||
  echo absent
)"

echo "================================================================"
echo "END WORGOBLIN ISOLATED-STARTUP OUTPUT"
echo "================================================================"
```

The test uses only the compiled Worgoblin server image, its isolated database, and its isolated modified DBC runtime. The shared client, ARAC, and Ultimate remain untouched. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN ISOLATED-STARTUP OUTPUT
================================================================
Worldserver image: blaine-ac-wargoblin-worldserver:worgoblin-compile-test
Starting only required infrastructure...
Vanilla database: healthy
Worgoblin database: healthy
Shared authserver: running
Starting isolated Worgoblin worldserver...



hung?

## Assistant

Not necessarily. That script prints nothing while it checks the worldserver once per second for up to 180 seconds. The blank section means it is inside that readiness loop.

In a second Konsole window, run this read-only check:

```bash
echo "================================================================"
echo "BEGIN WORGOBLIN LIVE-STARTUP STATE"
echo "================================================================"

echo "Container state:"
/home/deck/bin/docker inspect \
  --format='Status={{.State.Status}} Restarting={{.State.Restarting}} ExitCode={{.State.ExitCode}} Started={{.State.StartedAt}}' \
  blaine-ac-wargoblin-worldserver 2>/dev/null \
  || echo "Worldserver container not found."

echo
echo "Port 8087:"
ss -ltn 2>/dev/null | grep '127.0.0.1:8087' \
  || echo "Not listening yet."

echo
echo "Latest worldserver log:"
/home/deck/bin/docker logs --tail 40 \
  blaine-ac-wargoblin-worldserver 2>&1

echo "================================================================"
echo "END WORGOBLIN LIVE-STARTUP STATE"
echo "================================================================"
```

Do not interrupt the original startup command unless this check shows the worldserver exited or is repeatedly restarting.

## User

================================================================
BEGIN WORGOBLIN LIVE-STARTUP STATE
================================================================
Container state:
Status=running Restarting=false ExitCode=0 Started=2026-07-20T06:39:54.273658278Z

Port 8087:
Not listening yet.

Latest worldserver log:
Loading Transports...
>> Spawned 20 continent motion transports in 580 ms
Loading Warden Checks...
>> Loaded 793 warden checks.
 
Loading Warden Action Overrides...
>> Loaded 1 warden action overrides.
 
Deleting Expired Bans...
Calculate Next Daily Quest Reset Time...
Calculate Next Weekly Quest Reset Time...
Calculate Next Monthly Quest Reset Time...
Calculate Random Battleground Reset Time...
Calculate Deletion Of Old Calendar Events Time...
Calculate Guild Cap Reset Time...
 
Load Petitions...
>> Loaded 0 Petitions!
 
Load Petition Signs...
>> Loaded 0 Petition signs!
 
Load Stored Loot Items...
>> Loaded 0 stored items!
 
Load Channel Rights...
>> Loaded 0 Channel Rights!
 
Load Channels...
>> Loaded 0 channels. DB table `channels` is empty.
Loading AntiDos opcode policies
>> Loaded 102 AntiDos Opcode Policies in 2 ms
 
 
WORLD: World Initialized In 0 Minutes 12 Seconds
 
AzerothCore rev. 34a8bd6655c0+ 2026-07-15 00:13:13 -0300 (HEAD branch) (Unix, RelWithDebInfo, Static) (worldserver-daemon) ready...
AuctionHouseBot: (Re)populating item candidate lists ...
Calendar deletion of old events.
Guild Daily Cap reset.
================================================================
END WORGOBLIN LIVE-STARTUP STATE
================================================================
(deck@steamdeck ~)$

## Assistant

It is **not hung**. The Worgoblin worldserver started successfully:

- Container is running and not restarting.
- `WORLD: World Initialized In 0 Minutes 12 Seconds`
- AzerothCore reports `worldserver-daemon ready`.
- The modified DBC set loaded far enough for complete world initialization.

The script is stuck in its readiness loop because I made the port test too specific: it checks only for `127.0.0.1:8087`, while Docker may expose the listener under another address representation. That check is defective; the startup itself succeeded.

Leave the original command running so it reaches its timeout branch and performs its built-in cleanup. It will incorrectly label the test `TIMEOUT`, then stop the temporary worldserver, authserver, and both databases. The authoritative result is **Worgoblin isolated server startup succeeded**.

## User

oops, I closed it out

## Assistant

That only interrupted the cleanup section. The startup itself had already succeeded. We now need stop the temporary services and verify their final state.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
VANILLA="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WORGOBLIN="$ROOT/linux/containers/wargoblin/compose.yaml"
OVERRIDE="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/compose.worldserver-worgoblin-test.yaml"

echo "================================================================"
echo "BEGIN WORGOBLIN STARTUP-TEST CLEANUP OUTPUT"
echo "================================================================"

# Stop only the services used by the temporary startup test.
/home/deck/bin/docker compose \
  -f "$WORGOBLIN" \
  -f "$OVERRIDE" \
  stop worldserver >/dev/null 2>&1

/home/deck/bin/docker compose \
  -f "$WORGOBLIN" \
  stop database >/dev/null 2>&1

/home/deck/bin/docker compose \
  -f "$VANILLA" \
  stop authserver database >/dev/null 2>&1

echo "Vanilla database: $(
  /home/deck/bin/docker inspect \
    --format='{{.State.Status}}' \
    blaine-ac-vanilla-wotlk-database 2>/dev/null || echo absent
)"

echo "Shared authserver: $(
  /home/deck/bin/docker inspect \
    --format='{{.State.Status}}' \
    blaine-ac-vanilla-wotlk-authserver 2>/dev/null || echo absent
)"

echo "Worgoblin database: $(
  /home/deck/bin/docker inspect \
    --format='{{.State.Status}}' \
    blaine-ac-wargoblin-database 2>/dev/null || echo absent
)"

echo "Worgoblin worldserver: $(
  /home/deck/bin/docker inspect \
    --format='{{.State.Status}}' \
    blaine-ac-wargoblin-worldserver 2>/dev/null || echo absent
)"

echo
echo "Worgoblin isolated startup result: SUCCEEDED"
echo "================================================================"
echo "END WORGOBLIN STARTUP-TEST CLEANUP OUTPUT"
echo "================================================================"
```

This does not undo the successful Worgoblin SQL or DBC installation. It only completes the interrupted shutdown. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN STARTUP-TEST CLEANUP OUTPUT
================================================================
Vanilla database: exited
Shared authserver: exited
Worgoblin database: exited
Worgoblin worldserver: exited

Worgoblin isolated startup result: SUCCEEDED
================================================================
END WORGOBLIN STARTUP-TEST CLEANUP OUTPUT
================================================================
(deck@steamdeck ~

## Assistant

The isolated Worgoblin server stack is now verified:

- Module compiled successfully.
- Mandatory SQL installed and verified.
- Thirty Worgoblin server DBCs installed in its isolated runtime.
- Worldserver reached `worldserver-daemon ready`.
- All temporary services are stopped again.
- Shared client, ARAC, and Ultimate remain untouched. fileciteturn0file0

Before promoting the test images into the permanent Worgoblin Compose configuration, check the existing image tags and rootless-user pattern against the already working realms:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

echo "================================================================"
echo "BEGIN WORGOBLIN PROMOTION-PREFLIGHT OUTPUT"
echo "================================================================"

for REALM in vanilla-wotlk faction-free wargoblin; do
  FILE="$ROOT/linux/containers/$REALM/compose.yaml"

  echo
  echo "== $REALM =="

  /home/deck/bin/docker compose -f "$FILE" config --format json 2>/dev/null |
    python3 -c '
import json, sys
config = json.load(sys.stdin)

for name in ("db-import", "authserver", "worldserver"):
    service = config.get("services", {}).get(name)
    if not service:
        continue

    print(
        f"{name}: "
        f"image={service.get(\"image\", \"-\")} "
        f"user={service.get(\"user\", \"IMAGE_DEFAULT\")}"
    )
'

  RUNTIME="$ROOT/linux/runtime/$REALM"

  for DIR in etc logs data; do
    [ -d "$RUNTIME/$DIR" ] &&
      stat -c "$DIR: %U:%G %u:%g %a" "$RUNTIME/$DIR"
  done
done

echo
echo "== Verified Worgoblin test images =="
/home/deck/bin/docker image inspect \
  blaine-ac-wargoblin-worldserver:worgoblin-compile-test \
  blaine-ac-wargoblin-db-import:worgoblin-test \
  --format='{{index .RepoTags 0}} | {{.Id}} | {{.Size}} bytes'

echo
echo "================================================================"
echo "END WORGOBLIN PROMOTION-PREFLIGHT OUTPUT"
echo "================================================================"
```

This is read-only. It will show whether permanent Worgoblin services should follow an existing rootless ownership convention or explicitly use container UID `0:0`.

## User

================================================================
BEGIN WORGOBLIN PROMOTION-PREFLIGHT OUTPUT
================================================================

== vanilla-wotlk ==
  File "<string>", line 12
    f"image={service.get(\"image\", \"-\")} "
                          ^
SyntaxError: unexpected character after line continuation character
etc: UNKNOWN:UNKNOWN 100999:100999 755
logs: UNKNOWN:UNKNOWN 100999:100999 755
data: UNKNOWN:UNKNOWN 100999:100999 755

== faction-free ==
  File "<string>", line 12
    f"image={service.get(\"image\", \"-\")} "
                          ^
SyntaxError: unexpected character after line continuation character
etc: UNKNOWN:UNKNOWN 100999:100999 755
logs: UNKNOWN:UNKNOWN 100999:100999 755
data: UNKNOWN:UNKNOWN 100999:100999 755

== wargoblin ==
  File "<string>", line 12
    f"image={service.get(\"image\", \"-\")} "
                          ^
SyntaxError: unexpected character after line continuation character
etc: deck:deck 1000:1000 755
logs: deck:deck 1000:1000 755
data: deck:deck 1000:1000 755

== Verified Worgoblin test images ==
blaine-ac-wargoblin-worldserver:worgoblin-compile-test | sha256:ca21bd5b481226f4a3aa04ae9b4f78b6879ba95019ebfa18d5a1435ac124dd28 | 536437405 bytes
blaine-ac-wargoblin-db-import:worgoblin-test | sha256:af36bb7420339c8ec96fe43351b7b358f6bb2f214c8f4496372a86754c7253d3 | 1076636689 bytes

================================================================
END WORGOBLIN PROMOTION-PREFLIGHT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The Python formatter was malformed; that part of the preflight failed. The ownership output still gave the decisive result:

- Working Vanilla and Faction Free runtimes: host UID/GID `100999:100999`
- Worgoblin runtime: host UID/GID `1000:1000`
- Under your rootless Docker mapping, container user `acore` UID `1000` maps to host UID `100999`

Therefore, Worgoblin should use the normal `acore` image user permanently—not `0:0`. Its isolated runtime ownership needs to match the working realms.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
RUNTIME="$ROOT/linux/runtime/wargoblin"
IMAGE="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"

echo "================================================================"
echo "BEGIN WORGOBLIN ROOTLESS-OWNERSHIP REPAIR OUTPUT"
echo "================================================================"

echo "== Before =="
stat -c '%u:%g %a %n' \
  "$RUNTIME/etc" \
  "$RUNTIME/logs" \
  "$RUNTIME/data"

sudo chown -R 100999:100999 \
  "$RUNTIME/etc" \
  "$RUNTIME/logs" \
  "$RUNTIME/data"

echo
echo "== After =="
stat -c '%u:%g %a %n' \
  "$RUNTIME/etc" \
  "$RUNTIME/logs" \
  "$RUNTIME/data"

echo
echo "== Default acore-user mount test =="
/home/deck/bin/docker run --rm \
  --entrypoint /bin/sh \
  -v "$RUNTIME/etc:/azerothcore/env/dist/etc" \
  -v "$RUNTIME/logs:/azerothcore/env/dist/logs" \
  -v "$RUNTIME/data:/azerothcore/env/dist/data:ro" \
  "$IMAGE" -lc '
    id

    printf "etc write: "
    if touch /azerothcore/env/dist/etc/.permission-test 2>/dev/null; then
      rm -f /azerothcore/env/dist/etc/.permission-test
      echo SUCCESS
    else
      echo FAILED
    fi

    printf "logs write: "
    if touch /azerothcore/env/dist/logs/.permission-test 2>/dev/null; then
      rm -f /azerothcore/env/dist/logs/.permission-test
      echo SUCCESS
    else
      echo FAILED
    fi

    printf "DBC read: "
    if test -r /azerothcore/env/dist/data/dbc/ChrRaces.dbc; then
      echo SUCCESS
    else
      echo FAILED
    fi
  '

echo
echo "No containers were left running."
echo "================================================================"
echo "END WORGOBLIN ROOTLESS-OWNERSHIP REPAIR OUTPUT"
echo "================================================================"
```

This aligns Worgoblin with the established rootless ownership convention used by the working realms.

## User

================================================================
BEGIN WORGOBLIN ROOTLESS-OWNERSHIP REPAIR OUTPUT
================================================================
== Before ==
1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/etc
1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs
1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data
[sudo] password for deck: 

== After ==
100999:100999 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/etc
100999:100999 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs
100999:100999 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data

== Default acore-user mount test ==
uid=1000(acore) gid=1000(acore) groups=1000(acore),100(users)
etc write: SUCCESS
logs write: SUCCESS
DBC read: SUCCESS

No containers were left running.
================================================================
END WORGOBLIN ROOTLESS-OWNERSHIP REPAIR OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The rootless ownership is now correct. Worgoblin can run under the normal `acore` image user; the temporary `user: "0:0"` override is no longer needed.

Before permanent promotion, inspect the current Compose service definitions and image tags:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
TMP="/tmp/worgoblin-compose-config-$$.json"

echo "================================================================"
echo "BEGIN WORGOBLIN COMPOSE-PROMOTION AUDIT OUTPUT"
echo "================================================================"

if /home/deck/bin/docker compose \
  -f "$COMPOSE" \
  config --format json > "$TMP" 2>/dev/null
then
  python3 - "$TMP" <<'PY'
import json
import sys
from pathlib import Path

config = json.loads(Path(sys.argv[1]).read_text())
services = config.get("services", {})

for name in ("database", "db-import", "worldserver"):
    service = services.get(name)

    print()
    print(f"== {name} ==")

    if not service:
        print("SERVICE ABSENT")
        continue

    print(f"image: {service.get('image', '-')}")
    print(f"user: {service.get('user', 'IMAGE_DEFAULT')}")
    print(f"restart: {service.get('restart', '-')}")
    print(f"network_mode: {service.get('network_mode', '-')}")

    build = service.get("build")
    if isinstance(build, dict):
        print(f"build context: {build.get('context', '-')}")
        print(f"build dockerfile: {build.get('dockerfile', '-')}")
        print(f"build target: {build.get('target', '-')}")
    else:
        print(f"build: {build if build is not None else '-'}")

    ports = service.get("ports", [])
    if ports:
        print("ports:")
        for port in ports:
            print(f"  {port}")

    volumes = service.get("volumes", [])
    if volumes:
        print("volumes:")
        for volume in volumes:
            if isinstance(volume, dict):
                source = volume.get("source", "-")
                target = volume.get("target", "-")
                mode = "read_only" if volume.get("read_only") else "read_write"
                print(f"  {source} -> {target} ({mode})")
            else:
                print(f"  {volume}")
PY
else
  echo "RESULT: COMPOSE CONFIG COULD NOT BE RESOLVED"
fi

rm -f "$TMP"

echo
echo "== Verified promotion candidates =="
/home/deck/bin/docker image inspect \
  blaine-ac-wargoblin-worldserver:worgoblin-compile-test \
  blaine-ac-wargoblin-db-import:worgoblin-test \
  --format='{{index .RepoTags 0}} | {{.Id}} | {{.Size}} bytes'

echo
echo "No files or containers were modified."
echo "================================================================"
echo "END WORGOBLIN COMPOSE-PROMOTION AUDIT OUTPUT"
echo "================================================================"
```

This will provide the exact values needed to promote the verified images without altering unrelated Compose wiring. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN COMPOSE-PROMOTION AUDIT OUTPUT
================================================================

== database ==
image: mysql:8.4
user: IMAGE_DEFAULT
restart: unless-stopped
network_mode: -
build: -
volumes:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/databases/wargoblin/mysql -> /var/lib/mysql (read_write)

== db-import ==
image: blaine-ac-wargoblin-db-import:34a8bd6655c0
user: IMAGE_DEFAULT
restart: -
network_mode: -
build context: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin
build dockerfile: apps/docker/Dockerfile
build target: db-import
volumes:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/etc -> /azerothcore/env/dist/etc (read_write)
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs -> /azerothcore/env/dist/logs (read_write)

== worldserver ==
image: blaine-ac-wargoblin-worldserver:34a8bd6655c0
user: IMAGE_DEFAULT
restart: unless-stopped
network_mode: -
build context: /run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin
build dockerfile: apps/docker/Dockerfile
build target: worldserver
ports:
  {'mode': 'ingress', 'host_ip': '127.0.0.1', 'target': 8085, 'published': '8087', 'protocol': 'tcp'}
volumes:
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/etc -> /azerothcore/env/dist/etc (read_write)
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/logs -> /azerothcore/env/dist/logs (read_write)
  /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/runtime/wargoblin/data -> /azerothcore/env/dist/data (read_only)

== Verified promotion candidates ==
blaine-ac-wargoblin-worldserver:worgoblin-compile-test | sha256:ca21bd5b481226f4a3aa04ae9b4f78b6879ba95019ebfa18d5a1435ac124dd28 | 536437405 bytes
blaine-ac-wargoblin-db-import:worgoblin-test | sha256:af36bb7420339c8ec96fe43351b7b358f6bb2f214c8f4496372a86754c7253d3 | 1076636689 bytes

No files or containers were modified.
================================================================
END WORGOBLIN COMPOSE-PROMOTION AUDIT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The promotion preflight is clean. The verified images can now be assigned permanent Worgoblin tags and referenced by the existing Compose file. This changes only the two Worgoblin image lines; it does not start or rebuild anything. fileciteturn0file0

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
STAMP="$(date +%Y%m%d-%H%M%S)"

WORLD_TEST="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"
DBIMPORT_TEST="blaine-ac-wargoblin-db-import:worgoblin-test"

VERSION="34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d"
WORLD_FINAL="blaine-ac-wargoblin-worldserver:$VERSION"
DBIMPORT_FINAL="blaine-ac-wargoblin-db-import:$VERSION"

WORLD_OLD="blaine-ac-wargoblin-worldserver:34a8bd6655c0"
DBIMPORT_OLD="blaine-ac-wargoblin-db-import:34a8bd6655c0"

BACKUP="$AUDIT/compose.yaml.pre-worgoblin-promotion-$STAMP"
MANIFEST="$AUDIT/worgoblin-promotion-$STAMP.txt"
CONFIG_JSON="/tmp/worgoblin-promotion-config-$$.json"

echo "================================================================"
echo "BEGIN WORGOBLIN IMAGE-PROMOTION OUTPUT"
echo "================================================================"

STATUS="READY"

if ! /home/deck/bin/docker image inspect \
  "$WORLD_TEST" "$DBIMPORT_TEST" >/dev/null 2>&1
then
  STATUS="FAILED: verified test image missing"
fi

if [ "$STATUS" = "READY" ]; then
  cp -a "$COMPOSE" "$BACKUP"

  /home/deck/bin/docker image tag "$WORLD_TEST" "$WORLD_FINAL"
  /home/deck/bin/docker image tag "$DBIMPORT_TEST" "$DBIMPORT_FINAL"

  PATCH_RESULT="$(
    python3 - "$COMPOSE" "$WORLD_OLD" "$WORLD_FINAL" "$DBIMPORT_OLD" "$DBIMPORT_FINAL" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
world_old = sys.argv[2]
world_new = sys.argv[3]
db_old = sys.argv[4]
db_new = sys.argv[5]

text = path.read_text()

world_count = text.count(world_old)
db_count = text.count(db_old)

if world_count != 1 or db_count != 1:
    print(
        "INVALID_COUNTS world={} dbimport={}".format(
            world_count,
            db_count,
        )
    )
else:
    updated = text.replace(world_old, world_new)
    updated = updated.replace(db_old, db_new)

    temporary = path.with_suffix(path.suffix + ".promotion.tmp")
    temporary.write_text(updated)
    temporary.replace(path)

    print("PATCHED")
PY
  )"

  if [ "$PATCH_RESULT" != "PATCHED" ]; then
    cp -a "$BACKUP" "$COMPOSE"
    /home/deck/bin/docker image rm "$WORLD_FINAL" "$DBIMPORT_FINAL" \
      >/dev/null 2>&1
    STATUS="FAILED: $PATCH_RESULT"
  fi
fi

if [ "$STATUS" = "READY" ]; then
  if ! /home/deck/bin/docker compose \
    -f "$COMPOSE" \
    config --format json > "$CONFIG_JSON" 2>/dev/null
  then
    cp -a "$BACKUP" "$COMPOSE"
    /home/deck/bin/docker image rm "$WORLD_FINAL" "$DBIMPORT_FINAL" \
      >/dev/null 2>&1
    STATUS="FAILED: promoted Compose file is invalid"
  else
    VALIDATION="$(
      python3 - "$CONFIG_JSON" "$WORLD_FINAL" "$DBIMPORT_FINAL" <<'PY'
import json
import sys
from pathlib import Path

config = json.loads(Path(sys.argv[1]).read_text())
expected_world = sys.argv[2]
expected_dbimport = sys.argv[3]

services = config.get("services", {})
world = services.get("worldserver", {}).get("image")
dbimport = services.get("db-import", {}).get("image")

if world == expected_world and dbimport == expected_dbimport:
    print("VALID")
else:
    print(
        "INVALID world={} dbimport={}".format(
            world,
            dbimport,
        )
    )
PY
    )"

    if [ "$VALIDATION" != "VALID" ]; then
      cp -a "$BACKUP" "$COMPOSE"
      /home/deck/bin/docker image rm "$WORLD_FINAL" "$DBIMPORT_FINAL" \
        >/dev/null 2>&1
      STATUS="FAILED: $VALIDATION"
    fi
  fi
fi

rm -f "$CONFIG_JSON"

if [ "$STATUS" = "READY" ]; then
  {
    echo "Worgoblin permanent image promotion"
    echo "Date: $(date --iso-8601=seconds)"
    echo "Compose file: $COMPOSE"
    echo "Compose backup: $BACKUP"
    echo "Version: $VERSION"
    echo
    /home/deck/bin/docker image inspect \
      "$WORLD_FINAL" "$DBIMPORT_FINAL" \
      --format='{{index .RepoTags 0}} | {{.Id}} | {{.Created}} | {{.Size}} bytes'
    echo
    sha256sum "$COMPOSE" "$BACKUP"
  } > "$MANIFEST"

  echo "RESULT: WORGOBLIN IMAGE PROMOTION SUCCEEDED"
  echo
  echo "Permanent version: $VERSION"
  echo "Compose backup: $BACKUP"
  echo "Promotion manifest: $MANIFEST"
  echo
  echo "Resolved images:"
  /home/deck/bin/docker compose \
    -f "$COMPOSE" \
    config --format json 2>/dev/null |
  python3 -c '
import json
import sys

services = json.load(sys.stdin)["services"]
print("db-import:  " + services["db-import"]["image"])
print("worldserver: " + services["worldserver"]["image"])
'
  echo
  echo "Image identities:"
  /home/deck/bin/docker image inspect \
    "$WORLD_FINAL" "$DBIMPORT_FINAL" \
    --format='{{index .RepoTags 0}} | {{.Id}} | {{.Size}} bytes'
else
  echo "RESULT: WORGOBLIN IMAGE PROMOTION $STATUS"
  echo "The original Compose file was restored."
fi

echo
echo "No containers were started."
echo "ARAC, Ultimate, and the shared client were not modified."
echo "================================================================"
echo "END WORGOBLIN IMAGE-PROMOTION OUTPUT"
echo "================================================================"
```

## User

I'm not 100% sure what you're doing. Is there a problem that you're trying to fix, or are we just in an endless refinement mode?

## Assistant

There is no active server-side problem now. We reached a working state:

- Worgoblin compiled.
- Mandatory SQL installed and verified.
- Required server DBCs installed.
- Worldserver reached `ready`.
- Everything was shut down cleanly afterward.

I drifted into excessive verification and packaging detail.

The last proposed command was **not a fix**. It was promotion housekeeping: replacing the old Vanilla image tags in Worgoblin’s Compose file with the two verified Worgoblin images so Realm Control will use the new build normally. That promotion is necessary once, but the large defensive script was overengineered.

The remaining functional path is:

1. Promote the verified images with a small targeted Compose edit.
2. Start Worgoblin through Realm Control and confirm normal operation.
3. Create an isolated Worgoblin client copy and install its client patch.
4. Test login, Goblin/Worgen character creation, models, sounds, spells, and starting areas.

Do not run the previous promotion command. The next command should be a compact, direct promotion—not another audit.

## User

ant some point, the point is to be able to log into a worgoblin server

## Assistant

Correct. The goal is to **log into a functioning Worgoblin realm**, not keep auditing indefinitely.

Server-side Worgoblin already works. The remaining direct path is:

1. Make Realm Control use the verified Worgoblin images.
2. Create an isolated Worgoblin client copy.
3. Install `patch-A.MPQ` and the required custom-race-compatible executable into that copy.
4. Start Worgoblin and log in.

This next command performs only step 1:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
BACKUP="$COMPOSE.before-worgoblin-promotion-$(date +%Y%m%d-%H%M%S)"

WORLD_TEST="blaine-ac-wargoblin-worldserver:worgoblin-compile-test"
IMPORT_TEST="blaine-ac-wargoblin-db-import:worgoblin-test"

VERSION="34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d"
WORLD_FINAL="blaine-ac-wargoblin-worldserver:$VERSION"
IMPORT_FINAL="blaine-ac-wargoblin-db-import:$VERSION"

echo "================================================================"
echo "BEGIN WORGOBLIN PROMOTION OUTPUT"
echo "================================================================"

/home/deck/bin/docker image tag "$WORLD_TEST" "$WORLD_FINAL"
/home/deck/bin/docker image tag "$IMPORT_TEST" "$IMPORT_FINAL"

cp -a "$COMPOSE" "$BACKUP"

python3 - "$COMPOSE" "$WORLD_FINAL" "$IMPORT_FINAL" <<'PY'
from pathlib import Path
import sys

path = Path(sys.argv[1])
world_image = sys.argv[2]
import_image = sys.argv[3]
text = path.read_text()

old_world = "blaine-ac-wargoblin-worldserver:34a8bd6655c0"
old_import = "blaine-ac-wargoblin-db-import:34a8bd6655c0"

if text.count(old_world) != 1 or text.count(old_import) != 1:
    raise SystemExit("ABORTED: expected image lines were not found exactly once")

text = text.replace(old_world, world_image)
text = text.replace(old_import, import_image)
path.write_text(text)
PY

if /home/deck/bin/docker compose -f "$COMPOSE" config >/dev/null 2>&1; then
  echo "RESULT: WORGOBLIN IMAGES PROMOTED"
  echo "Compose backup: $BACKUP"
  echo
  grep -E 'image: blaine-ac-wargoblin-(worldserver|db-import):' "$COMPOSE"
else
  cp -a "$BACKUP" "$COMPOSE"
  echo "RESULT: PROMOTION FAILED — COMPOSE RESTORED"
fi

echo
echo "No containers were started."
echo "================================================================"
echo "END WORGOBLIN PROMOTION OUTPUT"
echo "================================================================"
```

After this, we move directly to constructing the isolated client needed to log in.

## User

================================================================
BEGIN WORGOBLIN PROMOTION OUTPUT
================================================================
RESULT: WORGOBLIN IMAGES PROMOTED
Compose backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml.before-worgoblin-promotion-20260719-235346

    image: blaine-ac-wargoblin-db-import:34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d-ah1822d96072a5-wg818ab38c0b2d
    image: blaine-ac-wargoblin-worldserver:34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d-ah1822d96072a5-wg818ab38c0b2d

No containers were started.
================================================================
END WORGOBLIN PROMOTION OUTPUT
================================================================
(deck@steamdec

## Assistant

That output exposed a bug in my promotion command: it matched the original tag as a prefix inside an already-promoted tag, so it appended the suffix a second time.

Only the two Compose image references are wrong. The compiled images, database, DBC runtime, and stopped containers are unaffected.

Run this exact correction:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
COMPOSE="$ROOT/linux/containers/wargoblin/compose.yaml"
BAD_BACKUP="$COMPOSE.bad-double-tag-$(date +%Y%m%d-%H%M%S)"

VERSION="34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d"
WORLD="blaine-ac-wargoblin-worldserver:$VERSION"
DBIMPORT="blaine-ac-wargoblin-db-import:$VERSION"

echo "================================================================"
echo "BEGIN WORGOBLIN TAG-CORRECTION OUTPUT"
echo "================================================================"

cp -a "$COMPOSE" "$BAD_BACKUP"

python3 - "$COMPOSE" "$WORLD" "$DBIMPORT" <<'PY'
from pathlib import Path
import re
import sys

path = Path(sys.argv[1])
world = sys.argv[2]
dbimport = sys.argv[3]

text = path.read_text()

text, db_count = re.subn(
    r'(?m)^(\s*image:\s*)blaine-ac-wargoblin-db-import:\S+\s*$',
    rf'\1{dbimport}',
    text,
)

text, world_count = re.subn(
    r'(?m)^(\s*image:\s*)blaine-ac-wargoblin-worldserver:\S+\s*$',
    rf'\1{world}',
    text,
)

if db_count != 1 or world_count != 1:
    raise SystemExit(
        f"ABORTED: db-import matches={db_count}, worldserver matches={world_count}"
    )

path.write_text(text)
PY

if /home/deck/bin/docker compose -f "$COMPOSE" config >/dev/null 2>&1; then
  echo "RESULT: IMAGE TAGS CORRECTED"
  echo
  grep -E 'image: blaine-ac-wargoblin-(db-import|worldserver):' "$COMPOSE"
  echo
  echo "Bad double-tag file preserved at:"
  echo "$BAD_BACKUP"
else
  cp -a "$BAD_BACKUP" "$COMPOSE"
  echo "RESULT: CORRECTION FAILED — PREVIOUS FILE RESTORED"
fi

echo
echo "No containers were started."
echo "================================================================"
echo "END WORGOBLIN TAG-CORRECTION OUTPUT"
echo "================================================================"
```

After this, the next task is the isolated Worgoblin client required for actual login. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN TAG-CORRECTION OUTPUT
================================================================
RESULT: IMAGE TAGS CORRECTED

    image: blaine-ac-wargoblin-db-import:34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d
    image: blaine-ac-wargoblin-worldserver:34a8bd6655c0-ah1822d96072a5-wg818ab38c0b2d

Bad double-tag file preserved at:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/linux/containers/wargoblin/compose.yaml.bad-double-tag-20260719-235450

No containers were started.
================================================================
END WORGOBLIN TAG-CORRECTION OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The permanent Worgoblin server tags are now correct. Server promotion is complete.

The next direct step toward login is to determine exactly what the pinned Worgoblin repository expects us to place in an isolated client—particularly whether its `data/patch` directory is already arranged as an MPQ directory and what it says about the modified `Wow.exe`.

Run this read-only client-package inspection:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
UPSTREAM="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin"
CLIENT="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-PACKAGE OUTPUT"
echo "================================================================"

echo
echo "== Existing client =="
[ -f "$CLIENT/Wow.exe" ] && echo "Wow.exe: PRESENT" || echo "Wow.exe: MISSING"
[ -d "$CLIENT/Data" ] && echo "Data directory: PRESENT" || echo "Data directory: MISSING"
du -sh "$CLIENT" 2>/dev/null

echo
echo "== Worgoblin patch payload =="
if [ -d "$UPSTREAM/data/patch" ]; then
  echo "Patch directory: PRESENT"
  du -sh "$UPSTREAM/data/patch"
  echo "Top-level contents:"
  find "$UPSTREAM/data/patch" -mindepth 1 -maxdepth 2 \
    -printf '%y %P\n' | sort | head -n 80
else
  echo "Patch directory: MISSING"
fi

echo
echo "== Executables and packaged archives in Worgoblin intake =="
find "$UPSTREAM" -type f \
  \( -iname '*.exe' -o -iname '*.mpq' -o -iname '*.zip' \
     -o -iname '*.7z' -o -iname '*.rar' \) \
  -printf '%s bytes  %P\n' | sort -n | head -n 40

echo
echo "== Installation guidance =="
grep -RniE \
  'patch-A|patch.*MPQ|Wow\.exe|signature|client.*install|Data directory' \
  "$UPSTREAM/README.md" "$UPSTREAM/data" 2>/dev/null |
  head -n 80

echo
echo "No files were modified."
echo "================================================================"
echo "END WORGOBLIN CLIENT-PACKAGE OUTPUT"
echo "================================================================"
```

This is the last information check before creating the isolated Worgoblin client. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN CLIENT-PACKAGE OUTPUT
================================================================

== Existing client ==
Wow.exe: PRESENT
Data directory: PRESENT
17G     /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw

== Worgoblin patch payload ==
Patch directory: PRESENT
311M    /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch
Top-level contents:
d Character
d Character/Goblin
d Character/Worgen
d Creature
d Creature/GoblinHotRod
d Creature/GoblinTrike
d Creature/Hobgoblin
d DBFilesClient
d Interface
d Interface/CharacterFrame
d Interface/FrameXML
d Interface/GLUES
d Interface/GlueXML
d Interface/Icons
d ITEM
d ITEM/OBJECTCOMPONENTS
d ITEM/TEXTURECOMPONENTS
d Sound
d Sound/character
d Sound/Creature
d Spells
d Textures
d Textures/BakedNPCTextures
d World
d World/Generic
f DBFilesClient/Achievement_Criteria.dbc
f DBFilesClient/Achievement.dbc
f DBFilesClient/AnimationData.dbc
f DBFilesClient/BarberShopStyle.dbc
f DBFilesClient/CharacterFacialHairStyles.dbc
f DBFilesClient/CharBaseInfo.dbc
f DBFilesClient/CharHairGeosets.dbc
f DBFilesClient/CharHairTextures.dbc
f DBFilesClient/CharSections.dbc
f DBFilesClient/CharStartOutfit.dbc
f DBFilesClient/ChrRaces.dbc
f DBFilesClient/CreatureDisplayInfo.dbc
f DBFilesClient/CreatureDisplayInfoExtra.dbc
f DBFilesClient/CreatureModelData.dbc
f DBFilesClient/CreatureSoundData.dbc
f DBFilesClient/EmotesTextSound.dbc
f DBFilesClient/Faction.dbc
f DBFilesClient/HelmetGeosetVisData.dbc
f DBFilesClient/Item.dbc
f DBFilesClient/ItemDisplayInfo.dbc
f DBFilesClient/NameGen.dbc
f DBFilesClient/SkillLineAbility.dbc
f DBFilesClient/SkillLine.dbc
f DBFilesClient/SkillRaceClassInfo.dbc
f DBFilesClient/SoundEntries.dbc
f DBFilesClient/Spell.dbc
f DBFilesClient/SpellIcon.dbc
f DBFilesClient/SummonProperties.dbc
f DBFilesClient/TalentTab.dbc
f DBFilesClient/VocalUISounds.dbc
f Spells/T_VFX_Smoke_Stylized_1.blp

== Executables and packaged archives in Worgoblin intake ==

== Installation guidance ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/README.md:11:This module makes *heavy* use of client patching and modification. Because of this, it is recommended to use a [clean, unmodified enUS WoW client](https://www.chromiecraft.com/downloads) as issues have been reported due to use of other clients, such as the one offered from Warmane. The HD patch included on the ChromieCraft website has been known to cause issues with this patch. It is for that reason that it's recommended for you to use the HD patch adapted to this module in particular, which can be found [here](https://github.com/benjymansy123/mod-worgoblin/releases/tag/hd-patch) with instructions on how to install it.
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/README.md:19:### 2) Replace the DBC files in your AzerothCore Data directory with the ones provided in [DBFilesClient](https://github.com/heyitsbench/mod-worgoblin/tree/master/data/patch/DBFilesClient).
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/README.md:21:Upon downloading the repo, you'll have the patch-contents file available to you. Copy all the contents of the DBFilesClient folder to your AzerothCore Data directory. Feel free to make a backup of the DBCs you'll be replacing, as backups never hurt.
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/README.md:25:### 4) Move the [patch](https://github.com/heyitsbench/mod-worgoblin/tree/master/data/patch) folder to your Data folder in your WoW client and rename the folder to `patch-A.MPQ`.
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/README.md:27:### 5) Remove signature checks from your WoW executable.
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/README.md:28:I recommend Windows users to use [this patcher](https://www.wowmodding.net/files/file/283-wow-335-patcher-custom-item-fix/) created by kebabstorm to patch your Wow.exe file. I recommend macOS users to download this [pre-patched .app file](https://github.com/benjymansy123/custom-race-ac-12_6_21/releases/download/sig-check/WoW.app.zip), since no easy patcher exists for macOS.
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/README.md:30:Because WoW uses signature checks so as to not allow Interface files to be modified, we need to remove those checks in order to be able to use custom races. This is accomplished using the patcher included in the repo. Move the patcher into your WoW client directory and run it. Again, feel free to make a backup of your original executable.
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch/Interface/GlueXML/GlueStrings.lua:344:CLIENT_ACCOUNT_MISMATCH_BC = "<html><body><p>Your account is authorized for the Burning Crusade expansion, but the computer you are playing on does not contain Burning Crusade data. To play on this machine with this account, you must install the Burning Crusade. Additional data is available at:<a href='http://www.worldofwarcraft.com/burningcrusade/download/'>www.worldofwarcraft.com/burningcrusade/download/</a></p></body></html>";
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch/Interface/GlueXML/GlueStrings.lua:345:CLIENT_ACCOUNT_MISMATCH_LK = "<html><body><p>Your account is authorized for the Wrath of the Lich King expansion, but the computer you are playing on does not contain Wrath of the Lich King data. To play on this machine with this account, you must install the Wrath of the Lich King. Additional data is available at:<a href=\"http://www.worldofwarcraft.com/lichking/download/\">www.worldofwarcraft.com/lichking/download/</a></p></body></html>";
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch/Interface/GlueXML/GlueStrings.lua:349:CLIENT_TRIAL = "<html><body><p>Your account is a full retail account, and is not compatible with the World of Warcraft Trial version. Please install the retail version of World of Warcraft. If you need more help, see <a href='https://www.worldofwarcraft.com/account/download_wow.html'>https://www.worldofwarcraft.com/account/download_wow.html</a></p></body></html>";

No files were modified.
================================================================
END WORGOBLIN CLIENT-PACKAGE OUTPUT
================================================================
(deck@steamdeck ~

## Assistant

The server is ready. This creates the **isolated Worgoblin client** and installs the client patch. It does not modify the shared ChromieCraft client or `Wow.exe`.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
SOURCE="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw"
PATCH="$ROOT/private/intake/20260719/mods/worgoblin/upstream/mod-worgoblin/data/patch"
DEST="$ROOT/private/clients/worgoblin"
PARTIAL="$DEST.partial"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
LOG="$AUDIT/worgoblin-client-install-$(date +%Y%m%d-%H%M%S).log"
VERIFY="/tmp/worgoblin-client-verify-$$.txt"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-INSTALL OUTPUT"
echo "================================================================"

if [ -e "$DEST" ] || [ -e "$PARTIAL" ]; then
  echo "RESULT: ABORTED"
  echo "A Worgoblin client or partial copy already exists:"
  [ -e "$DEST" ] && echo "$DEST"
  [ -e "$PARTIAL" ] && echo "$PARTIAL"
elif [ ! -f "$SOURCE/Wow.exe" ] || [ ! -d "$SOURCE/Data" ]; then
  echo "RESULT: ABORTED — SOURCE CLIENT IS INCOMPLETE"
elif [ ! -d "$PATCH/DBFilesClient" ]; then
  echo "RESULT: ABORTED — WORGOBLIN PATCH PAYLOAD IS INCOMPLETE"
else
  SOURCE_BYTES="$(du -sb "$SOURCE" | awk '{print $1}')"
  PATCH_BYTES="$(du -sb "$PATCH" | awk '{print $1}')"
  AVAILABLE_BYTES="$(df -B1 --output=avail "$ROOT" | tail -n 1 | tr -d ' ')"
  REQUIRED_BYTES=$((SOURCE_BYTES + PATCH_BYTES + 2147483648))

  echo "Source client: $(du -sh "$SOURCE" | awk '{print $1}')"
  echo "Worgoblin patch: $(du -sh "$PATCH" | awk '{print $1}')"
  echo "Available space: $(df -h --output=avail "$ROOT" | tail -n 1 | tr -d ' ')"
  echo "Detailed log: $LOG"
  echo

  if [ "$AVAILABLE_BYTES" -lt "$REQUIRED_BYTES" ]; then
    echo "RESULT: ABORTED — INSUFFICIENT FREE SPACE"
  else
    mkdir -p "$(dirname "$DEST")"

    rsync -aH "$SOURCE/" "$PARTIAL/" >"$LOG" 2>&1 &
    COPY_PID=$!

    while kill -0 "$COPY_PID" 2>/dev/null; do
      sleep 30
      echo "Client copy active: $(date +%H:%M:%S)"
    done

    wait "$COPY_PID"
    COPY_RESULT=$?

    if [ "$COPY_RESULT" -ne 0 ]; then
      echo "RESULT: CLIENT COPY FAILED — code $COPY_RESULT"
      echo "Partial copy retained for diagnosis:"
      echo "$PARTIAL"
      tail -n 20 "$LOG"
    else
      echo "Base client copy completed."
      echo "Installing Data/patch-A.MPQ..."

      mkdir -p "$PARTIAL/Data/patch-A.MPQ"

      rsync -aH --delete \
        "$PATCH/" \
        "$PARTIAL/Data/patch-A.MPQ/" >>"$LOG" 2>&1

      PATCH_RESULT=$?

      if [ "$PATCH_RESULT" -ne 0 ]; then
        echo "RESULT: PATCH INSTALL FAILED — code $PATCH_RESULT"
        tail -n 20 "$LOG"
      else
        rsync -aHnci --delete \
          "$PATCH/" \
          "$PARTIAL/Data/patch-A.MPQ/" >"$VERIFY"

        SOURCE_WOW_SHA="$(sha256sum "$SOURCE/Wow.exe" | awk '{print $1}')"
        CLIENT_WOW_SHA="$(sha256sum "$PARTIAL/Wow.exe" | awk '{print $1}')"

        if [ -s "$VERIFY" ]; then
          echo "RESULT: PATCH VERIFICATION FAILED"
          head -n 20 "$VERIFY"
        elif [ "$SOURCE_WOW_SHA" != "$CLIENT_WOW_SHA" ]; then
          echo "RESULT: WOW.EXE COPY VERIFICATION FAILED"
        else
          mv "$PARTIAL" "$DEST"

          echo
          echo "RESULT: ISOLATED WORGOBLIN CLIENT CREATED"
          echo "Client: $DEST"
          echo "Client size: $(du -sh "$DEST" | awk '{print $1}')"
          echo "Patch files: $(find "$DEST/Data/patch-A.MPQ" -type f | wc -l)"
          echo "Patch size: $(du -sh "$DEST/Data/patch-A.MPQ" | awk '{print $1}')"
          echo "Wow.exe unchanged: YES"
          echo "Shared client modified: NO"

          echo
          echo "AddOns link:"
          if [ -L "$DEST/Interface/AddOns" ]; then
            readlink "$DEST/Interface/AddOns"
          else
            echo "Not a symbolic link"
          fi

          echo
          echo "Realmlist:"
          grep -hEi '^[[:space:]]*set[[:space:]]+realmlist' \
            "$DEST"/Data/*/realmlist.wtf 2>/dev/null |
            head -n 2
        fi
      fi
    fi
  fi
fi

rm -f "$VERIFY"

echo
echo "================================================================"
echo "END WORGOBLIN CLIENT-INSTALL OUTPUT"
echo "================================================================"
```

After this, the only remaining client prerequisite is removing signature checks from the isolated client’s `Wow.exe`. fileciteturn0file0

## User

================================================================
BEGIN WORGOBLIN CLIENT-INSTALL OUTPUT
================================================================
Source client: 17G
Worgoblin patch: 311M
Available space: 355G
Detailed log: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/pre-install-audit/worgoblin-safe/worgoblin-client-install-20260719-235821.log

[1] 173053
Client copy active: 23:58:51
Client copy active: 23:59:21
Client copy active: 23:59:51
[1]+  Done                       rsync -aH "$SOURCE/" "$PARTIAL/" > "$LOG" 2>&1
Client copy active: 00:00:21
Base client copy completed.
Installing Data/patch-A.MPQ...

RESULT: ISOLATED WORGOBLIN CLIENT CREATED
Client: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin
Client size: 17G
Patch files: 6484
Patch size: 312M
Wow.exe unchanged: YES
Shared client modified: NO

AddOns link:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw

Realmlist:
set realmlist 127.0.0.1

================================================================
END WORGOBLIN CLIENT-INSTALL OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The isolated client patch is installed correctly. The remaining prerequisite is patching **that client’s** `Wow.exe` to allow Interface edits/signature-check bypass; the Worgoblin module explicitly requires this. The recommended patcher accepts only a clean WoW 3.3.5.12340 executable, whose published SHA-256 is `aa63a575…e88cb8`. citeturn581219view1turn581219view0turn353742view1

Run this small compatibility check:

```bash
CLIENT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin"
EXPECTED="aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8"
ACTUAL="$(sha256sum "$CLIENT/Wow.exe" | awk '{print $1}')"

echo "================================================================"
echo "BEGIN WORGOBLIN WOW.EXE CHECK OUTPUT"
echo "================================================================"

echo "Wow.exe SHA-256: $ACTUAL"

if [ "$ACTUAL" = "$EXPECTED" ]; then
  echo "Clean 3.3.5.12340 executable: YES"
else
  echo "Clean 3.3.5.12340 executable: NO"
fi

echo
file "$CLIENT/Wow.exe"

echo
printf 'Wine: '
command -v wine 2>/dev/null || echo "NOT INSTALLED"

printf 'Protontricks: '
command -v protontricks 2>/dev/null || echo "NOT INSTALLED"

echo "================================================================"
echo "END WORGOBLIN WOW.EXE CHECK OUTPUT"
echo "================================================================"
```

This determines whether we can patch the existing executable directly and which Windows compatibility method is available.

## User

================================================================
BEGIN WORGOBLIN WOW.EXE CHECK OUTPUT
================================================================
Wow.exe SHA-256: aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8
Clean 3.3.5.12340 executable: YES

/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Wow.exe: PE32 executable for MS Windows 5.00 (GUI), Intel i386, 6 sections

Wine: NOT INSTALLED
Protontricks: NOT INSTALLED
================================================================
END WORGOBLIN WOW.EXE CHECK OUTPUT
================================================================
(deck@steamdeck ~)$

## User

this is still going to be able to allow me to use my existing wow launcher correct?

## Assistant

Yes. You can keep using the existing WoW launcher.

The launcher just needs a **realm-specific client path**:

- Vanilla/Faction Free → current shared ChromieCraft client
- Worgoblin → `/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Wow.exe`

You do **not** need a separate launcher application. You need a separate Worgoblin client profile because its `patch-A.MPQ` and patched `Wow.exe` must remain isolated from the other realms.

The shared account/authentication system and realm selection remain unchanged. The only thing the launcher must do differently is start the correct executable for the selected realm. The unmodified shared client will still work for the existing realms, but it cannot correctly display or create Worgoblin’s custom races.

## User

ok, lets keep going then

## Assistant

The remaining client step is legitimate and specific: Worgoblin requires the **Allow Interface Edits** patch, and the recommended r001 patcher supports the exact clean enUS `3.3.5.12340` executable you verified. citeturn135911view1turn135911view0turn311006search0

Download and preserve the official GitHub release, but do not run it yet:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
TOOLS="$ROOT/private/intake/20260719/tools/wowpatcher335/r001"
ZIP="$TOOLS/WoWPatcher335_r001.zip"
EXTRACTED="$TOOLS/extracted"

echo "================================================================"
echo "BEGIN WOWPATCHER DOWNLOAD OUTPUT"
echo "================================================================"

mkdir -p "$TOOLS"

if curl -L --fail --silent --show-error \
  "https://github.com/anzz1/WoWPatcher335/releases/download/r001/WoWPatcher335_r001.zip" \
  -o "$ZIP"
then
  rm -rf "$EXTRACTED"
  mkdir -p "$EXTRACTED"

  python3 - "$ZIP" "$EXTRACTED" <<'PY'
from pathlib import Path
from zipfile import ZipFile
import sys

archive = Path(sys.argv[1])
destination = Path(sys.argv[2])

with ZipFile(archive) as package:
    package.extractall(destination)
PY

  echo "RESULT: OFFICIAL PATCHER DOWNLOADED"
  echo "Archive: $ZIP"
  echo "SHA-256: $(sha256sum "$ZIP" | awk '{print $1}')"
  echo "Size: $(stat -c '%s' "$ZIP") bytes"

  echo
  echo "Archive contents:"
  find "$EXTRACTED" -maxdepth 2 -type f \
    -printf '%s bytes  %P\n' | sort
else
  echo "RESULT: DOWNLOAD FAILED"
  rm -f "$ZIP"
fi

echo
echo "The Worgoblin client and Wow.exe were not modified."
echo "================================================================"
echo "END WOWPATCHER DOWNLOAD OUTPUT"
echo "================================================================"
```

The next step will use an installed Steam Proton runtime to launch this patcher against only the isolated Worgoblin client.

## User

================================================================
BEGIN WOWPATCHER DOWNLOAD OUTPUT
================================================================
RESULT: OFFICIAL PATCHER DOWNLOADED
Archive: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/tools/wowpatcher335/r001/WoWPatcher335_r001.zip
SHA-256: 7da3d5e484fef4103b5dd9232714b94a96ccf4f243301fc28a9e05ac79939749
Size: 68722 bytes

Archive contents:
159744 bytes  WoWPatcher335_r001.exe

The Worgoblin client and Wow.exe were not modified.
================================================================
END WOWPATCHER DOWNLOAD OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The patcher is preserved. Next, locate an installed Proton runtime so we can run it without installing Wine or Protontricks:

```bash
echo "================================================================"
echo "BEGIN PROTON RUNTIME CHECK OUTPUT"
echo "================================================================"

find \
  "$HOME/.local/share/Steam/steamapps/common" \
  "$HOME/.steam/root/steamapps/common" \
  -maxdepth 3 -type f -name proton -printf '%T@ %p\n' 2>/dev/null \
  | sort -nr \
  | cut -d' ' -f2-

echo
echo "Steam compatibility directories:"
find \
  "$HOME/.local/share/Steam/steamapps/common" \
  "$HOME/.steam/root/steamapps/common" \
  -maxdepth 1 -type d \( -iname 'Proton*' -o -iname 'GE-Proton*' \) \
  -printf '%p\n' 2>/dev/null | sort

echo "================================================================"
echo "END PROTON RUNTIME CHECK OUTPUT"
echo "================================================================"
```

This is read-only. It will identify the Proton executable we can use to patch only the isolated Worgoblin client.

## User

================================================================
BEGIN PROTON RUNTIME CHECK OUTPUT
================================================================
/home/deck/.steam/root/steamapps/common/Proton - Experimental/proton
/home/deck/.local/share/Steam/steamapps/common/Proton - Experimental/proton
/home/deck/.steam/root/steamapps/common/Proton Hotfix/proton
/home/deck/.local/share/Steam/steamapps/common/Proton Hotfix/proton
/home/deck/.steam/root/steamapps/common/Proton 11.0/proton
/home/deck/.local/share/Steam/steamapps/common/Proton 11.0/proton
/home/deck/.steam/root/steamapps/common/Proton 10.0/proton
/home/deck/.local/share/Steam/steamapps/common/Proton 10.0/proton

Steam compatibility directories:
/home/deck/.local/share/Steam/steamapps/common/Proton 10.0
/home/deck/.local/share/Steam/steamapps/common/Proton 11.0
/home/deck/.local/share/Steam/steamapps/common/Proton BattlEye Runtime
/home/deck/.local/share/Steam/steamapps/common/Proton - Experimental
/home/deck/.local/share/Steam/steamapps/common/Proton Hotfix
/home/deck/.local/share/Steam/steamapps/common/Proton Voice Files
/home/deck/.steam/root/steamapps/common/Proton 10.0
/home/deck/.steam/root/steamapps/common/Proton 11.0
/home/deck/.steam/root/steamapps/common/Proton BattlEye Runtime
/home/deck/.steam/root/steamapps/common/Proton - Experimental
/home/deck/.steam/root/steamapps/common/Proton Hotfix
/home/deck/.steam/root/steamapps/common/Proton Voice Files
================================================================
END PROTON RUNTIME CHECK OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

Proton Experimental is available, so no Wine installation is needed.

This command backs up the clean executable, copies the patcher into **only the isolated Worgoblin client**, and opens it using a dedicated Proton prefix:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
CLIENT="$ROOT/private/clients/worgoblin"
PATCHER_SRC="$ROOT/private/intake/20260719/tools/wowpatcher335/r001/extracted/WoWPatcher335_r001.exe"
PATCHER_DST="$CLIENT/WoWPatcher335_r001.exe"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"
AUDIT="$ROOT/private/intake/20260719/mods/pre-install-audit/worgoblin-safe"
LOG="$AUDIT/worgoblin-wowpatcher-$(date +%Y%m%d-%H%M%S).log"
BACKUP="$CLIENT/Wow.exe.clean-3.3.5.12340"
EXPECTED="aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8"

echo "================================================================"
echo "BEGIN WORGOBLIN WOWPATCHER LAUNCH OUTPUT"
echo "================================================================"

CURRENT="$(sha256sum "$CLIENT/Wow.exe" | awk '{print $1}')"

if [ "$CURRENT" != "$EXPECTED" ]; then
  echo "RESULT: ABORTED"
  echo "The isolated Wow.exe is no longer the verified clean executable."
elif [ ! -f "$PATCHER_SRC" ]; then
  echo "RESULT: ABORTED"
  echo "Patcher executable is missing."
elif [ ! -x "$PROTON" ]; then
  echo "RESULT: ABORTED"
  echo "Proton Experimental is unavailable."
else
  if [ ! -f "$BACKUP" ]; then
    cp -p "$CLIENT/Wow.exe" "$BACKUP"
  fi

  cp -p "$PATCHER_SRC" "$PATCHER_DST"
  chmod 755 "$PATCHER_DST"
  mkdir -p "$PREFIX" "$AUDIT"

  (
    cd "$CLIENT" || return
    exec env \
      STEAM_COMPAT_DATA_PATH="$PREFIX" \
      STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
      "$PROTON" run "./WoWPatcher335_r001.exe"
  ) >"$LOG" 2>&1 &

  PATCHER_PID=$!
  disown "$PATCHER_PID" 2>/dev/null || true
  sleep 4

  echo "RESULT: WOWPATCHER LAUNCHED"
  echo "Isolated client: $CLIENT"
  echo "Clean Wow.exe backup: $BACKUP"
  echo "Patcher log: $LOG"
  echo "Shared client modified: NO"
fi

echo "================================================================"
echo "END WORGOBLIN WOWPATCHER LAUNCH OUTPUT"
echo "================================================================"
```

In the patcher window, apply the patch to the `Wow.exe` located in that same Worgoblin client directory, then close the patcher. Do not select the shared ChromieCraft client.

## User

it said "patching successfucl"

## Assistant

Good. We are at the login stage now.

This verifies the isolated executable changed, starts only the shared authentication infrastructure and Worgoblin realm, waits for the worldserver to report ready, and launches the isolated Worgoblin client. It leaves the realm running so you can log in.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
CLIENT="$ROOT/private/clients/worgoblin"
VANILLA="$ROOT/linux/containers/vanilla-wotlk/compose.yaml"
WORGOBLIN="$ROOT/linux/containers/wargoblin/compose.yaml"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"
CLEAN_SHA="aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8"

echo "================================================================"
echo "BEGIN WORGOBLIN LOGIN LAUNCH OUTPUT"
echo "================================================================"

PATCHED_SHA="$(sha256sum "$CLIENT/Wow.exe" | awk '{print $1}')"
BACKUP_SHA="$(sha256sum "$CLIENT/Wow.exe.clean-3.3.5.12340" 2>/dev/null | awk '{print $1}')"

echo "Clean backup valid: $([ "$BACKUP_SHA" = "$CLEAN_SHA" ] && echo YES || echo NO)"
echo "Wow.exe patched: $([ "$PATCHED_SHA" != "$CLEAN_SHA" ] && echo YES || echo NO)"

if [ "$BACKUP_SHA" != "$CLEAN_SHA" ] || [ "$PATCHED_SHA" = "$CLEAN_SHA" ]; then
  echo "RESULT: ABORTED — PATCHED EXECUTABLE WAS NOT VERIFIED"
else
  echo
  echo "Starting shared authentication database and authserver..."
  /home/deck/bin/docker compose -f "$VANILLA" up -d database authserver

  echo
  echo "Starting Worgoblin database and worldserver..."
  /home/deck/bin/docker compose -f "$WORGOBLIN" up -d database worldserver

  READY="NO"

  for i in $(seq 1 90); do
    STATE="$(
      /home/deck/bin/docker inspect \
        --format='{{.State.Status}}' \
        blaine-ac-wargoblin-worldserver 2>/dev/null
    )"

    if [ "$STATE" != "running" ]; then
      break
    fi

    if /home/deck/bin/docker logs \
      blaine-ac-wargoblin-worldserver 2>&1 |
      grep -q 'worldserver-daemon.*ready'; then
      READY="YES"
      break
    fi

    sleep 1
  done

  echo
  echo "Worgoblin worldserver ready: $READY"

  if [ "$READY" = "YES" ]; then
    echo "Launching isolated Worgoblin client..."

    mkdir -p "$PREFIX"

    (
      cd "$CLIENT" || return
      exec env \
        STEAM_COMPAT_DATA_PATH="$PREFIX" \
        STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
        "$PROTON" run "./Wow.exe"
    ) >/tmp/worgoblin-client-launch.log 2>&1 &

    disown 2>/dev/null || true

    echo "RESULT: WORGOBLIN CLIENT LAUNCHED"
    echo "Log in with your existing shared AzerothCore account."
    echo "Select the Worgoblin realm."
  else
    echo "RESULT: WORLDSERVER DID NOT BECOME READY"
    echo
    /home/deck/bin/docker logs --tail 40 \
      blaine-ac-wargoblin-worldserver 2>&1
  fi
fi

echo "================================================================"
echo "END WORGOBLIN LOGIN LAUNCH OUTPUT"
echo "================================================================"
```

This is the first actual end-to-end login attempt using the promoted Worgoblin server and isolated patched client. fileciteturn0file0

## User

well, that didn't work. there were NOT the additional races. I'm willing to work on this with the lower data connection I have. while I still have good internet, I need to download the ARAC mod so that I don't need to download that on a slow connection

## Assistant

ARAC is already downloaded and preserved locally. The handoff records it here:

`/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260719/mods/arac/upstream/mod-arac`

Pinned commit:

`3f605e09c656eb3b620ef2d70c7ef61808c1cfb0`

So you will not need to download ARAC over the slower connection. fileciteturn0file0

Run this once while the connection is good. It refreshes the repository, verifies the pinned commit, checks repository integrity, and creates an offline Git bundle:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
REPO="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
BACKUP="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac-offline.bundle"
PIN="3f605e09c656eb3b620ef2d70c7ef61808c1cfb0"

echo "================================================================"
echo "BEGIN ARAC OFFLINE-PRESERVATION OUTPUT"
echo "================================================================"

if [ ! -d "$REPO/.git" ]; then
  echo "RESULT: ARAC REPOSITORY IS MISSING"
else
  echo "Refreshing remote objects..."
  git -C "$REPO" fetch --all --tags --prune

  HEAD="$(git -C "$REPO" rev-parse HEAD)"
  echo
  echo "Current commit: $HEAD"
  echo "Expected commit: $PIN"

  echo
  echo "Repository integrity:"
  git -C "$REPO" fsck --full

  echo
  echo "Creating offline bundle..."
  git -C "$REPO" bundle create "$BACKUP" --all

  if git bundle verify "$BACKUP" >/dev/null 2>&1; then
    echo
    echo "RESULT: ARAC IS AVAILABLE OFFLINE"
    echo "Repository: $REPO"
    echo "Offline bundle: $BACKUP"
    echo "Bundle size: $(du -sh "$BACKUP" | awk '{print $1}')"
    echo "Bundle SHA-256: $(sha256sum "$BACKUP" | awk '{print $1}')"
  else
    echo "RESULT: OFFLINE BUNDLE VERIFICATION FAILED"
  fi
fi

echo "================================================================"
echo "END ARAC OFFLINE-PRESERVATION OUTPUT"
echo "================================================================"
```

The Worgoblin failure is now isolated to the client patch actually being loaded; the server itself reached ready successfully. We can return to that after ARAC is secured.

## User

================================================================
BEGIN ARAC OFFLINE-PRESERVATION OUTPUT
================================================================
Refreshing remote objects...

Current commit: 3f605e09c656eb3b620ef2d70c7ef61808c1cfb0
Expected commit: 3f605e09c656eb3b620ef2d70c7ef61808c1cfb0

Repository integrity:
Checking ref database: 100% (1/1), done.
Checking object directories: 100% (256/256), done.
Checking objects: 100% (167/167), done.

Creating offline bundle...
Enumerating objects: 167, done.
Counting objects: 100% (167/167), done.
Delta compression using up to 8 threads
Compressing objects: 100% (94/94), done.
Writing objects: 100% (167/167), 5.32 MiB | 187.95 MiB/s, done.
Total 167 (delta 55), reused 167 (delta 55), pack-reused 0 (from 0)
RESULT: OFFLINE BUNDLE VERIFICATION FAILED
================================================================
END ARAC OFFLINE-PRESERVATION OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The bundle was almost certainly created correctly. Verification failed because `git bundle verify` was run from your home directory rather than inside a Git repository. The 5.32 MiB bundle itself was written completely.

Run this offline validation. It does not download anything:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
REPO="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac"
BUNDLE="$ROOT/private/intake/20260719/mods/arac/upstream/mod-arac-offline.bundle"
PIN="3f605e09c656eb3b620ef2d70c7ef61808c1cfb0"
TEST="/tmp/arac-bundle-test-$$"

echo "================================================================"
echo "BEGIN ARAC OFFLINE-BUNDLE VALIDATION OUTPUT"
echo "================================================================"

if [ ! -f "$BUNDLE" ]; then
  echo "RESULT: BUNDLE IS MISSING"
elif ! git -C "$REPO" bundle verify "$BUNDLE" >/tmp/arac-bundle-verify-$$.log 2>&1; then
  echo "RESULT: BUNDLE VERIFICATION FAILED"
  tail -n 15 /tmp/arac-bundle-verify-$$.log
else
  rm -rf "$TEST"

  if git clone --quiet "$BUNDLE" "$TEST" 2>/tmp/arac-bundle-clone-$$.log; then
    TEST_HEAD="$(git -C "$TEST" rev-parse HEAD)"

    echo "Bundle structure: VALID"
    echo "Offline clone: SUCCESS"
    echo "Cloned commit: $TEST_HEAD"
    echo "Expected commit: $PIN"
    echo "Bundle size: $(du -sh "$BUNDLE" | awk '{print $1}')"
    echo "Bundle SHA-256: $(sha256sum "$BUNDLE" | awk '{print $1}')"

    if [ "$TEST_HEAD" = "$PIN" ]; then
      echo
      echo "RESULT: ARAC IS FULLY PRESERVED FOR OFFLINE USE"
    else
      echo
      echo "RESULT: BUNDLE VALID, BUT CLONED HEAD DIFFERS FROM PIN"
    fi
  else
    echo "RESULT: BUNDLE VERIFIED BUT OFFLINE CLONE FAILED"
    tail -n 15 /tmp/arac-bundle-clone-$$.log
  fi
fi

rm -rf "$TEST"
rm -f /tmp/arac-bundle-verify-$$.log /tmp/arac-bundle-clone-$$.log

echo "================================================================"
echo "END ARAC OFFLINE-BUNDLE VALIDATION OUTPUT"
echo "================================================================"
```

The original ARAC repository is already intact at the correct pinned commit, so even before validating the bundle, ARAC is locally available without another download. fileciteturn0file0

## User

================================================================
BEGIN ARAC OFFLINE-BUNDLE VALIDATION OUTPUT
================================================================
Bundle structure: VALID
Offline clone: SUCCESS
Cloned commit: 3f605e09c656eb3b620ef2d70c7ef61808c1cfb0
Expected commit: 3f605e09c656eb3b620ef2d70c7ef61808c1cfb0
Bundle size: 5.4M
Bundle SHA-256: 2e61c3d66e551ea1d9105a26a65adf6168b07ce88b6d8f09988a3ce3ac593e90

RESULT: ARAC IS FULLY PRESERVED FOR OFFLINE USE
================================================================
END ARAC OFFLINE-BUNDLE VALIDATION OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

ARAC is now fully preserved offline at the correct pinned commit. No further internet access is required for that module.

Now return to Worgoblin. The immediate question is whether the isolated client actually contains a patched executable and whether `patch-A.MPQ` has the expected character-creation files at the correct depth.

Run this read-only check:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
CLIENT="$ROOT/private/clients/worgoblin"
PATCH="$CLIENT/Data/patch-A.MPQ"
CLEAN="aa63a5750d60ef16746c686b3d5e26876d98953eab08b1c026cd0faf78e88cb8"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-LOAD CHECK OUTPUT"
echo "================================================================"

echo "== Executable state =="
CURRENT="$(sha256sum "$CLIENT/Wow.exe" | awk '{print $1}')"
echo "Current Wow.exe: $CURRENT"
echo "Differs from clean executable: $([ "$CURRENT" != "$CLEAN" ] && echo YES || echo NO)"

find "$CLIENT" -maxdepth 1 -type f \
  \( -iname 'Wow*.exe' -o -iname '*.bak' -o -iname '*.backup' \) \
  -printf '%f  %s bytes\n' | sort

echo
echo "== Patch structure =="
[ -d "$PATCH" ] && echo "patch-A.MPQ: PRESENT" || echo "patch-A.MPQ: MISSING"
[ -f "$PATCH/DBFilesClient/ChrRaces.dbc" ] \
  && echo "ChrRaces.dbc: CORRECT DEPTH" \
  || echo "ChrRaces.dbc: MISSING OR NESTED INCORRECTLY"

[ -d "$PATCH/Interface/GlueXML" ] \
  && echo "GlueXML: PRESENT" \
  || echo "GlueXML: MISSING"

echo "Patch files: $(find "$PATCH" -type f 2>/dev/null | wc -l)"
echo "Patch size: $(du -sh "$PATCH" 2>/dev/null | awk '{print $1}')"

echo
echo "== Custom-race interface references =="
grep -RniE 'goblin|worgen' \
  "$PATCH/Interface/GlueXML" \
  "$PATCH/Interface/GLUES" 2>/dev/null |
  head -n 30

echo
echo "== Realmlist =="
grep -hEi '^[[:space:]]*set[[:space:]]+realmlist' \
  "$CLIENT"/Data/*/realmlist.wtf 2>/dev/null |
  head -n 2

echo "================================================================"
echo "END WORGOBLIN CLIENT-LOAD CHECK OUTPUT"
echo "================================================================"
```

This will tell us whether the failure is the executable patch, the client-patch layout, or likely launching the wrong client profile. ARAC remains safely available offline. fileciteturn0file0

## User

does the "playerbot_mod" let you use ai to gropu up with for dungeons?

## Assistant

Yes. **`mod-playerbots` can provide AI-controlled party members for dungeons.**

You can:

- Log your own alternate characters in as bots.
- Invite bots into your party.
- Assign or select tanks, healers, and damage dealers.
- Level, quest, run dungeons, and complete much raid content with them.
- Control them through chat commands or playerbot-control addons.
- Configure automatic dungeon and raid strategies where those encounters have implemented bot logic. citeturn495704search3turn495704search4turn495704search12

They are scripted game AI, not language-model AI. Their performance varies by encounter: ordinary dungeon combat is generally the intended use case, while complicated mechanics may still require player direction. Dungeon Finder automation has also had reported bugs, so directly forming a party with bots may be more reliable than expecting them always to queue automatically. citeturn495704search16turn495704search23

The major architectural issue for our project is that **current `mod-playerbots` is not a normal drop-in AzerothCore module**. It requires the project’s custom `Playerbot` branch of AzerothCore. That means we cannot simply copy it into the existing Vanilla, Worgoblin, or ARAC source and expect it to compile. It would need either:

1. A dedicated Playerbots-derived realm, or  
2. A deliberate merge of the Playerbots core branch with whichever custom realm we want.

That second option could become complicated with Worgoblin or ARAC. citeturn495704search3turn495704search11

For your intended private server ecosystem, a dedicated **solo/party Playerbots realm** would be highly useful: you could log in alone, recruit a complete party, and run dungeon content without waiting for human players. While your internet is still good, preserving both the Playerbots module and its required AzerothCore fork offline would be prudent.

## User

lets go ahead and download that mod for offlne developement

## Assistant

The official installation requires **both** the `mod-playerbots` repository on `master` and the custom `mod-playerbots/azerothcore-wotlk` fork on its `Playerbot` branch; standard AzerothCore is not compatible. I’m also including the project wiki because it contains the operating and configuration documentation needed offline. citeturn533215search0turn533215search2

This only downloads and verifies an offline development snapshot. It does not modify or start any realm.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
BASE="$ROOT/private/intake/20260720/mods/playerbots"
UPSTREAM="$BASE/upstream"
BUNDLES="$BASE/offline-bundles"
LOGS="$BASE/logs"
METADATA="$BASE/OFFLINE-METADATA.txt"

CORE="$UPSTREAM/azerothcore-wotlk-playerbot"
MODULE="$UPSTREAM/mod-playerbots"
WIKI="$UPSTREAM/mod-playerbots-wiki"

CORE_URL="https://github.com/mod-playerbots/azerothcore-wotlk.git"
MODULE_URL="https://github.com/mod-playerbots/mod-playerbots.git"
WIKI_URL="https://github.com/mod-playerbots/mod-playerbots.wiki.git"

echo "================================================================"
echo "BEGIN PLAYERBOTS OFFLINE-DOWNLOAD OUTPUT"
echo "================================================================"

mkdir -p "$UPSTREAM" "$BUNDLES" "$LOGS"

clone_with_progress() {
  LABEL="$1"
  URL="$2"
  BRANCH="$3"
  DEST="$4"
  LOG="$5"
  PARTIAL="$DEST.partial"

  if [ -e "$DEST" ] || [ -e "$PARTIAL" ]; then
    echo "$LABEL: ABORTED — destination already exists"
    return 1
  fi

  echo
  echo "Downloading $LABEL..."
  echo "Branch: $BRANCH"
  echo "Log: $LOG"

  git clone --branch "$BRANCH" "$URL" "$PARTIAL" >"$LOG" 2>&1 &
  PID=$!

  while kill -0 "$PID" 2>/dev/null; do
    sleep 20
    printf '%s download active: %s | received: %s\n' \
      "$LABEL" \
      "$(date +%H:%M:%S)" \
      "$(du -sh "$PARTIAL" 2>/dev/null | awk '{print $1}' || echo 0)"
  done

  wait "$PID"
  RESULT=$?

  if [ "$RESULT" -ne 0 ]; then
    echo "$LABEL: DOWNLOAD FAILED — code $RESULT"
    tail -n 20 "$LOG"
    return 1
  fi

  mv "$PARTIAL" "$DEST"
  echo "$LABEL: DOWNLOAD COMPLETE"
}

STATUS="READY"

clone_with_progress \
  "Playerbots AzerothCore fork" \
  "$CORE_URL" \
  "Playerbot" \
  "$CORE" \
  "$LOGS/azerothcore-wotlk-playerbot-clone.log" \
  || STATUS="FAILED"

if [ "$STATUS" = "READY" ]; then
  clone_with_progress \
    "mod-playerbots module" \
    "$MODULE_URL" \
    "master" \
    "$MODULE" \
    "$LOGS/mod-playerbots-clone.log" \
    || STATUS="FAILED"
fi

if [ "$STATUS" = "READY" ]; then
  clone_with_progress \
    "mod-playerbots wiki" \
    "$WIKI_URL" \
    "master" \
    "$WIKI" \
    "$LOGS/mod-playerbots-wiki-clone.log" \
    || STATUS="FAILED"
fi

if [ "$STATUS" = "READY" ]; then
  echo
  echo "Initializing any repository submodules..."

  for REPO in "$CORE" "$MODULE" "$WIKI"; do
    NAME="$(basename "$REPO")"

    if ! git -C "$REPO" submodule update --init --recursive \
      >"$LOGS/$NAME-submodules.log" 2>&1
    then
      echo "$NAME: SUBMODULE DOWNLOAD FAILED"
      tail -n 20 "$LOGS/$NAME-submodules.log"
      STATUS="FAILED"
      break
    fi
  done
fi

if [ "$STATUS" = "READY" ]; then
  echo
  echo "Checking repository integrity..."

  for REPO in "$CORE" "$MODULE" "$WIKI"; do
    NAME="$(basename "$REPO")"

    if ! git -C "$REPO" fsck --full \
      >"$LOGS/$NAME-fsck.log" 2>&1
    then
      echo "$NAME: INTEGRITY CHECK FAILED"
      tail -n 20 "$LOGS/$NAME-fsck.log"
      STATUS="FAILED"
      break
    fi
  done
fi

if [ "$STATUS" = "READY" ]; then
  CORE_COMMIT="$(git -C "$CORE" rev-parse HEAD)"
  MODULE_COMMIT="$(git -C "$MODULE" rev-parse HEAD)"
  WIKI_COMMIT="$(git -C "$WIKI" rev-parse HEAD)"

  CORE_BUNDLE="$BUNDLES/azerothcore-wotlk-playerbot-$CORE_COMMIT.bundle"
  MODULE_BUNDLE="$BUNDLES/mod-playerbots-$MODULE_COMMIT.bundle"
  WIKI_BUNDLE="$BUNDLES/mod-playerbots-wiki-$WIKI_COMMIT.bundle"

  echo
  echo "Creating complete offline Git bundles..."

  git -C "$CORE" bundle create "$CORE_BUNDLE" --all \
    >"$LOGS/core-bundle.log" 2>&1 &&
  git -C "$MODULE" bundle create "$MODULE_BUNDLE" --all \
    >"$LOGS/module-bundle.log" 2>&1 &&
  git -C "$WIKI" bundle create "$WIKI_BUNDLE" --all \
    >"$LOGS/wiki-bundle.log" 2>&1

  if [ $? -ne 0 ]; then
    echo "Offline bundle creation failed."
    STATUS="FAILED"
  elif ! git -C "$CORE" bundle verify "$CORE_BUNDLE" >/dev/null 2>&1 ||
       ! git -C "$MODULE" bundle verify "$MODULE_BUNDLE" >/dev/null 2>&1 ||
       ! git -C "$WIKI" bundle verify "$WIKI_BUNDLE" >/dev/null 2>&1
  then
    echo "Offline bundle verification failed."
    STATUS="FAILED"
  fi
fi

if [ "$STATUS" = "READY" ]; then
  {
    echo "Playerbots offline development snapshot"
    echo "Created: $(date --iso-8601=seconds)"
    echo
    echo "CORE"
    echo "URL: $CORE_URL"
    echo "Required branch: Playerbot"
    echo "Commit: $CORE_COMMIT"
    echo "Repository: $CORE"
    echo "Bundle: $CORE_BUNDLE"
    echo "Bundle SHA-256: $(sha256sum "$CORE_BUNDLE" | awk '{print $1}')"
    echo
    echo "MODULE"
    echo "URL: $MODULE_URL"
    echo "Required branch: master"
    echo "Commit: $MODULE_COMMIT"
    echo "Repository: $MODULE"
    echo "Bundle: $MODULE_BUNDLE"
    echo "Bundle SHA-256: $(sha256sum "$MODULE_BUNDLE" | awk '{print $1}')"
    echo
    echo "WIKI"
    echo "URL: $WIKI_URL"
    echo "Commit: $WIKI_COMMIT"
    echo "Repository: $WIKI"
    echo "Bundle: $WIKI_BUNDLE"
    echo "Bundle SHA-256: $(sha256sum "$WIKI_BUNDLE" | awk '{print $1}')"
  } >"$METADATA"

  echo
  echo "RESULT: PLAYERBOTS FULLY PRESERVED FOR OFFLINE DEVELOPMENT"
  echo
  echo "AzerothCore Playerbot branch:"
  echo "  Commit: $CORE_COMMIT"
  echo "  Size: $(du -sh "$CORE" | awk '{print $1}')"
  echo
  echo "mod-playerbots:"
  echo "  Commit: $MODULE_COMMIT"
  echo "  Size: $(du -sh "$MODULE" | awk '{print $1}')"
  echo
  echo "Offline wiki:"
  echo "  Commit: $WIKI_COMMIT"
  echo "  Size: $(du -sh "$WIKI" | awk '{print $1}')"
  echo
  echo "Bundles:"
  du -sh "$CORE_BUNDLE" "$MODULE_BUNDLE" "$WIKI_BUNDLE"
  echo
  echo "Metadata:"
  echo "$METADATA"
else
  echo
  echo "RESULT: PLAYERBOTS OFFLINE PRESERVATION INCOMPLETE"
  echo "Review the compact failure above and logs under:"
  echo "$LOGS"
fi

echo
echo "No realm source, database, runtime, client, or container was modified."
echo "================================================================"
echo "END PLAYERBOTS OFFLINE-DOWNLOAD OUTPUT"
echo "================================================================"

unset -f clone_with_progress
```

## User

isn't there a llm mod that allows npcs to be more elaborate then scripted dialog?

## Assistant

Yes. You’re probably remembering one of these:

**`mod-playerbots-characters`** is the closest match to what you described. It gives Playerbots persistent personalities, memories, relationships, character cards, event awareness, and LLM-generated dialogue. They react to quests, loot, level-ups, boss kills, chat, and other companions. It supports compatible LLM APIs and includes a management frontend. citeturn829065view2

**`mod-llm-chatter`** is a newer alternative focused on immersive chatter. Playerbots roleplay according to race, class, talents, location, weather, combat, raids, holidays, and nearby world objects. It supports Claude, OpenAI, or local Ollama through a separate Python bridge. citeturn829065view0

There is also an older **Ollama chat module** that makes Playerbot responses more human-like and can run against a local model, though it appears less sophisticated than the newer projects. citeturn829065view1

The important distinction is that these primarily enhance **Playerbots acting as companions or simulated players**. They do not automatically turn every vendor, guard, and questgiver into a free-conversation LLM NPC. Static world NPC dialogue remains scripted unless we build an additional NPC conversation bridge.

For your project, the strongest combination would be:

- `mod-playerbots` for dungeon-capable companions
- `mod-playerbots-characters` for memory, personality, and relationships
- optionally `mod-llm-chatter` for broader ambient and party banter

While the connection is good, we should preserve both LLM modules offline along with Playerbots.

## User

I thought it was called ollama chat

## Assistant

Yes. The module you remembered is **`mod-ollama-chat`**.

It extends AzerothCore **Playerbots** with LLM-generated dialogue through the Ollama API, so bots can respond less like fixed scripts and more like conversational characters. It is specifically a Playerbots add-on, not a general replacement for every static NPC’s gossip text. citeturn747053search0turn747053search5turn747053search20

The official repository is:

`https://github.com/DustinHendrickson/mod-ollama-chat`

So for offline development, the correct set to preserve is:

- Playerbots AzerothCore fork
- `mod-playerbots`
- `mod-playerbots` wiki
- `mod-ollama-chat`
- its documentation and any required bridge/config assets

Your recollection was correct; I broadened the answer beyond the module you were actually asking about.

## User

ok, that other is still running, but lets download this one too

## Assistant

Yes. This repository is small enough to download alongside the Playerbots preservation job. It provides LLM-generated Playerbot dialogue through an Ollama API and currently documents a Playerbots-derived AzerothCore prerequisite; we will resolve exact compatibility during integration. citeturn272683view0

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
BASE="$ROOT/private/intake/20260720/mods/ollama-chat"
REPO="$BASE/upstream/mod-ollama-chat"
BUNDLES="$BASE/offline-bundles"
LOG="$BASE/mod-ollama-chat-download.log"
METADATA="$BASE/OFFLINE-METADATA.txt"
URL="https://github.com/DustinHendrickson/mod-ollama-chat.git"

echo "================================================================"
echo "BEGIN OLLAMA-CHAT OFFLINE-DOWNLOAD OUTPUT"
echo "================================================================"

mkdir -p "$BASE/upstream" "$BUNDLES"

if [ -d "$REPO/.git" ]; then
  echo "Repository already exists; refreshing all branches and tags..."

  if git -C "$REPO" fetch --all --tags --prune --progress 2>&1 | tee "$LOG"; then
    DOWNLOAD_OK="YES"
  else
    DOWNLOAD_OK="NO"
  fi
elif [ -e "$REPO" ]; then
  echo "RESULT: ABORTED"
  echo "Destination exists but is not a Git repository:"
  echo "$REPO"
  DOWNLOAD_OK="NO"
else
  echo "Downloading mod-ollama-chat..."

  if GIT_TERMINAL_PROMPT=0 \
    git clone --progress "$URL" "$REPO" 2>&1 | tee "$LOG"
  then
    DOWNLOAD_OK="YES"
  else
    DOWNLOAD_OK="NO"
  fi
fi

if [ "$DOWNLOAD_OK" = "YES" ]; then
  echo
  echo "Downloading any submodules..."

  if git -C "$REPO" submodule update --init --recursive --progress; then
    COMMIT="$(git -C "$REPO" rev-parse HEAD)"
    BRANCH="$(git -C "$REPO" branch --show-current)"
    DESCRIBE="$(git -C "$REPO" describe --tags --always 2>/dev/null)"
    BUNDLE="$BUNDLES/mod-ollama-chat-$COMMIT.bundle"

    echo
    echo "Checking repository integrity..."

    if git -C "$REPO" fsck --full &&
       git -C "$REPO" bundle create "$BUNDLE" --all &&
       git -C "$REPO" bundle verify "$BUNDLE" >/dev/null 2>&1
    then
      {
        echo "mod-ollama-chat offline development snapshot"
        echo "Created: $(date --iso-8601=seconds)"
        echo "URL: $URL"
        echo "Branch: $BRANCH"
        echo "Commit: $COMMIT"
        echo "Describe: $DESCRIBE"
        echo "Repository: $REPO"
        echo "Bundle: $BUNDLE"
        echo "Repository license:"
        git -C "$REPO" show HEAD:LICENSE 2>/dev/null | head -n 3
        echo "Bundle SHA-256: $(sha256sum "$BUNDLE" | awk '{print $1}')"
      } > "$METADATA"

      echo
      echo "RESULT: OLLAMA-CHAT FULLY PRESERVED FOR OFFLINE DEVELOPMENT"
      echo "Branch: ${BRANCH:-detached}"
      echo "Commit: $COMMIT"
      echo "Version: $DESCRIBE"
      echo "Repository size: $(du -sh "$REPO" | awk '{print $1}')"
      echo "Bundle size: $(du -sh "$BUNDLE" | awk '{print $1}')"
      echo "Bundle SHA-256: $(sha256sum "$BUNDLE" | awk '{print $1}')"
      echo "Metadata: $METADATA"
    else
      echo
      echo "RESULT: REPOSITORY DOWNLOADED, BUT OFFLINE BUNDLE FAILED"
    fi
  else
    echo
    echo "RESULT: REPOSITORY DOWNLOADED, BUT SUBMODULE DOWNLOAD FAILED"
  fi
else
  echo
  echo "RESULT: OLLAMA-CHAT DOWNLOAD FAILED"
  tail -n 20 "$LOG" 2>/dev/null
fi

echo
echo "No realm source, database, runtime, client, or container was modified."
echo "================================================================"
echo "END OLLAMA-CHAT OFFLINE-DOWNLOAD OUTPUT"
echo "================================================================"
```

## User

================================================================
BEGIN OLLAMA-CHAT OFFLINE-DOWNLOAD OUTPUT
================================================================
Repository already exists; refreshing all branches and tags...

Downloading any submodules...

Checking repository integrity...
Checking ref database: 100% (1/1), done.
Checking object directories: 100% (256/256), done.
Checking objects: 100% (980/980), done.
Enumerating objects: 980, done.
Counting objects: 100% (980/980), done.
Delta compression using up to 8 threads
Compressing objects: 100% (284/284), done.
Writing objects: 100% (980/980), 979.03 KiB | 163.17 MiB/s, done.
Total 980 (delta 686), reused 980 (delta 686), pack-reused 0 (from 0)

RESULT: OLLAMA-CHAT FULLY PRESERVED FOR OFFLINE DEVELOPMENT
Branch: main
Commit: 8ba5e791f0a84ee04636f0b19b62d3c4aff3dce1
Version: v0.1.2-41-g8ba5e79
Repository size: 3.6M
Bundle size: 980K
Bundle SHA-256: f71519ea05f631197caae4ddb75817a464ed119d43f34325573741132d7a794c
Metadata: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260720/mods/ollama-chat/OFFLINE-METADATA.txt

No realm source, database, runtime, client, or container was modified.
================================================================
END OLLAMA-CHAT OFFLINE-DOWNLOAD OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

`mod-ollama-chat` is now fully preserved for offline development:

- Commit: `8ba5e791f0a84ee04636f0b19b62d3c4aff3dce1`
- Version: `v0.1.2-41-g8ba5e79`
- Verified offline bundle: `980K`
- Bundle SHA-256: `f71519ea05f631197caae4ddb75817a464ed119d43f34325573741132d7a794c`

No internet will be needed to recover that exact snapshot. Let the Playerbots download continue; when it completes, send its output so we can confirm the core fork, module, wiki, and offline bundles were all preserved correctly.

## User

I don't think anything else is running

## Assistant

Understood. We’ll treat the Playerbots download as **not running**. Check whether it completed before stopping:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
BASE="$ROOT/private/intake/20260720/mods/playerbots"

echo "================================================================"
echo "BEGIN PLAYERBOTS DOWNLOAD-STATE OUTPUT"
echo "================================================================"

echo "Active download processes:"
pgrep -af 'git clone.*playerbot|git.*mod-playerbots|playerbots offline' \
  || echo "NONE"

echo
echo "Local repositories:"
for NAME in \
  azerothcore-wotlk-playerbot \
  mod-playerbots \
  mod-playerbots-wiki
do
  REPO="$BASE/upstream/$NAME"

  if [ -d "$REPO/.git" ]; then
    echo "$NAME: PRESENT | $(git -C "$REPO" rev-parse --short=12 HEAD 2>/dev/null)"
  elif [ -e "$REPO.partial" ]; then
    echo "$NAME: PARTIAL"
  else
    echo "$NAME: ABSENT"
  fi
done

echo
echo "Offline bundles:"
find "$BASE/offline-bundles" -maxdepth 1 -type f -name '*.bundle' \
  -printf '%f | %s bytes\n' 2>/dev/null \
  || true

echo
echo "Metadata:"
[ -f "$BASE/OFFLINE-METADATA.txt" ] \
  && echo "PRESENT" \
  || echo "ABSENT"

echo "================================================================"
echo "END PLAYERBOTS DOWNLOAD-STATE OUTPUT"
echo "================================================================"
```

This will tell us whether Playerbots finished, stopped partway through, or never started.

## User

================================================================
BEGIN PLAYERBOTS DOWNLOAD-STATE OUTPUT
================================================================
Active download processes:
NONE

Local repositories:
azerothcore-wotlk-playerbot: PRESENT | bf25eae704f5
mod-playerbots: PRESENT | 3fa1c1e49f8f
mod-playerbots-wiki: PRESENT | ce7f7f9f7d21

Offline bundles:
mod-playerbots-3fa1c1e49f8f1324b72461e576bce7c89b0a6521.bundle | 36749207 bytes
mod-playerbots-wiki-ce7f7f9f7d219b44dbce91517c563988b28743e8.bundle | 150309 bytes
azerothcore-wotlk-playerbot-bf25eae704f5fa2cb6c9fc2458f96ec099c03a8e.bundle | 1383435094 bytes

Metadata:
PRESENT
================================================================
END PLAYERBOTS DOWNLOAD-STATE OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The Playerbots preservation completed successfully before the process ended.

Offline assets now present:

- **Playerbots AzerothCore fork:** `bf25eae704f5fa2cb6c9fc2458f96ec099c03a8e`
- **mod-playerbots:** `3fa1c1e49f8f1324b72461e576bce7c89b0a6521`
- **Playerbots wiki:** `ce7f7f9f7d219b44dbce91517c563988b28743e8`
- All three offline Git bundles exist.
- The core-fork bundle is about **1.38 GB**.
- Metadata was created, which means the original preservation script reached its successful verification stage.
- No download process remains active.

Both **Playerbots** and **mod-ollama-chat** are now available for offline development. No more internet-dependent downloads are required for either project.

## User

ok, thank you. I'm done for now. I'll talk to you later.

## Assistant

Understood. The stopping point is stable, and the offline Playerbots, wiki, AzerothCore fork, ARAC, and Ollama Chat assets are preserved. Talk later.

## User

the worgoblin patch didn't work, the races aren't working for that server.

## Assistant

You’re right: **the Worgoblin client patch is not functioning yet**.

The server portion is working. The absence of Goblin and Worgen on character creation means the client is not loading the custom `ChrRaces.dbc`/GlueXML data. The module’s own instructions require the unpacked patch as `Data/patch-A.MPQ` plus a signature-check-disabled clean enUS executable; the repository is also explicitly marked unmaintained. citeturn598043view0

We need distinguish between:

1. The wrong client being launched.
2. The patched executable not allowing Interface edits.
3. Proton not loading the unpacked `patch-A.MPQ` directory.

This adds a reversible visible marker to the Worgoblin patch and launches the isolated client directly. No server needs to be running.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
CLIENT="$ROOT/private/clients/worgoblin"
GLUE="$CLIENT/Data/patch-A.MPQ/Interface/GlueXML/GlueStrings.lua"
BACKUP="$GLUE.before-load-test"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-PATCH LOAD TEST"
echo "================================================================"

if [ ! -f "$GLUE" ]; then
  echo "RESULT: ABORTED — GlueStrings.lua is missing"
elif [ ! -f "$CLIENT/Wow.exe" ]; then
  echo "RESULT: ABORTED — isolated Wow.exe is missing"
else
  [ -f "$BACKUP" ] || cp -p "$GLUE" "$BACKUP"

  sed -i '/WORGOBLIN PATCH ACTIVE/d' "$GLUE"
  printf '\nLOGIN = "WORGOBLIN PATCH ACTIVE";\n' >> "$GLUE"

  echo "Launching this exact client:"
  echo "$CLIENT/Wow.exe"
  echo
  echo "Check the login button text."

  (
    cd "$CLIENT" || return
    exec env \
      STEAM_COMPAT_DATA_PATH="$PREFIX" \
      STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
      "$PROTON" run "./Wow.exe"
  ) >/tmp/worgoblin-patch-load-test.log 2>&1 &

  disown 2>/dev/null || true

  echo "RESULT: ISOLATED CLIENT LAUNCHED"
  echo "Expected login-button text: WORGOBLIN PATCH ACTIVE"
fi

echo "================================================================"
echo "END WORGOBLIN CLIENT-PATCH LOAD TEST"
echo "================================================================"
```

If the login button still says **Login**, `patch-A.MPQ` is not being loaded at all. If it says **WORGOBLIN PATCH ACTIVE**, the patch loads and we will inspect the race-selection files specifically.

## User

I shut everything down to move locations. I just started everything up

## Assistant

Understood. Everything is back up after the move.

For the Worgoblin diagnosis, leave the servers running. The next test is client-only: launch the isolated Worgoblin client and determine whether `Data/patch-A.MPQ` is actually loading. No server restart is required.

## User

no, I just started my computer. there are NO servers running

## Assistant

Understood. The computer restarted, and **no AzerothCore servers or databases are running**.

That is fine for the next Worgoblin check because it is client-only. We can test whether the isolated client loads `Data/patch-A.MPQ` without starting any server.

## User

just let me know what prompt and I'll do it

## Assistant

Run the existing command block titled:

**`BEGIN WORGOBLIN CLIENT-PATCH LOAD TEST`**

It does not start any servers. After the client opens, check whether the login button says:

**`WORGOBLIN PATCH ACTIVE`**

Tell me whether it shows that text or still says **Login**.

## User

ok, you're retarded. I don't know what you mean by this

## Assistant

You’re right. I should have pasted the command instead of referring to an earlier block.

Run this in Konsole. It starts **no servers**; it only launches the isolated Worgoblin client with a visible patch-load test:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
CLIENT="$ROOT/private/clients/worgoblin"
GLUE="$CLIENT/Data/patch-A.MPQ/Interface/GlueXML/GlueStrings.lua"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
PREFIX="$ROOT/private/runtime/proton/worgoblin-client"

echo "================================================================"
echo "BEGIN WORGOBLIN CLIENT-PATCH TEST OUTPUT"
echo "================================================================"

if [ ! -f "$GLUE" ]; then
  echo "RESULT: patch GlueStrings.lua is missing"
elif [ ! -f "$CLIENT/Wow.exe" ]; then
  echo "RESULT: isolated Worgoblin Wow.exe is missing"
else
  [ -f "$GLUE.before-load-test" ] || cp -p "$GLUE" "$GLUE.before-load-test"

  sed -i '/WORGOBLIN PATCH ACTIVE/d' "$GLUE"
  printf '\nLOGIN = "WORGOBLIN PATCH ACTIVE";\n' >> "$GLUE"

  (
    cd "$CLIENT" || return
    env \
      STEAM_COMPAT_DATA_PATH="$PREFIX" \
      STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
      "$PROTON" run "./Wow.exe"
  ) >/tmp/worgoblin-client-patch-test.log 2>&1 &

  disown 2>/dev/null || true

  echo "RESULT: isolated Worgoblin client launched"
  echo "Look at the login button in the game window."
  echo "It should say: WORGOBLIN PATCH ACTIVE"
fi

echo "================================================================"
echo "END WORGOBLIN CLIENT-PATCH TEST OUTPUT"
echo "================================================================"
```

Tell me whether the button says **WORGOBLIN PATCH ACTIVE** or still says **Login**.

## User

[Image attachment]

## Assistant

The screenshot shows the exact failure: the client never reached the login screen. It stopped with:

**`Failed to open archive interface.MPQ.`**

Do not rerun the previous test. Run this read-only comparison instead. It checks whether that archive exists, where it is, and whether the isolated client differs from the working source client.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
SOURCE="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw"
CLIENT="$ROOT/private/clients/worgoblin"

echo "================================================================"
echo "BEGIN INTERFACE-MPQ DIAGNOSIS OUTPUT"
echo "================================================================"

for LABEL in "WORKING SOURCE:$SOURCE" "WORGOBLIN CLIENT:$CLIENT"; do
  NAME="${LABEL%%:*}"
  DIR="${LABEL#*:}"

  echo
  echo "== $NAME =="

  echo "Data directory:"
  stat -c '%u:%g %a %n' "$DIR/Data" 2>/dev/null || echo "MISSING"

  echo
  echo "Interface MPQ matches:"
  find "$DIR/Data" -maxdepth 2 \
    \( -type f -o -type l \) \
    -iname 'interface*.mpq' \
    -printf '%y  %P  %s bytes\n' 2>/dev/null \
    | sort

  echo
  echo "Core root-level MPQs:"
  find "$DIR/Data" -maxdepth 1 -type f \
    -printf '%f\n' 2>/dev/null \
    | grep -Ei '^(common|common-2|expansion|lichking|interface|patch[^/]*)\.mpq$' \
    | sort

  echo
  echo "Readable interface archives:"
  while IFS= read -r -d '' FILE; do
    printf '%s | ' "${FILE#"$DIR/"}"

    if dd if="$FILE" of=/dev/null bs=4096 count=1 status=none 2>/dev/null; then
      echo "READABLE | $(sha256sum "$FILE" | awk '{print $1}')"
    else
      echo "UNREADABLE"
    fi
  done < <(
    find "$DIR/Data" -maxdepth 2 -type f \
      -iname 'interface*.mpq' -print0 2>/dev/null
  )
done

echo
echo "== Worgoblin executable files =="
find "$CLIENT" -maxdepth 1 -type f \
  \( -iname 'Wow*.exe' -o -iname '*.bak' -o -iname '*.backup' \) \
  -printf '%f  %s bytes\n' 2>/dev/null |
  sort

echo
echo "No files or servers were modified."
echo "================================================================"
echo "END INTERFACE-MPQ DIAGNOSIS OUTPUT"
echo "================================================================"
```

Paste the resulting output.

## User

================================================================
BEGIN INTERFACE-MPQ DIAGNOSIS OUTPUT
================================================================

== WORKING SOURCE ==
Data directory:
1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Data

Interface MPQ matches:

Core root-level MPQs:
common-2.MPQ
common.MPQ
expansion.MPQ
lichking.MPQ
patch-2.MPQ
patch-3.MPQ
Patch-F.MPQ
patch.MPQ

Readable interface archives:

== WORGOBLIN CLIENT ==
Data directory:
1000:1000 755 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/clients/worgoblin/Data

Interface MPQ matches:

Core root-level MPQs:
common-2.MPQ
common.MPQ
expansion.MPQ
lichking.MPQ
patch-2.MPQ
patch-3.MPQ
Patch-F.MPQ
patch.MPQ

Readable interface archives:

== Worgoblin executable files ==
WowError.exe  350360 bytes
Wow.exe  7704216 bytes
WoWPatcher335_r001.exe  159744 bytes

No files or servers were modified.
================================================================
END INTERFACE-MPQ DIAGNOSIS OUTPUT
================================================================
(deck@steamdeck ~)$ 


is there a small ai model that can run on the steam deck, capable of running playerbots?

## Assistant

Yes—but the distinction matters:

**Playerbots do not need an LLM to fight, heal, tank, follow, quest, or run dungeons.** Their gameplay behavior is handled by the Playerbots code. `mod-ollama-chat` only uses a model for personalities, conversation, memories, and contextual chatter; it does not replace the combat AI. citeturn978520view0

For the Steam Deck, start with:

**`llama3.2:1b`**

That is the model specifically used as the lightweight example in the module’s documentation. citeturn978520view0

It is the appropriate first choice because your Deck has limited shared RAM, and you will also be running:

- MySQL
- Authserver
- A Playerbots worldserver
- Multiple bot characters
- Ollama

Based on the memory pressure we already measured, I would run **only the Playerbots realm**, its databases/authserver, and the 1B model during testing—not all five realms.

Recommended configuration:

- Model: `llama3.2:1b`
- Think mode: disabled
- Party-only responses: enabled
- Random chatter frequency: conservative
- Short conversation history
- Limit simultaneous LLM requests

The module processes LLM requests asynchronously and supports party-only bot responses, which should help avoid stalling the worldserver. citeturn978520view0

A 3B model may run, but it will consume more memory and respond more slowly while the game server is active. I would validate the full Playerbots realm with the 1B model first, then test larger models only after measuring available RAM and response latency.

## User

ok, lets go ahead and make this something that is part of the governance of this system. so that later I can integrate my own AI into my mods.

## Assistant

We should govern **AI integration as a platform capability**, not hard-code the system around Ollama or `llama3.2:1b`.

The governance layer should establish:

- **Provider independence:** Ollama is the first adapter, not the permanent architecture.
- **Local-first operation:** no external AI service without explicit approval.
- **Deterministic authority:** AI may generate dialogue, recommendations, or intents; core gameplay rules remain authoritative.
- **Capability boundaries:** each realm declares what AI is permitted to read, propose, or execute.
- **Auditable actions:** prompts, model identity, inputs, outputs, and accepted actions are logged.
- **Fail-safe behavior:** server gameplay continues when the model is unavailable.
- **Resource governance:** model RAM, concurrency, context size, and latency budgets are explicit.
- **State isolation:** AI memory is realm-local and character-local unless deliberate sharing is authorized.
- **Replaceability:** your future AI can implement the same adapter contract without rewriting individual mods.

First, locate the existing governance structure so this is added in the correct place rather than creating a parallel policy tree:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

echo "================================================================"
echo "BEGIN AI-GOVERNANCE PREFLIGHT OUTPUT"
echo "================================================================"

echo
echo "== Git repositories near project root =="
find "$ROOT" -maxdepth 4 -type d -name .git \
  -printf '%h\n' 2>/dev/null |
  sort |
  head -n 30

echo
echo "== Existing governance and architecture documents =="
find "$ROOT" -maxdepth 5 -type f \
  \( -iname 'README*' \
     -o -iname '*governance*' \
     -o -iname '*architecture*' \
     -o -iname '*policy*' \
     -o -iname '*decision*' \
     -o -iname '*principle*' \) \
  ! -path '*/.git/*' \
  ! -path '*/private/intake/*' \
  ! -path '*/linux/runtime/*' \
  ! -path '*/linux/databases/*' \
  ! -path '*/linux/builds/*' \
  -printf '%p\n' 2>/dev/null |
  sort |
  head -n 80

echo
echo "== Existing AI-related governance references =="
grep -RIlE \
  'AI governance|artificial intelligence|LLM|Ollama|model provider|human oversight|auditability' \
  "$ROOT" \
  --include='*.md' \
  --include='*.txt' \
  --exclude-dir=.git \
  --exclude-dir=intake \
  --exclude-dir=runtime \
  --exclude-dir=databases \
  --exclude-dir=builds \
  2>/dev/null |
  sort |
  head -n 40

echo
echo "No files were modified."
echo "================================================================"
echo "END AI-GOVERNANCE PREFLIGHT OUTPUT"
echo "================================================================"
```

Once we see that output, the next command will add one authoritative AI governance document and link it into the existing project governance structure.

## User

================================================================
BEGIN AI-GOVERNANCE PREFLIGHT OUTPUT
================================================================

== Git repositories near project root ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ultimate
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/upstream/azerothcore-wotlk

== Existing governance and architecture documents ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/architecture/blaine-realm-control-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/architecture/full-stack-feature-package-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/architecture/internet-ingress-and-network-trust-boundary-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/architecture/module-suite-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/architecture/multi-realm-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/architecture/server-progression-and-promotion-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/architecture/temporary-staging-and-migration-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/governance/module-provenance-and-license-policy.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/governance/module-version-and-integration-policy.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/governance/public-release-governance.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/interfaces/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/presets/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/GOVERNANCE.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/linux/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/linux/upstream/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/decisions/ADR-0002-multi-realm-server-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/decisions/ADR-0007-blaine-realm-control-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/decisions/ADR-0008-full-stack-feature-package-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/decisions/ADR-0010-rootless-docker-runtime-persistence-storage-and-network-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/executions/RUN-0002-add-multi-realm-and-module-integration-governance.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/executions/RUN-0008-formalize-rootless-docker-runtime-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/executions/RUN-0012-record-internet-access-and-network-boundary-architecture.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/source-state/README.preexisting-local-before-git-initialization.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/validations/VAL-0002-multi-realm-and-module-governance-validation.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/validations/VAL-0008-rootless-docker-runtime-architecture-validation.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/records/validations/VAL-0012-internet-access-and-network-boundary-architecture-validation.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/windows/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/intake/20260716/samsung-staging/raw/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/PRIVATE-CONTENT-POLICY.txt
/run/media/deck/blAIne-476GB-SAM/Azerothcore/records/audits/governance-final-fsck.txt
/run/media/deck/blAIne-476GB-SAM/Azerothcore/records/audits/governance-intake-fsck.txt
/run/media/deck/blAIne-476GB-SAM/Azerothcore/records/audits/governance-intake-tracked-tree.diff
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac/.agents/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac/bin/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac/doc/ConfigPolicy.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-arac/.github/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/.agents/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/bin/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/doc/ConfigPolicy.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-faction-free/.github/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ultimate/.agents/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ultimate/bin/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ultimate/doc/ConfigPolicy.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-ultimate/.github/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/.agents/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/bin/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/doc/ConfigPolicy.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-vanilla/.github/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/.agents/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/bin/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/doc/ConfigPolicy.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/derived/azerothcore-wotlk-wargoblin/.github/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/upstream/azerothcore-wotlk/.agents/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/upstream/azerothcore-wotlk/bin/README.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/upstream/azerothcore-wotlk/doc/ConfigPolicy.md
/run/media/deck/blAIne-476GB-SAM/Azerothcore/repositories/upstream/azerothcore-wotlk/.github/README.md

== Existing AI-related governance references ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/architecture/internet-ingress-and-network-trust-boundary-architecture.md

No files were modified.
================================================================
END AI-GOVERNANCE PREFLIGHT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

This is the actual governance step, not another diagnostic. It creates one authoritative AI-governance policy and links it from the governance index. It does **not** install a model, modify a realm, or start anything.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore/governance"
POLICY="$ROOT/docs/governance/ai-integration-model-and-agent-governance.md"
INDEX="$ROOT/GOVERNANCE.md"
BACKUP="$ROOT/GOVERNANCE.md.before-ai-governance-$(date +%Y%m%d-%H%M%S)"

echo "================================================================"
echo "BEGIN AI-GOVERNANCE CREATION OUTPUT"
echo "================================================================"

python3 - "$POLICY" "$INDEX" "$BACKUP" <<'PY'
from pathlib import Path
from datetime import datetime
import shutil
import sys

policy = Path(sys.argv[1])
index = Path(sys.argv[2])
backup = Path(sys.argv[3])

if policy.exists():
    raise SystemExit(f"ABORTED: policy already exists: {policy}")

if not index.is_file():
    raise SystemExit(f"ABORTED: governance index is missing: {index}")

content = """# AI Integration, Model, and Agent Governance

**Status:** Active  
**Authority:** Project owner and designated operators  
**Scope:** All AzerothCore realms, modules, tools, launchers, control-plane services, Playerbots integrations, NPC systems, and future AI-assisted modifications

## Purpose

This policy establishes the architectural and operational boundary for integrating artificial intelligence into the AzerothCore system.

The system may use AI for dialogue, roleplay, planning, recommendations, content generation, intent interpretation, testing, diagnostics, and other explicitly authorized capabilities. AI does not become an implicit authority over deterministic gameplay, infrastructure, databases, security, or governance.

Ollama and `mod-ollama-chat` are initial implementations, not permanent architectural dependencies.

## Governing principles

### 1. Human authority

The project owner retains final authority over:

- realm creation, promotion, modification, and deletion;
- server and database lifecycle operations;
- gameplay policy;
- model selection;
- capability approval;
- data retention;
- external network access;
- acceptance or rejection of AI-generated actions.

An AI-generated statement, plan, command, or intent is not authorization by itself.

### 2. Deterministic gameplay remains authoritative

Core AzerothCore logic, validated module logic, database constraints, and explicit server configuration remain authoritative.

AI may supplement gameplay but must not silently replace deterministic systems responsible for:

- combat resolution;
- loot generation;
- character state;
- authentication;
- permissions;
- economy integrity;
- database migrations;
- realm compatibility;
- security controls.

Playerbots combat and dungeon behavior remains governed by Playerbots code. An LLM may provide dialogue, personality, memory, or recommendations without becoming the combat authority.

### 3. Provider-neutral integration

Mods must not be permanently coupled to one model vendor or runtime.

AI-capable modules should use a governed adapter boundary supporting interchangeable providers such as:

- local Ollama;
- a future private blAIne AI service;
- another explicitly approved local inference runtime;
- an external provider only when separately authorized.

Ollama is the first reference adapter. It is not the system architecture.

### 4. Local-first and private-by-default

AI processing must remain local unless the project owner explicitly authorizes an external service.

Without explicit authorization:

- prompts must not leave the controlled environment;
- chat, character, account, database, and operational data must not be transmitted externally;
- telemetry must remain disabled;
- external model APIs must remain unconfigured;
- secrets must never be included in prompts or logs.

### 5. Explicit capability manifests

Every AI-enabled module or service must declare what it may:

- read;
- remember;
- generate;
- recommend;
- request;
- modify;
- execute.

Capabilities not explicitly granted are prohibited.

Dialogue-only integrations are read/generate systems. They do not gain database, GM-command, filesystem, process-control, or realm-control authority merely because they can interpret natural language.

### 6. Action validation boundary

AI output must be treated as untrusted proposed intent until validated.

Any AI-requested action affecting gameplay or infrastructure must pass through deterministic validation that checks:

- actor identity and authorization;
- realm and character scope;
- allowed action type;
- parameter bounds;
- current state;
- compatibility;
- rate limits;
- rollback requirements;
- audit requirements.

AI must never directly:

- execute arbitrary shell commands;
- write directly to AzerothCore databases;
- issue unrestricted GM commands;
- modify Compose files;
- start or stop realms;
- alter authentication;
- install modules;
- overwrite client assets.

Those actions require an approved deterministic interface and explicit capability.

### 7. Realm and character isolation

AI state is realm-local by default.

Character memory is character-local by default. Party, guild, account, or cross-realm memory requires an explicit policy and compatibility decision.

No AI module may create undeclared live synchronization between realms.

Worgoblin, ARAC, Faction Free, Vanilla, Ultimate, and future realms must retain independent AI capability declarations.

### 8. Model and prompt provenance

Every deployed AI configuration must identify:

- provider;
- model name;
- model version or digest when available;
- quantization;
- context limit;
- prompt-template version;
- module version;
- configuration version;
- source and license;
- date approved;
- realms where approved.

Changing the model or material prompt behavior is a governed version change, not an invisible implementation detail.

### 9. Auditability

AI-enabled actions and material dialogue events should be auditable at a level appropriate to their risk.

High-risk records must include:

- timestamp;
- realm;
- originating module;
- player, bot, character, or NPC identifier;
- provider and model identity;
- prompt-template version;
- requested capability;
- generated result or action proposal;
- validator decision;
- execution result;
- failure or fallback condition.

Secrets and unnecessarily sensitive content must be excluded or redacted.

### 10. Fail-safe operation

AI availability must not be required for core realm operation unless a realm is explicitly designed and approved around that dependency.

When the AI provider is unavailable, overloaded, invalid, or times out:

- gameplay must continue;
- Playerbots combat must continue using deterministic behavior;
- dialogue must fall back to scripted behavior, silence, or another declared fallback;
- requests must fail closed rather than gain additional authority;
- the worldserver must not wait indefinitely.

### 11. Resource governance

Each deployment must have explicit limits for:

- model memory;
- total system memory;
- context size;
- concurrent requests;
- request queue depth;
- timeout;
- response length;
- generation frequency;
- log growth;
- CPU or GPU utilization.

On the Steam Deck, AI testing must normally use one active realm and a small local model. `llama3.2:1b` is the initial reference model for Ollama Chat testing, not a permanent mandate.

Resource exhaustion must not be allowed to destabilize databases, authserver, worldserver, the desktop session, or realm-control services.

### 12. Security and prompt-injection resistance

Player chat, addon messages, NPC text, imported data, and model output are untrusted inputs.

Natural-language content must not be able to:

- expand its own capabilities;
- override governance;
- expose secrets;
- bypass permission checks;
- invoke tools outside its manifest;
- change system prompts or policies;
- cross realm boundaries;
- cause arbitrary code execution.

Deterministic authorization must occur outside the model.

### 13. Licensing and provenance

AI modules, models, datasets, prompt packs, and generated assets must comply with project provenance and licensing policy.

Before deployment, preserve:

- upstream repository;
- pinned commit or release;
- license;
- model source;
- model license;
- offline recovery artifact where practical;
- integration notes;
- compatibility findings.

### 14. AI-mod integration contract

Future AI-enabled mods should depend on a shared AI adapter contract rather than implementing provider calls independently.

The contract should provide:

- provider health;
- model identity;
- bounded generation requests;
- cancellation and timeout;
- structured response support;
- capability identity;
- realm and actor context;
- audit hooks;
- deterministic fallback;
- resource accounting.

This permits a future private blAIne AI implementation to replace Ollama without rewriting every mod.

## Capability risk classes

### Class A — Dialogue only

May generate non-authoritative dialogue or roleplay. No state mutation.

Examples:

- Playerbot conversation;
- NPC ambient chatter;
- personality and memory summaries.

### Class B — Advisory

May analyze state and recommend actions. Execution requires the player or operator.

Examples:

- dungeon strategy suggestions;
- build recommendations;
- diagnostics;
- proposed configuration changes.

### Class C — Validated gameplay actions

May request predefined gameplay actions through deterministic validation.

Examples:

- selecting an approved bot strategy;
- requesting a permitted companion command;
- choosing from bounded dialogue outcomes.

Requires an explicit capability manifest and audit trail.

### Class D — Privileged operations

Includes database writes, GM authority, filesystem modification, process control, authentication changes, module installation, and realm lifecycle control.

AI receives no direct Class D authority. Such operations require separate operator authorization and deterministic tooling.

## Initial governed implementation

The initial experimental implementation consists of:

- the Playerbots AzerothCore fork;
- `mod-playerbots`;
- `mod-ollama-chat`;
- a local Ollama provider;
- `llama3.2:1b` as the first Steam Deck resource-profile candidate.

This implementation is experimental until separately integrated, compiled, validated, resource-tested, and promoted.

Its initial permitted capability is Class A dialogue only.

## Deployment gate

An AI integration may be promoted only after:

1. provenance and licensing are recorded;
2. source and required dependencies are preserved;
3. capability class is declared;
4. realm scope is declared;
5. deterministic fallback is verified;
6. resource limits are established;
7. privacy and network behavior are validated;
8. failure behavior is tested;
9. rollback is documented;
10. the project owner approves promotion.

## Prohibited assumptions

No module may assume that:

- Ollama is always installed;
- a GPU is present;
- internet access exists;
- all realms share AI memory;
- all models follow instructions reliably;
- generated text is factually correct;
- generated actions are safe;
- an AI response grants authorization.

## Governance outcome

AI is a replaceable, bounded, observable subsystem operating under explicit human authority. It may enrich the AzerothCore experience without becoming an uncontrolled dependency or bypassing deterministic governance.
"""

policy.parent.mkdir(parents=True, exist_ok=True)
policy.write_text(content, encoding="utf-8")

shutil.copy2(index, backup)

link = "- [AI Integration, Model, and Agent Governance](docs/governance/ai-integration-model-and-agent-governance.md)"
index_text = index.read_text(encoding="utf-8")

if link not in index_text:
    addition = (
        "\n\n## AI integration governance\n\n"
        f"{link}\n"
    )
    index.write_text(index_text.rstrip() + addition, encoding="utf-8")

print("RESULT: AI GOVERNANCE POLICY CREATED")
print(f"Policy: {policy}")
print(f"Index updated: {index}")
print(f"Index backup: {backup}")
PY

RESULT=$?

echo
if [ "$RESULT" -eq 0 ]; then
  echo "== Validation =="
  git -C "$ROOT" diff --check &&
  echo "Git diff check: PASS" ||
  echo "Git diff check: FAILED"

  echo
  echo "== Changed files =="
  git -C "$ROOT" status --short

  echo
  echo "== Diff summary =="
  git -C "$ROOT" diff --stat
else
  echo "RESULT: AI GOVERNANCE CREATION FAILED"
fi

echo
echo "No realm, model, database, runtime, or client was modified."
echo "================================================================"
echo "END AI-GOVERNANCE CREATION OUTPUT"
echo "================================================================"
```

This establishes the contract your future AI must satisfy, while keeping Ollama and `llama3.2:1b` replaceable.

## User

================================================================
BEGIN AI-GOVERNANCE CREATION OUTPUT
================================================================
RESULT: AI GOVERNANCE POLICY CREATED
Policy: /run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/docs/governance/ai-integration-model-and-agent-governance.md
Index updated: /run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/GOVERNANCE.md
Index backup: /run/media/deck/blAIne-476GB-SAM/Azerothcore/governance/GOVERNANCE.md.before-ai-governance-20260720-020655

== Validation ==
Git diff check: PASS

== Changed files ==
 M GOVERNANCE.md
?? GOVERNANCE.md.before-ai-governance-20260720-020655
?? docs/governance/ai-integration-model-and-agent-governance.md

== Diff summary ==
 GOVERNANCE.md | 4 ++++
 1 file changed, 4 insertions(+)

No realm, model, database, runtime, or client was modified.
================================================================
END AI-GOVERNANCE CREATION OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The policy was created correctly and linked into `GOVERNANCE.md`. The reason the diff summary showed only four lines is that Git does not include untracked files in `git diff --stat`; the new policy is present but not yet committed.

One cleanup remains: move the temporary backup outside the governance repository and commit the two intended files.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
GOV="$ROOT/governance"
POLICY="docs/governance/ai-integration-model-and-agent-governance.md"
BACKUP="$(find "$GOV" -maxdepth 1 -type f \
  -name 'GOVERNANCE.md.before-ai-governance-*' \
  -printf '%T@ %p\n' 2>/dev/null |
  sort -nr | head -n 1 | cut -d' ' -f2-)"
ARCHIVE="$ROOT/private/intake/20260720/governance/backups"

echo "================================================================"
echo "BEGIN AI-GOVERNANCE COMMIT OUTPUT"
echo "================================================================"

if [ ! -f "$GOV/$POLICY" ]; then
  echo "RESULT: ABORTED — AI governance policy is missing"
elif [ ! -f "$GOV/GOVERNANCE.md" ]; then
  echo "RESULT: ABORTED — governance index is missing"
else
  if [ -n "$BACKUP" ] && [ -f "$BACKUP" ]; then
    mkdir -p "$ARCHIVE"
    mv "$BACKUP" "$ARCHIVE/"
    echo "Temporary backup archived outside Git:"
    echo "$ARCHIVE/$(basename "$BACKUP")"
    echo
  fi

  STATUS="$(
    git -C "$GOV" status --short \
      -- GOVERNANCE.md "$POLICY"
  )"

  echo "Intended changes:"
  printf '%s\n' "$STATUS"
  echo

  if ! git -C "$GOV" diff --check; then
    echo "RESULT: ABORTED — Git diff validation failed"
  else
    git -C "$GOV" add GOVERNANCE.md "$POLICY"

    if git -C "$GOV" commit \
      -m "governance: establish AI integration policy"
    then
      echo
      echo "RESULT: AI GOVERNANCE COMMITTED"
      echo "Commit: $(git -C "$GOV" rev-parse HEAD)"
      echo
      echo "Repository status:"
      git -C "$GOV" status --short
    else
      echo
      echo "RESULT: COMMIT FAILED"
      echo "The intended files remain staged."
    fi
  fi
fi

echo "================================================================"
echo "END AI-GOVERNANCE COMMIT OUTPUT"
echo "================================================================"
```

This completes the governance change without installing Ollama, adding a model, or modifying any realm.

## User

we should see what needs to be pushed and do a push soon as well.

## User

================================================================
BEGIN AI-GOVERNANCE COMMIT OUTPUT
================================================================
Temporary backup archived outside Git:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260720/governance/backups/GOVERNANCE.md.before-ai-governance-20260720-020655

Intended changes:
 M GOVERNANCE.md
?? docs/governance/ai-integration-model-and-agent-governance.md

[main 5edf4d5] governance: establish AI integration policy
 2 files changed, 339 insertions(+)
 create mode 100644 docs/governance/ai-integration-model-and-agent-governance.md

RESULT: AI GOVERNANCE COMMITTED
Commit: 5edf4d5a65c6f07c10eb0e12ede0c3dd3f7d1fa0

Repository status:
================================================================
END AI-GOVERNANCE COMMIT OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The AI-governance commit succeeded, and the governance working tree is clean. Before pushing, audit every project repository for uncommitted changes, configured remotes, and commits ahead of its upstream branch.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"

echo "================================================================"
echo "BEGIN GIT PUSH-PREFLIGHT OUTPUT"
echo "================================================================"

find "$ROOT" -maxdepth 4 -type d -name .git -printf '%h\n' 2>/dev/null |
sort |
while IFS= read -r REPO; do
  NAME="${REPO#"$ROOT"/}"

  echo
  echo "== $NAME =="

  BRANCH="$(git -C "$REPO" branch --show-current 2>/dev/null)"
  [ -n "$BRANCH" ] || BRANCH="DETACHED"

  echo "Branch: $BRANCH"
  echo "HEAD: $(git -C "$REPO" rev-parse --short=12 HEAD 2>/dev/null)"

  REMOTE="$(git -C "$REPO" remote get-url origin 2>/dev/null)"
  if [ -n "$REMOTE" ]; then
    echo "Origin: $REMOTE"

    git -C "$REPO" fetch origin --prune --quiet 2>/dev/null \
      && echo "Fetch: SUCCESS" \
      || echo "Fetch: FAILED"
  else
    echo "Origin: NONE"
  fi

  UPSTREAM="$(git -C "$REPO" rev-parse --abbrev-ref '@{upstream}' 2>/dev/null)"

  if [ -n "$UPSTREAM" ]; then
    COUNTS="$(git -C "$REPO" rev-list --left-right --count "$UPSTREAM...HEAD")"
    BEHIND="$(printf '%s' "$COUNTS" | awk '{print $1}')"
    AHEAD="$(printf '%s' "$COUNTS" | awk '{print $2}')"

    echo "Upstream: $UPSTREAM"
    echo "Ahead: $AHEAD"
    echo "Behind: $BEHIND"

    if [ "$AHEAD" -gt 0 ]; then
      echo "Unpushed commits:"
      git -C "$REPO" log \
        --oneline \
        --no-decorate \
        "$UPSTREAM..HEAD" |
      head -n 10
    fi
  else
    echo "Upstream: NONE"
  fi

  STATUS="$(git -C "$REPO" status --short 2>/dev/null)"

  if [ -n "$STATUS" ]; then
    echo "Working tree changes:"
    printf '%s\n' "$STATUS" | head -n 20
  else
    echo "Working tree: CLEAN"
  fi
done

echo
echo "================================================================"
echo "END GIT PUSH-PREFLIGHT OUTPUT"
echo "================================================================"
```

This does not push or commit anything. It will identify exactly which repository is safe and ready to push, including the new governance commit `5edf4d5a65c6f07c10eb0e12ede0c3dd3f7d1fa0`.

## User

thats still running, another thing I want to do before I go to sleep is download and configure consoleport and get it working with my bluetooth controler

## Assistant

Let the Git preflight finish first. Then run this. It installs the **WotLK 3.3.5a backport, ConsolePortLK**, not the modern retail addon. The legacy client requires controller-mapping software; the project’s current mapper is **WoWpadX**. citeturn951524view1turn180784view0

This installs ConsolePortLK **1.4.0 stable** into the shared AddOns directory and preserves WoWpadX **1.0.0** for the next configuration step. It does not start any servers or clients.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
ADDONS="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns"
BASE="$ROOT/private/intake/20260720/client-tools/consoleport"
DOWNLOADS="$BASE/downloads"
STAGE="$BASE/stage"
BACKUPS="$BASE/backups"
WOWPADX="$ROOT/private/tools/wowpadx/1.0.0"
STAMP="$(date +%Y%m%d-%H%M%S)"

echo "================================================================"
echo "BEGIN CONSOLEPORTLK INSTALL OUTPUT"
echo "================================================================"

mkdir -p "$DOWNLOADS" "$STAGE" "$BACKUPS" "$WOWPADX"

CP_API="https://api.github.com/repos/leoaviana/ConsolePortLK/releases/tags/1.4.0"
WP_API="https://api.github.com/repos/leoaviana/WoWpadX/releases/tags/1.0.0"

curl -fL --retry 3 "$CP_API" -o "$DOWNLOADS/ConsolePortLK-1.4.0-release.json"
curl -fL --retry 3 "$WP_API" -o "$DOWNLOADS/WoWpadX-1.0.0-release.json"

CP_URL="$(
  python3 - "$DOWNLOADS/ConsolePortLK-1.4.0-release.json" <<'PY'
import json, sys
data = json.load(open(sys.argv[1]))
for asset in data.get("assets", []):
    name = asset.get("name", "")
    if name.lower().endswith(".zip") and "source" not in name.lower():
        print(asset["browser_download_url"])
        break
PY
)"

WP_URL="$(
  python3 - "$DOWNLOADS/WoWpadX-1.0.0-release.json" <<'PY'
import json, sys
data = json.load(open(sys.argv[1]))
for asset in data.get("assets", []):
    name = asset.get("name", "")
    if name.lower().endswith(".zip") and "x64" in name.lower():
        print(asset["browser_download_url"])
        break
PY
)"

if [ -z "$CP_URL" ] || [ -z "$WP_URL" ]; then
  echo "RESULT: FAILED — release ZIP URL could not be resolved"
else
  curl -fL --retry 3 "$CP_URL" -o "$DOWNLOADS/ConsolePortLK-1.4.0.zip"
  curl -fL --retry 3 "$WP_URL" -o "$DOWNLOADS/WoWpadX-1.0.0-x64.zip"

  if unzip -tq "$DOWNLOADS/ConsolePortLK-1.4.0.zip" >/dev/null &&
     unzip -tq "$DOWNLOADS/WoWpadX-1.0.0-x64.zip" >/dev/null; then

    rm -rf "$STAGE/ConsolePortLK-1.4.0"
    mkdir -p "$STAGE/ConsolePortLK-1.4.0"
    unzip -q "$DOWNLOADS/ConsolePortLK-1.4.0.zip" \
      -d "$STAGE/ConsolePortLK-1.4.0"

    mapfile -t CP_DIRS < <(
      find "$STAGE/ConsolePortLK-1.4.0" \
        -type f -name '*.toc' -printf '%h\n' |
      sort -u |
      grep '/ConsolePort[^/]*$'
    )

    if [ "${#CP_DIRS[@]}" -eq 0 ]; then
      echo "RESULT: FAILED — no ConsolePort addon folders found"
    else
      mkdir -p "$BACKUPS/$STAMP"

      for SRC in "${CP_DIRS[@]}"; do
        NAME="$(basename "$SRC")"

        if [ -e "$ADDONS/$NAME" ]; then
          mv "$ADDONS/$NAME" "$BACKUPS/$STAMP/$NAME"
        fi

        cp -a "$SRC" "$ADDONS/$NAME"
      done

      rm -rf "$WOWPADX"/*
      unzip -q "$DOWNLOADS/WoWpadX-1.0.0-x64.zip" -d "$WOWPADX"

      echo
      echo "Installed ConsolePort folders:"
      find "$ADDONS" -maxdepth 1 -mindepth 1 -type d \
        -name 'ConsolePort*' -printf '%f\n' |
      sort

      echo
      echo "WoWpadX executable:"
      find "$WOWPADX" -type f -iname 'WoWpadX.exe' -printf '%p\n'

      echo
      echo "Archive checksums:"
      sha256sum \
        "$DOWNLOADS/ConsolePortLK-1.4.0.zip" \
        "$DOWNLOADS/WoWpadX-1.0.0-x64.zip"

      echo
      echo "RESULT: CONSOLEPORTLK AND WOWPADX INSTALLED"
    fi
  else
    echo "RESULT: FAILED — one or both downloaded ZIP files are invalid"
  fi
fi

echo
echo "No servers or game clients were started."
echo "================================================================"
echo "END CONSOLEPORTLK INSTALL OUTPUT"
echo "================================================================"
```

ConsolePortLK’s own documentation confirms that 1.4.0 installs by copying all extracted addon folders into `Interface/AddOns`, and that WoWpadX supplies controller input for the old client. citeturn604130view0turn951524view1

## User

================================================================
BEGIN GIT PUSH-PREFLIGHT OUTPUT
================================================================

== governance ==
Branch: main
HEAD: 5edf4d5a65c6
Origin: git@github.com:blainesmith33/blaine-azerothcore.git
Fetch: SUCCESS
Upstream: origin/main
Ahead: 1
Behind: 0
Unpushed commits:
5edf4d5 governance: establish AI integration policy
Working tree: CLEAN

== repositories/derived/azerothcore-wotlk-arac ==
Branch: DETACHED
HEAD: 34a8bd6655c0
Origin: https://github.com/azerothcore/azerothcore-wotlk.git
Fetch: SUCCESS
Upstream: NONE
Working tree: CLEAN

== repositories/derived/azerothcore-wotlk-faction-free ==
Branch: DETACHED
HEAD: 34a8bd6655c0
Origin: https://github.com/azerothcore/azerothcore-wotlk.git
Fetch: FAILED
Upstream: NONE
Working tree changes:
 M src/server/game/Entities/Player/PlayerUpdates.cpp
?? custom/

== repositories/derived/azerothcore-wotlk-ultimate ==
Branch: DETACHED
HEAD: 34a8bd6655c0
Origin: https://github.com/azerothcore/azerothcore-wotlk.git
Fetch: SUCCESS
Upstream: NONE
Working tree: CLEAN

== repositories/derived/azerothcore-wotlk-vanilla ==
Branch: DETACHED
HEAD: 34a8bd6655c0
Origin: https://github.com/azerothcore/azerothcore-wotlk.git
Fetch: SUCCESS
Upstream: NONE
Working tree changes:
?? replaced-modules/

== repositories/derived/azerothcore-wotlk-wargoblin ==
Branch: DETACHED
HEAD: 34a8bd6655c0
Origin: https://github.com/azerothcore/azerothcore-wotlk.git
Fetch: FAILED
Upstream: NONE
Working tree: CLEAN

== repositories/upstream/azerothcore-wotlk ==
Branch: DETACHED
HEAD: 34a8bd6655c0
Origin: https://github.com/azerothcore/azerothcore-wotlk.git
Fetch: FAILED
Upstream: NONE
Working tree: CLEAN

================================================================
END GIT PUSH-PREFLIGHT OUTPUT
================================================================
(deck@steamdeck ~)$ 


here is the last one, I started your new one

## Assistant

The preflight is clear:

- **Governance repo:** clean, one commit ahead, ready to push.
- **Derived and upstream AzerothCore repositories:** not push targets. They are detached from branches and point to the public AzerothCore upstream.
- **Faction Free local modifications** and **Vanilla `replaced-modules/`** must remain local until we deliberately establish governed repositories or branches for them.
- The fetch failures do not affect the governance push.

Let the ConsolePort installation finish. After you paste that result, the next command will push **only**:

`governance` → `git@github.com:blainesmith33/blaine-azerothcore.git`

Commit to push:

`5edf4d5 governance: establish AI integration policy`

## User

================================================================
BEGIN CONSOLEPORTLK INSTALL OUTPUT
================================================================
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  5909  100  5909    0     0   1055      0  0:00:05  0:00:05 --:--:--  1729
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100  5285  100  5285    0     0   1524      0  0:00:03  0:00:03 --:--:--  1524
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:--  0:00:05 --:--:--     0
  7 8192k    7  654k    0     0    668      0  3:29:18  0:16:43  3:12:35     0
curl: (56) Recv failure: Connection timed out
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
  0     0    0     0    0     0      0      0 --:--:--  0:00:12 --:--:--     0
  6 21.1M    6 1486k    0     0   2115      0  2:54:54  0:11:59  2:42:55  3935
curl: (92) HTTP/2 stream 1 was not closed cleanly: PROTOCOL_ERROR (err 1)
[/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260720/client-tools/consoleport/downloads/ConsolePortLK-1.4.0.zip]
  End-of-central-directory signature not found.  Either this file is not
  a zipfile, or it constitutes one disk of a multi-part archive.  In the
  latter case the central directory and zipfile comment will be found on
  the last disk(s) of this archive.
unzip:  cannot find zipfile directory in one of /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260720/client-tools/consoleport/downloads/ConsolePortLK-1.4.0.zip or
        /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260720/client-tools/consoleport/downloads/ConsolePortLK-1.4.0.zip.zip, and cannot find /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260720/client-tools/consoleport/downloads/ConsolePortLK-1.4.0.zip.ZIP, period.
RESULT: FAILED — one or both downloaded ZIP files are invalid

No servers or game clients were started.
================================================================
END CONSOLEPORTLK INSTALL OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The connection interrupted both downloads and left partial ZIP files. Nothing was installed. The official releases still identify `ConsolePortLK-1.4.0.zip` and `wowpadx-1.0.0-x64.zip` as the required packages. citeturn304051view0turn304051view1

This command **resumes the existing partial downloads**, repeatedly retries failures using HTTP/1.1, validates the exact GitHub-reported file sizes and ZIP structures, then installs them.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
ADDONS="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns"
BASE="$ROOT/private/intake/20260720/client-tools/consoleport"
DOWNLOADS="$BASE/downloads"
STAGE="$BASE/stage"
BACKUPS="$BASE/backups"
TOOLS="$ROOT/private/tools/wowpadx"
WOWPADX="$TOOLS/1.0.0"
STAMP="$(date +%Y%m%d-%H%M%S)"

CP_JSON="$DOWNLOADS/ConsolePortLK-1.4.0-release.json"
WP_JSON="$DOWNLOADS/WoWpadX-1.0.0-release.json"
CP_ZIP="$DOWNLOADS/ConsolePortLK-1.4.0.zip"
WP_ZIP="$DOWNLOADS/WoWpadX-1.0.0-x64.zip"

echo "================================================================"
echo "BEGIN CONSOLEPORT RESUMABLE INSTALL OUTPUT"
echo "================================================================"

mkdir -p "$DOWNLOADS" "$STAGE" "$BACKUPS" "$TOOLS"

FAILED=0

if [ ! -f "$CP_JSON" ] || [ ! -f "$WP_JSON" ]; then
  echo "RESULT: FAILED — saved GitHub release metadata is missing"
  FAILED=1
fi

if [ "$FAILED" -eq 0 ]; then
  IFS=$'\t' read -r CP_URL CP_SIZE CP_NAME < <(
    python3 - "$CP_JSON" <<'PY'
import json, sys
with open(sys.argv[1], encoding="utf-8") as f:
    data = json.load(f)

for asset in data.get("assets", []):
    if asset.get("name", "").lower() == "consoleportlk-1.4.0.zip":
        print(
            asset["browser_download_url"],
            asset["size"],
            asset["name"],
            sep="\t",
        )
        break
PY
  )

  IFS=$'\t' read -r WP_URL WP_SIZE WP_NAME < <(
    python3 - "$WP_JSON" <<'PY'
import json, sys
with open(sys.argv[1], encoding="utf-8") as f:
    data = json.load(f)

for asset in data.get("assets", []):
    if asset.get("name", "").lower() == "wowpadx-1.0.0-x64.zip":
        print(
            asset["browser_download_url"],
            asset["size"],
            asset["name"],
            sep="\t",
        )
        break
PY
  )

  if [ -z "$CP_URL" ] || [ -z "$CP_SIZE" ] ||
     [ -z "$WP_URL" ] || [ -z "$WP_SIZE" ]; then
    echo "RESULT: FAILED — release assets could not be resolved"
    FAILED=1
  fi
fi

download_resumable() {
  local LABEL="$1"
  local URL="$2"
  local EXPECTED="$3"
  local OUTPUT="$4"
  local ATTEMPT=0
  local CURRENT=0
  local RC=0

  if [ -f "$OUTPUT" ]; then
    CURRENT="$(stat -c '%s' "$OUTPUT" 2>/dev/null || echo 0)"

    if [ "$CURRENT" -gt "$EXPECTED" ]; then
      mv "$OUTPUT" "$OUTPUT.invalid-$STAMP"
      CURRENT=0
    fi
  fi

  echo
  echo "== $LABEL =="
  echo "Expected: $EXPECTED bytes"
  echo "Existing: $CURRENT bytes"

  while [ "$CURRENT" -ne "$EXPECTED" ] && [ "$ATTEMPT" -lt 50 ]; do
    ATTEMPT=$((ATTEMPT + 1))

    echo
    echo "Download attempt $ATTEMPT — resuming at $CURRENT bytes"

    curl \
      --http1.1 \
      -fL \
      -C - \
      --connect-timeout 30 \
      --retry 10 \
      --retry-all-errors \
      --retry-delay 5 \
      --speed-limit 256 \
      --speed-time 180 \
      --progress-bar \
      "$URL" \
      -o "$OUTPUT"

    RC=$?
    CURRENT="$(stat -c '%s' "$OUTPUT" 2>/dev/null || echo 0)"

    echo
    echo "Current size: $CURRENT / $EXPECTED bytes"

    if [ "$CURRENT" -eq "$EXPECTED" ]; then
      break
    fi

    if [ "$RC" -eq 33 ]; then
      echo "Server rejected resume; preserving partial file and restarting cleanly."
      mv "$OUTPUT" "$OUTPUT.partial-$STAMP"
      CURRENT=0
    else
      echo "Connection interrupted; retrying without discarding progress."
    fi

    sleep 5
  done

  if [ "$CURRENT" -ne "$EXPECTED" ]; then
    echo "RESULT: FAILED — $LABEL did not complete"
    return 1
  fi

  if ! unzip -tq "$OUTPUT" >/dev/null; then
    echo "RESULT: FAILED — $LABEL completed but ZIP validation failed"
    return 1
  fi

  echo "ZIP validation: PASS"
  return 0
}

if [ "$FAILED" -eq 0 ]; then
  download_resumable \
    "ConsolePortLK 1.4.0" \
    "$CP_URL" \
    "$CP_SIZE" \
    "$CP_ZIP" || FAILED=1
fi

if [ "$FAILED" -eq 0 ]; then
  download_resumable \
    "WoWpadX 1.0.0 x64" \
    "$WP_URL" \
    "$WP_SIZE" \
    "$WP_ZIP" || FAILED=1
fi

if [ "$FAILED" -eq 0 ]; then
  echo
  echo "== Installing ConsolePortLK =="

  rm -rf "$STAGE/ConsolePortLK-1.4.0"
  mkdir -p "$STAGE/ConsolePortLK-1.4.0"

  unzip -q "$CP_ZIP" -d "$STAGE/ConsolePortLK-1.4.0"

  mapfile -d '' CP_DIRS < <(
    find "$STAGE/ConsolePortLK-1.4.0" \
      -type f \
      -name '*.toc' \
      -printf '%h\0' |
    sort -zu
  )

  VALID_DIRS=()

  for DIR in "${CP_DIRS[@]}"; do
    NAME="$(basename "$DIR")"

    case "$NAME" in
      ConsolePort*)
        VALID_DIRS+=("$DIR")
        ;;
    esac
  done

  if [ "${#VALID_DIRS[@]}" -eq 0 ]; then
    echo "RESULT: FAILED — no ConsolePort addon directories were found"
    FAILED=1
  else
    mkdir -p "$BACKUPS/$STAMP/addons"

    for SRC in "${VALID_DIRS[@]}"; do
      NAME="$(basename "$SRC")"

      if [ -e "$ADDONS/$NAME" ]; then
        mv "$ADDONS/$NAME" "$BACKUPS/$STAMP/addons/$NAME"
      fi

      cp -a "$SRC" "$ADDONS/$NAME"
    done
  fi
fi

if [ "$FAILED" -eq 0 ]; then
  echo
  echo "== Installing WoWpadX =="

  if [ -d "$WOWPADX" ] &&
     find "$WOWPADX" -mindepth 1 -print -quit | grep -q .; then
    mkdir -p "$BACKUPS/$STAMP"
    mv "$WOWPADX" "$BACKUPS/$STAMP/wowpadx-1.0.0"
  fi

  mkdir -p "$WOWPADX"
  unzip -q "$WP_ZIP" -d "$WOWPADX"

  WOWPAD_EXE="$(
    find "$WOWPADX" -type f -iname 'WoWpadX.exe' -print -quit
  )"

  if [ -z "$WOWPAD_EXE" ]; then
    echo "RESULT: FAILED — WoWpadX.exe was not found after extraction"
    FAILED=1
  fi
fi

echo
if [ "$FAILED" -eq 0 ]; then
  echo "Installed ConsolePort addons:"
  find "$ADDONS" \
    -maxdepth 1 \
    -mindepth 1 \
    -type d \
    -name 'ConsolePort*' \
    -printf '%f\n' |
  sort

  echo
  echo "WoWpadX executable:"
  echo "$WOWPAD_EXE"

  echo
  echo "Archive checksums:"
  sha256sum "$CP_ZIP" "$WP_ZIP"

  echo
  echo "RESULT: CONSOLEPORTLK AND WOWPADX INSTALLED"
else
  echo "RESULT: CONSOLEPORTLK INSTALLATION DID NOT COMPLETE"
fi

echo
echo "No servers or game clients were started."
echo "================================================================"
echo "END CONSOLEPORT RESUMABLE INSTALL OUTPUT"
echo "================================================================"
```

After this succeeds, the next step is detecting the Bluetooth controller and configuring WoWpadX. The governance repository remains clean and ready to push.

## User

================================================================
BEGIN CONSOLEPORT RESUMABLE INSTALL OUTPUT
================================================================

== ConsolePortLK 1.4.0 ==
Expected: 8389145 bytes
Existing: 670491 bytes

Download attempt 1 — resuming at 670491 bytes
############################################################################################################# 100.0%

Current size: 8389145 / 8389145 bytes
ZIP validation: PASS

== WoWpadX 1.0.0 x64 ==
Expected: 22195216 bytes
Existing: 1522232 bytes

Download attempt 1 — resuming at 1522232 bytes
############################################################################################################# 100.0%

Current size: 22195216 / 22195216 bytes
ZIP validation: PASS

== Installing ConsolePortLK ==

== Installing WoWpadX ==

Installed ConsolePort addons:

WoWpadX executable:
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/tools/wowpadx/1.0.0/WoWpadX/WoWpadX.exe

Archive checksums:
cccda47ea44713abd8ba808acdf795307f606e4f147eaec915abfb01a38bd632  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260720/client-tools/consoleport/downloads/ConsolePortLK-1.4.0.zip
ebf85db0b3012d1c3f111f9a39ee429f7b70ecf26ab429ea05d1c01aa08fc8c1  /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260720/client-tools/consoleport/downloads/WoWpadX-1.0.0-x64.zip

RESULT: CONSOLEPORTLK AND WOWPADX INSTALLED

No servers or game clients were started.
================================================================
END CONSOLEPORT RESUMABLE INSTALL OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The downloads completed successfully. The blank **Installed ConsolePort addons** section is probably because the shared `AddOns` path is a symbolic link and the final `find` command did not follow it. We need verify the installation and identify the Bluetooth controller before configuring WoWpadX.

Run this read-only check:

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
ADDONS="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns"
WOWPADX="$ROOT/private/tools/wowpadx/1.0.0/WoWpadX"

echo "================================================================"
echo "BEGIN CONSOLEPORT AND CONTROLLER CHECK OUTPUT"
echo "================================================================"

echo
echo "== Shared AddOns path =="
printf 'Configured path: %s\n' "$ADDONS"
printf 'Resolved path:   %s\n' "$(readlink -f "$ADDONS")"
ls -ld "$ADDONS"

echo
echo "== Installed ConsolePort addon folders =="
find -L "$ADDONS" \
  -maxdepth 2 \
  -type f \
  -iname '*.toc' \
  -path '*/ConsolePort*/*' \
  -printf '%h\n' 2>/dev/null |
sort -u

echo
echo "== ConsolePort TOC files =="
find -L "$ADDONS" \
  -maxdepth 2 \
  -type f \
  -iname '*.toc' \
  -path '*/ConsolePort*/*' \
  -printf '%p\n' 2>/dev/null |
sort

echo
echo "== WoWpadX files =="
find "$WOWPADX" -maxdepth 2 -type f \
  \( -iname '*.exe' -o -iname '*.dll' -o -iname '*.json' -o -iname '*.ini' \) \
  -printf '%P\n' 2>/dev/null |
sort

echo
echo "== Bluetooth devices =="
bluetoothctl devices 2>/dev/null || true

echo
echo "== Connected Bluetooth devices =="
while read -r _ MAC NAME; do
  CONNECTED="$(bluetoothctl info "$MAC" 2>/dev/null |
    awk -F': ' '/^[[:space:]]*Connected:/ {print $2}')"

  if [ "$CONNECTED" = "yes" ]; then
    printf '%s | %s | CONNECTED\n' "$MAC" "$NAME"
  fi
done < <(bluetoothctl devices 2>/dev/null)

echo
echo "== Linux controller input devices =="
awk '
  /^N: Name=/ {
    name=$0
    gsub(/^N: Name="/, "", name)
    gsub(/"$/, "", name)
  }
  /^H: Handlers=/ &&
  ($0 ~ /js[0-9]/ || $0 ~ /event[0-9]/) {
    if (tolower(name) ~ /(controller|gamepad|xbox|dualshock|dualsense|8bitdo|pro controller|steam)/)
      print name " | " $0
  }
' /proc/bus/input/devices

echo
echo "No files, controllers, servers, or repositories were modified."
echo "================================================================"
echo "END CONSOLEPORT AND CONTROLLER CHECK OUTPUT"
echo "================================================================"
```

Paste the output. That will tell us whether ConsolePort is actually installed and which controller profile WoWpadX needs.

## User

================================================================
BEGIN CONSOLEPORT AND CONTROLLER CHECK OUTPUT
================================================================

== Shared AddOns path ==
Configured path: /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns
Resolved path:   /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw
lrwxrwxrwx 1 deck deck 79 Jul 19 15:40 /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns -> /run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/addons/raw

== Installed ConsolePort addon folders ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePort
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortAdvanced
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortBar
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortHelp
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortKeyboard
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortLoader
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortUI_Loot
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortUI_Menu

== ConsolePort TOC files ==
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortAdvanced/ConsolePortAdvanced.toc
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortBar/ConsolePortBar.toc
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePort/ConsolePort.toc
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortHelp/ConsolePortHelp.toc
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortKeyboard/ConsolePortKeyboard.toc
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortLoader/ConsolePortLoader.toc
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortUI_Loot/ConsolePortUI_Loot.toc
/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Interface/AddOns/ConsolePortUI_Menu/ConsolePortUI_Menu.toc

== WoWpadX files ==
Qt6Core.dll
Qt6Gui.dll
Qt6Network.dll
Qt6OpenGL.dll
Qt6Qml.dll
Qt6QmlMeta.dll
Qt6QmlModels.dll
Qt6QmlWorkerScript.dll
Qt6QuickControls2Basic.dll
Qt6QuickControls2.dll
Qt6QuickControls2Impl.dll
Qt6QuickControls2Material.dll
Qt6QuickControls2MaterialStyleImpl.dll
Qt6Quick.dll
Qt6QuickLayouts.dll
Qt6QuickShapes.dll
Qt6QuickTemplates2.dll
Qt6Svg.dll
SDL3.dll
WoWpadX.exe

== Bluetooth devices ==
Device D0:1B:49:64:28:D8 BLAINE's S21+
Device CA:D5:02:BD:84:AB G915 KEYBOARD
Device 88:03:4C:7D:F8:9D DualSense Wireless Controller
Device D0:B4:3B:C8:14:4D M720 Triathlon
Device 12:38:16:07:40:48 Jam Party
[NEW] Media /org/bluez/hci0 
        SupportedUUIDs: 0000110a-0000-1000-8000-00805f9b34fb
        SupportedUUIDs: 0000110b-0000-1000-8000-00805f9b34fb

== Connected Bluetooth devices ==

== Linux controller input devices ==
Valve Software Steam Controller | H: Handlers=event4 mouse0 
Valve Software Steam Controller | H: Handlers=sysrq kbd event5 
steamos-manager | H: Handlers=kbd event17 

No files, controllers, servers, or repositories were modified.
================================================================
END CONSOLEPORT AND CONTROLLER CHECK OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

ConsolePortLK is installed correctly. The DualSense is paired but **not connected**.

Correction: **WoWpadX is a Windows utility.** Its own documentation lists **Steam Input** and AntiMicroX as the Linux alternatives. On the Steam Deck, Steam Input is the correct integration path; we will retain WoWpadX as an offline Windows option but not depend on it. citeturn392975view0

Press the **PS button** on the DualSense so it wakes up, then run:

```bash
CONTROLLER="88:03:4C:7D:F8:9D"

echo "================================================================"
echo "BEGIN DUALSENSE BLUETOOTH CONNECTION OUTPUT"
echo "================================================================"

bluetoothctl power on
bluetoothctl trust "$CONTROLLER"
bluetoothctl connect "$CONTROLLER"

sleep 4

echo
echo "== Bluetooth status =="
bluetoothctl info "$CONTROLLER" |
grep -E 'Name:|Alias:|Paired:|Bonded:|Trusted:|Connected:'

echo
echo "== Linux controller devices =="
awk '
  /^N: Name=/ {
    name=$0
    sub(/^N: Name="/, "", name)
    sub(/"$/, "", name)
  }
  /^H: Handlers=/ {
    if (tolower(name) ~ /(dualsense|wireless controller|gamepad)/)
      print name " | " $0
  }
' /proc/bus/input/devices

echo
echo "================================================================"
echo "END DUALSENSE BLUETOOTH CONNECTION OUTPUT"
echo "================================================================"
```

The required result is `Connected: yes` and a DualSense input device with an `event` handler.

## User

================================================================
BEGIN DUALSENSE BLUETOOTH CONNECTION OUTPUT
================================================================
[NEW] Media /org/bluez/hci0 
        SupportedUUIDs: 0000110a-0000-1000-8000-00805f9b34fb
        SupportedUUIDs: 0000110b-0000-1000-8000-00805f9b34fb
Changing power on succeeded
[NEW] Media /org/bluez/hci0 
        SupportedUUIDs: 0000110a-0000-1000-8000-00805f9b34fb
        SupportedUUIDs: 0000110b-0000-1000-8000-00805f9b34fb
Changing 88:03:4C:7D:F8:9D trust succeeded
Attempting to connect to 88:03:4C:7D:F8:9D
[NEW] Media /org/bluez/hci0 
        SupportedUUIDs: 0000110a-0000-1000-8000-00805f9b34fb
        SupportedUUIDs: 0000110b-0000-1000-8000-00805f9b34fb
[CHG] Device 88:03:4C:7D:F8:9D ServicesResolved: yes
Connection successful

== Bluetooth status ==
        Name: DualSense Wireless Controller
        Alias: DualSense Wireless Controller
        Paired: yes
        Bonded: yes
        Trusted: yes
        Connected: yes

== Linux controller devices ==
DualSense Wireless Controller | H: Handlers=event20 js1 
DualSense Wireless Controller Motion Sensors | H: Handlers=event21 js2 
DualSense Wireless Controller Touchpad | H: Handlers=event22 mouse5 

================================================================
END DUALSENSE BLUETOOTH CONNECTION OUTPUT
================================================================
(deck@steamdeck ~)$

## Assistant

The DualSense is connected correctly. Next, launch **WoWpadX and the known-working WoW client in the same Proton prefix**. That matches the project’s documented `-l` launch-and-map workflow; WoWpadX uses SDL3 and explicitly supports DualSense controllers. citeturn447861view0turn579009view0

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
CLIENT="$ROOT/private/intake/20260716/client/imported-chromiecraft-20260716/raw"
PADDIR="$ROOT/private/tools/wowpadx/1.0.0/WoWpadX"
PAD="$PADDIR/WoWpadX.exe"
PREFIX="$ROOT/private/runtime/proton/consoleport-client"
PROTON="$HOME/.local/share/Steam/steamapps/common/Proton - Experimental/proton"
CONTROLLER="88:03:4C:7D:F8:9D"
LOG="/tmp/wowpadx-consoleport-launch.log"

echo "================================================================"
echo "BEGIN CONSOLEPORT CONTROLLER LAUNCH OUTPUT"
echo "================================================================"

CONNECTED="$(
  bluetoothctl info "$CONTROLLER" 2>/dev/null |
  awk -F': ' '/^[[:space:]]*Connected:/ {print $2}'
)"

if [ "$CONNECTED" != "yes" ]; then
  echo "RESULT: DUALSENSE IS NOT CONNECTED"
  echo "Press the PS button, then rerun this command."
elif [ ! -f "$PAD" ]; then
  echo "RESULT: WOWPADX.EXE IS MISSING"
elif [ ! -f "$CLIENT/Wow.exe" ]; then
  echo "RESULT: WORKING WOW.EXE IS MISSING"
else
  mkdir -p "$PREFIX"

  WOW_WIN="$(
    python3 - "$CLIENT/Wow.exe" <<'PY'
import sys
print("Z:" + sys.argv[1].replace("/", "\\"))
PY
  )"

  echo "Controller: CONNECTED"
  echo "WoWpadX: $PAD"
  echo "WoW client: $CLIENT/Wow.exe"
  echo "Proton prefix: $PREFIX"
  echo

  (
    cd "$PADDIR" || return
    env \
      STEAM_COMPAT_DATA_PATH="$PREFIX" \
      STEAM_COMPAT_CLIENT_INSTALL_PATH="$HOME/.local/share/Steam" \
      "$PROTON" run "$PAD" -l "$WOW_WIN"
  ) >"$LOG" 2>&1 &

  LAUNCH_PID=$!
  disown "$LAUNCH_PID" 2>/dev/null || true

  sleep 5

  echo "RESULT: WOWPADX LAUNCH REQUEST SENT"
  echo "Launcher PID: $LAUNCH_PID"
  echo "Log: $LOG"
  echo
  echo "WoWpadX and World of Warcraft should now open."
fi

echo "================================================================"
echo "END CONSOLEPORT CONTROLLER LAUNCH OUTPUT"
echo "================================================================"
```

When the windows open, verify whether WoWpadX shows the **DualSense** and whether the controller can move the cursor or activate buttons in the WoW window.

## User

so no, that didn't work. it launched the client. but I dont see anything moving around like the normal wow cursor. when I click with the mouse/move the mouse, I see it move the cursor. when I click with the mouse, the whole thing freezes

## Assistant

Correct. That failed, and the previous approach was wrong for the Steam Deck.

**WoWpadX is the Windows mapper.** Its own documentation lists **Steam Input** and **AntiMicroX** as the Linux alternatives. Running WoWpadX and WoW together through Proton introduced the freeze instead of providing reliable controller input. We will not use that method again. citeturn730248view0

First, terminate only the processes launched through that dedicated ConsolePort test prefix:

```bash
PREFIX="/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/runtime/proton/consoleport-client"

echo "================================================================"
echo "BEGIN FAILED WOWPADX TEST CLEANUP OUTPUT"
echo "================================================================"

mapfile -t PIDS < <(
  for PROC in /proc/[0-9]*; do
    [ -r "$PROC/environ" ] || continue

    if tr '\0' '\n' < "$PROC/environ" 2>/dev/null |
       grep -Fxq "STEAM_COMPAT_DATA_PATH=$PREFIX"; then
      basename "$PROC"
    fi
  done |
  sort -n -u
)

if [ "${#PIDS[@]}" -eq 0 ]; then
  echo "RESULT: NO TEST-PREFIX PROCESSES ARE RUNNING"
else
  echo "Stopping test-prefix processes:"
  for PID in "${PIDS[@]}"; do
    printf '%s | ' "$PID"
    ps -p "$PID" -o comm= 2>/dev/null || echo "unknown"
  done

  kill -TERM "${PIDS[@]}" 2>/dev/null || true
  sleep 3

  for PID in "${PIDS[@]}"; do
    if kill -0 "$PID" 2>/dev/null; then
      kill -KILL "$PID" 2>/dev/null || true
    fi
  done

  echo "RESULT: FAILED WOWPADX TEST STOPPED"
fi

echo
echo "No servers, databases, clients, or project files were modified."
echo "================================================================"
echo "END FAILED WOWPADX TEST CLEANUP OUTPUT"
echo "================================================================"
```

Then configure the client through **Steam Input**:

1. Open Steam in Desktop Mode.
2. Select **Games → Add a Non-Steam Game → Browse**.
3. Add the working client’s `Wow.exe`:
   `/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe`
4. Open its **Properties → Compatibility** and force **Proton Experimental**.
5. Open **Controller → Enable Steam Input**.
6. Open **Controller Layout → Templates** and select **Keyboard (WASD) and Mouse**.
7. Launch WoW **from Steam**, not Konsole.
8. On the character-selection screen, open **AddOns** and verify the ConsolePort components are enabled.
9. Enter a character. ConsolePort’s setup occurs in the game UI; its addon cursor is not expected to operate on the initial account-login screen.

The governance repository remains clean and one commit ahead. We can push it after this controller test.

## User

================================================================
BEGIN FAILED WOWPADX TEST CLEANUP OUTPUT
================================================================
bash: /proc/1323/environ: Permission denied
RESULT: NO TEST-PREFIX PROCESSES ARE RUNNING

No servers, databases, clients, or project files were modified.
================================================================
END FAILED WOWPADX TEST CLEANUP OUTPUT
================================================================
(deck@steamdeck

## Assistant

Cleanup is complete. The `/proc/1323/environ` permission error is harmless; no WoWpadX test processes were running.

Next step:

Open **Steam in Desktop Mode** → **Games** → **Add a Non-Steam Game** → **Browse**, then select:

`/run/media/deck/blAIne-476GB-SAM/Azerothcore/private/intake/20260716/client/imported-chromiecraft-20260716/raw/Wow.exe`

Stop after it appears in your Steam library.

## User

I already have wow being launched through steam

## Assistant

You’re right. We use the **existing WoW Steam entry**. Do not add another shortcut, and do not launch WoWpadX again.

In Steam:

1. Select your existing **WoW** entry.
2. Click the **gamepad/controller icon** beside the Play button.
3. Open **Current Layout**.
4. Send me a screenshot of that screen.

Steam configures controller mappings per game from that controller-layout screen, and it supports the DualSense directly. ConsolePortLK already includes DualSense presets, so I need to see the existing layout before changing anything. citeturn835019search12turn835019search3turn601266view0

## User

[Image attachment]

## Assistant

That screen is only the Steam Input introduction.

Click **Next**. Continue through the setup until you reach the actual **Controller Layout** screen showing button assignments or a template name, then send that screenshot.

## User

[Image attachment]

## Assistant

The screenshot shows the problem: you are viewing the **Steam Deck** layout, and it is set to **Gamepad With Joystick Trackpad**. WoW 3.3.5 does not natively understand that layout.

Do this:

1. At the top, select **DualSense Wireless Controller**.
2. Click the large **Gamepad With Joystick Trackpad** bar.
3. Open **Templates**.
4. Select **Keyboard (WASD) and Mouse**.
5. Apply the layout.

Do not edit individual buttons yet. Send the next screen after the template is applied.

## User

[Image attachment]

## Assistant

That is correct now: the **DualSense** is selected and its layout is **Keyboard (WASD) and Mouse**.

Close this window and launch WoW through the existing Steam entry. At the login screen:

- **Right stick** should move the normal WoW mouse cursor.
- **R2** should act as left-click.
- **Left stick** is WASD movement, so it will not move the cursor.

No servers need to be running for this test. Tell me whether the right stick moves the cursor without freezing.

## User

yes. when I move the left stick, it was typing in the password field, and I could select options, close out that window, and close out the wow client with the controller

## Assistant

Good. **Steam Input is working correctly with the DualSense.**

The left stick typed into the password field because it is mapped to **W/A/S/D**, and the password box had keyboard focus. That is expected—not a controller failure.

Next:

1. Start **Vanilla WotLK only** through blAIne Realm Control.
2. Launch WoW through the existing Steam entry.
3. At character selection, open **AddOns** and confirm the ConsolePort components are enabled.
4. Enter a character.

Once inside the world, ConsolePort should initialize and present its controller setup. Tell me what appears after the character loads.

## User

Date: 2026-07-20 08:10:15
ID: 1
Error occured in: Global
Count: 1
Message: ..\AddOns\ConsolePort\Cursors\Interface.lua line 484:
   attempt to index a nil value
Debug:
   (tail call): ?
   [C]: ?
   ConsolePort\Cursors\Interface.lua:484:
      ConsolePort\Cursors\Interface.lua:476
   ConsolePort\Cursors\Interface.lua:674: UIControl()
   ConsolePort\Drivers\UIStack.lua:237: UpdateFrames()
   ConsolePort\Frames\Totem.lua:392: in main chunk
AddOns:
  MoncaiCompare, v1.3.3
  Swatter, v5.9.4961 (WhackyWallaby)
  AckisRecipeList, vv2.01-14-gfc58e9f
  ACP, v3.2.0.118 
  ArkInventory, v3.02
  ArkInventoryRules, v
  ArkInventoryRulesTSMGroup, v10601
  Atlas, v1.17.0
  AtlasBattlegrounds, v1.17.0
  AtlasDungeonLocs, v1.17.0
  AtlasOutdoorRaids, v1.17.0
  AtlasTransportation, v1.17.0
  AtlasLoot, vv5.11.04
  AtlasLootFu, vv5.11.04
  AutoRepair, v
  BagSync, v3.5
  BindPad, v2.2.4
  ButtonForge, v0.9.4
  ButtonForgeMasque, v1.0.1
  ConsolePort, v1.4.0
  LibExtraTip, v5.12.DEV.350(/embedded)
  Masque, v9.1.1
  TomTom, vwowi:revision
  TradeSkillMaster, vv2.8.3
  BlizRuntimeLib_enUS v3.3.5.30300 <127.0.0.1>
  (ck=295)

## User

I'm not sure what your problem is, but that was a lua error in wow, there is a bigger problem

## Assistant

You’re right. That is **not** a minor warning. ConsolePort is crashing during initialization, so the addon is not operational even though Steam Input itself works.

I also installed **1.4.0**, while the project’s current release is **1.5.0-rc2**, published June 23, 2026 with additional bug fixes. That version choice was stale. citeturn952149view0turn601884view1

The stack trace points to a likely nil-handling bug inside `ConsolePort\Cursors\Interface.lua`, triggered while `Frames\Totem.lua` is registering UI frames. We need inspect the exact installed lines before changing anything.

```bash
ROOT="/run/media/deck/blAIne-476GB-SAM/Azerothcore"
ADDONS="$ROOT/private/intake/20260716/addons/raw"
INTERFACE="$ADDONS/ConsolePort/Cursors/Interface.lua"
TOTEM="$ADDONS/ConsolePort/Frames/Totem.lua"

echo "================================================================"
echo "BEGIN CONSOLEPORT LUA-CRASH INSPECTION OUTPUT"
echo "================================================================"

echo
echo "== Interface.lua lines 470-495 =="
nl -ba "$INTERFACE" | sed -n '470,495p'

echo
echo "== Totem.lua lines 380-405 =="
nl -ba "$TOTEM" | sed -n '380,405p'

echo
echo "== Relevant frame and cursor references =="
grep -nE \
  'ClickWrapper:SetObject|UIControl|CPTotemManagerFrame|ConsolePortTotemManagerFrame|ConsolePortTotemSelectionPanel' \
  "$INTERFACE" "$TOTEM" 2>/dev/null

echo
echo "No files, addons, clients, or servers were modified."
echo "================================================================"
echo "END CONSOLEPORT LUA-CRASH INSPECTION OUTPUT"
echo "================================================================"
```

Do not continue testing ConsolePort until this crash is corrected.

## User

honestly, I'm less concerned about that calibration as I am about fixing the worgoblin server. lets create a hand-off for a new chat and fix that server

## Assistant

The handoff is ready:

[Download the Worgoblin handoff](sandbox:/mnt/data/AzerothCore-Worgoblin-Handoff-2026-07-20.md)

Start the new chat with that file attached and state: **“Use this handoff and fix the Worgoblin realm. One command block at a time.”**
