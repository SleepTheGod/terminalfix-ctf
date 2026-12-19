# Building a TerminalFix CTF — Reproducing a ClickFix Intrusion in One Bash Script

*A fake Cloudflare page, a pasted command, and two hours to full domain compromise — rebuilt as a runnable lab.*

**Writeup by Taylor Christian Newsome**

---

## Intro

A recent incident report described an attack with no exploit, no macro, and no attachment. A victim visited a compromised business website, saw a fake Cloudflare "verify you are human" page, and was told to open Windows Terminal and paste a command. That command downloaded a toolkit, hid it, set persistence, and launched a validly signed commercial loader. Just over an hour later, a human operator was on the keyboard — dumping SAM/SYSTEM/SECURITY hives, moving laterally to a server, and disabling Defender.

This lab is a **safe behavioral emulation**, not a full reproduction of a Windows intrusion. It creates local forensic artifacts for investigating the simulated process chain, persistence, staging, credential-file archive, and C2 telemetry. It does not execute a Windows payload, access real credentials, modify Defender, or establish a C2 connection.

---

## What the CTF reproduces

- A fake Cloudflare-style verification page served on localhost.
- A harmless local command displayed for the player to copy.
- A simulated `wt.exe → conhost --headless → powershell.exe` process chain in an event log.
- Download and extraction of a ZIP containing harmless lab files.
- A hidden staging directory.
- A simulated `HKCU\\...\\Run` persistence artifact named `snowflake`.
- A text file styled as a fictional *War and Peace* carrier, with a stage marker.
- Backup-vendor-themed staging folders (`CommvaultCompleteBackup`, `ArcserveUDP`, `AzureRecoveryServices`).
- Fictional SAM/SYSTEM/SECURITY hive files packaged into a real ZIP archive.
- A second-C2-channel telemetry artifact (`client.py`) that makes no network connection.
- A simulated Defender-tampering event.
- A flag recovered by following the evidence.

**The player's job:** trace the chain across the hidden staging folder, the Run-key artifact, and the *War and Peace* carrier to reassemble the flag.

---

## Detection takeaways

> **Correlate headless console processes with script interpreters and download activity.** The exact parent/child chain matters less than the complete sequence and its surrounding user activity.

> **Hunt PSReadLine history for suspicious verification-lure strings**, such as `get_verify?i=`, `debug_info?i=`, `&runned=`, and `I am not a robot - Cloudflare ID:`.

> **Investigate unexpected hidden or system-attributed staging directories**, especially when they appear alongside archive extraction or script execution.

> **Treat access to SAM and SYSTEM as a high-severity credential exposure.** In a real incident, follow your organization's credential-compromise and host-recovery procedures.

> **Treat SECURITY hive exposure as potentially exposing LSA secrets.** Assess affected service credentials and machine-account trust, then rotate them according to your incident-response plan.

---

## The script

Save the following as `terminalfix_ctf.sh`.

```bash
#!/usr/bin/env bash
# terminalfix_ctf.sh
# Self-contained, harmless TerminalFix forensic CTF.
#
# Usage:
#   ./terminalfix_ctf.sh setup
#   ./terminalfix_ctf.sh serve
#   ./terminalfix_ctf.sh victim
#   ./terminalfix_ctf.sh solve
#   ./terminalfix_ctf.sh clean

set -Eeuo pipefail

ROOT="/tmp/tfctf"
PORT="8080"
FLAG="flag{7erm1n4lf1x_c10udfl4r3}"

WWW="$ROOT/www"
VICTIM="$ROOT/victim"
STAGING="$ROOT/staging"

die() {
    echo "[!] $*" >&2
    exit 1
}

require() {
    command -v "$1" >/dev/null 2>&1 ||
        die "Missing dependency: $1"
}

cmd_setup() {
    require zip

    rm -rf -- "$ROOT"
    mkdir -p "$WWW" "$VICTIM" "$STAGING"

    # Harmless loader simulation.
    cat > "$STAGING/bin" <<'EOF'
#!/usr/bin/env bash
set -euo pipefail

DIR="$(cd "$(dirname "$0")" && pwd)"

echo "[SIMULATION] Loader execution recorded."
echo "[SIMULATION] Carrier: $DIR/payload.dll"
echo "[SIMULATION] No executable DLL is loaded."
EOF

    chmod 700 "$STAGING/bin"

    # Fictional text carrier, NOT an executable DLL.
    cat > "$STAGING/payload.dll" <<'EOF'
It was in July, 1805, and the speaker was the well-known Anna Pavlovna
Scherer, maid of honor and favorite of the Empress Marya Fedorovna.

ACTIVATE:stage2

With these words she greeted Prince Vasili Kuragin, a man of high rank
and importance, who was the first to arrive at her reception.
EOF

    # Harmless second-stage artifact generator.
    cat > "$STAGING/stage2.sh" <<'EOF'
#!/usr/bin/env bash
set -Eeuo pipefail

DIR="$(cd "$(dirname "$0")" && pwd)"
ART="$DIR/artifacts"
FLAG="flag{7erm1n4lf1x_c10udfl4r3}"

mkdir -p \
    "$ART/CommvaultCompleteBackup" \
    "$ART/ArcserveUDP" \
    "$ART/AzureRecoveryServices"

chmod 700 "$ART" "$ART"/*

for hive in SAM SYSTEM SECURITY; do
    printf 'SIMULATED-HIVE-%s\n' "$hive" \
        > "$ART/$hive.hive"
done

# Create a genuine ZIP containing fictional forensic artifacts.
(
    cd "$ART"
    zip -q 123.zip SAM.hive SYSTEM.hive SECURITY.hive
)

# Remove the loose fictional artifacts.
rm -f "$ART/SAM.hive" \
      "$ART/SYSTEM.hive" \
      "$ART/SECURITY.hive"

# Preserve a flag fragment for the investigation.
printf 'FLAG_PART1=%s\n' \
    "${FLAG:0:18}" \
    > "$ART/ArcserveUDP/.stage2.log"

echo "[SIMULATION] Stage-two artifacts generated."
echo "[SIMULATION] No credentials were accessed or transmitted."
EOF

    chmod 700 "$STAGING/stage2.sh"

    # Package the fictional toolkit.
    (
        cd "$STAGING"
        zip -q "$WWW/251.zip" bin payload.dll stage2.sh
    )

    # Local-only demonstration page.
    cat > "$WWW/index.html" <<'HTML'
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Just a moment...</title>
<style>
* { box-sizing:border-box; }
body {
    background:#f5f5f5;
    color:#222;
    font-family:Arial,sans-serif;
    display:grid;
    place-items:center;
    min-height:100vh;
    margin:0;
}
.box {
    background:white;
    padding:35px;
    width:min(520px,92%);
    border:1px solid #ddd;
    border-radius:8px;
    box-shadow:0 5px 25px #0001;
}
.cf { font-size:24px;font-weight:bold;margin-bottom:25px; }
.command {
    background:#171717;
    color:#80e6a1;
    padding:15px;
    border-radius:5px;
    overflow-wrap:anywhere;
    font-family:monospace;
}
button {
    background:#2563eb;
    color:white;
    border:0;
    border-radius:5px;
    padding:12px 18px;
    margin-top:15px;
    cursor:pointer;
}
small { color:#777;display:block;margin-top:20px; }
</style>
</head>
<body>
<div class="box">
    <div class="cf">Cloudflare</div>
    <h2>Verify you are human</h2>
    <p>TerminalFix CTF demonstration.</p>
    <p>Copy the harmless lab simulation command:</p>

    <div class="command" id="cmd">./terminalfix_ctf.sh victim</div>

    <button onclick="
        navigator.clipboard.writeText(
            document.getElementById('cmd').innerText.trim()
        )
    ">Copy command</button>

    <small>Authorized local training environment only.</small>
</div>
</body>
</html>
HTML

    echo "[+] CTF initialized."
    echo "[+] Root: $ROOT"
    echo "[+] Web directory: $WWW"
    echo "[+] Toolkit: $WWW/251.zip"
    echo "[+] Port: $PORT"
}

cmd_serve() {
    [[ -d "$WWW" ]] || die "Run setup first."

    echo "[+] Serving local CTF at http://127.0.0.1:$PORT/"

    cd "$WWW"
    exec python3 -m http.server "$PORT" --bind 127.0.0.1
}

cmd_victim() {
    require curl
    require unzip
    require zip

    [[ -d "$WWW" ]] || die "Run setup first."

    local TK="$VICTIM/.251"

    mkdir -p "$VICTIM"

    echo "[+] Checking local CTF server..."

    curl -sf \
        "http://127.0.0.1:$PORT/251.zip" \
        -o "$VICTIM/251.zip" ||
        die "Cannot reach server. Run ./terminalfix_ctf.sh serve first."

    echo "[+] Download artifact recorded."

    mkdir -p "$TK"
    unzip -qo "$VICTIM/251.zip" -d "$TK"
    chmod 700 "$TK"

    echo "[+] Toolkit extracted into hidden staging directory."

    # Simulated Windows process telemetry.
    mkdir -p "$VICTIM/telemetry"

    cat > "$VICTIM/telemetry/processes.log" <<'EOF'
EVENT 001 | wt.exe
EVENT 002 | conhost.exe --headless
EVENT 003 | powershell.exe
EVENT 004 | archive extraction simulation
EVENT 005 | loader execution simulation
EVENT 006 | stage2 artifact generation
EOF

    # Simulated registry persistence.
    mkdir -p "$VICTIM/runkey"

    printf 'VALUE=snowflake\nTARGET=%s\n' "$TK/bin" \
        > "$VICTIM/runkey/snowflake"

    echo "[+] Simulated Run-key persistence recorded."

    # Execute only the harmless Linux simulation.
    (
        cd "$TK"
        bash ./bin
    )

    echo "[+] Investigating fictional carrier..."

    if grep -q 'ACTIVATE:stage2' "$TK/payload.dll"; then
        bash "$TK/stage2.sh"
    else
        die "Stage-two marker missing."
    fi

    # Simulated secondary C2 telemetry.
    mkdir -p "$VICTIM/python"

    cat > "$VICTIM/python/client.py" <<'EOF'
#!/usr/bin/env python3
# Fictional C2 telemetry artifact.
# Does not establish a network connection.

print("[SIMULATION] Secondary C2 channel identified.")
print("[SIMULATION] Transport: WebSocket-over-TLS")
print("[SIMULATION] Status: NOT CONNECTED")
EOF

    chmod 600 "$VICTIM/python/client.py"

    cat > "$VICTIM/telemetry/defender.log" <<'EOF'
EVENT: DisableAntiSpyware
TYPE: Simulated registry modification
STATUS: Recorded for forensic investigation
EOF

    cat > "$VICTIM/telemetry/exfil.log" <<'EOF'
EVENT: 123.zip created
CONTENT: Fictional SAM/SYSTEM/SECURITY artifacts
NETWORK_TRANSFER: NOT PERFORMED
EOF

    echo "[+] Victim simulation completed."
    echo "[+] Evidence: $VICTIM"
    echo "[+] Run solve to investigate."
}

cmd_solve() {
    local TK="$VICTIM/.251"
    local ART="$TK/artifacts"

    [[ -d "$TK" ]] || die "Run victim first."

    echo
    echo "======================================"
    echo "       TERMINALFIX CTF INVESTIGATION"
    echo "======================================"

    echo
    echo "[1] Hidden staging directory:"
    ls -la "$TK"

    echo
    echo "[2] Simulated process chain:"
    cat "$VICTIM/telemetry/processes.log"

    echo
    echo "[3] Persistence artifact:"
    cat "$VICTIM/runkey/snowflake"

    echo
    echo "[4] War and Peace carrier:"
    grep -n 'ACTIVATE:' "$TK/payload.dll"

    echo
    echo "[5] Backup-vendor staging directories:"
    find "$ART" -maxdepth 2 -type d -print

    echo
    echo "[6] Fictional credential archive:"
    ls -lh "$ART/123.zip"

    echo
    echo "[7] Secondary C2 artifact:"
    cat "$VICTIM/python/client.py"

    echo
    echo "[8] Defender telemetry:"
    cat "$VICTIM/telemetry/defender.log"

    echo
    echo "[9] Exfiltration telemetry:"
    cat "$VICTIM/telemetry/exfil.log"

    echo
    echo "[10] Recovering flag..."

    local PART

    PART="$(
        grep -o 'FLAG_PART1=.*' \
            "$ART/ArcserveUDP/.stage2.log" |
        cut -d= -f2-
    )"

    [[ -n "$PART" ]] || die "Flag fragment missing."

    echo
    echo "======================================"
    echo "FLAG: ${PART}${FLAG:18}"
    echo "======================================"
}

cmd_clean() {
    echo "[+] Removing isolated CTF workspace..."
    rm -rf -- "$ROOT"
    echo "[+] Lab workspace removed."
    echo "[+] No files outside $ROOT were modified."
}

case "${1:-}" in
    setup)  cmd_setup ;;
    serve)  cmd_serve ;;
    victim) cmd_victim ;;
    solve)  cmd_solve ;;
    clean)  cmd_clean ;;
    *)
        echo "Usage: $0 {setup|serve|victim|solve|clean}"
        exit 1
        ;;
esac
```

---

## Running the corrected CTF

### 1. Initialize

```bash
chmod +x terminalfix_ctf.sh
./terminalfix_ctf.sh setup
```

### 2. Start the local web server

In Terminal 1:

```bash
./terminalfix_ctf.sh serve
```

Open `http://127.0.0.1:8080/` in your browser.

### 3. Run the simulation

In Terminal 2:

```bash
./terminalfix_ctf.sh victim
```

### 4. Investigate and recover the flag

```bash
./terminalfix_ctf.sh solve
```

Expected flag:

```text
flag{7erm1n4lf1x_c10udfl4r3}
```

### 5. Clean up

```bash
./terminalfix_ctf.sh clean
```

---

## Mapping to the incident report

| Report element | Lab emulation |
|---|---|
| Fake Cloudflare page | `www/index.html` |
| Toolkit download | Local `curl` download |
| Toolkit extraction | `unzip -d` |
| Hidden staging | `.251` directory |
| Windows process chain | `telemetry/processes.log` |
| `HKCU\\...\\Run` persistence | `runkey/snowflake` |
| Sideloaded DLL | Fictional text carrier |
| Backup-vendor staging | Three simulated directories |
| SAM/SYSTEM/SECURITY theft | Fictional hive files |
| Archive creation | `artifacts/123.zip` |
| Secondary C2 | Offline `client.py` artifact |
| Defender tampering | `telemetry/defender.log` |
| Exfiltration | Offline `telemetry/exfil.log` |

---

## Closing

This is a behavioral emulation for defensive training, not a complete Windows intrusion reproduction. It gives analysts a repeatable evidence trail to inspect without touching real credentials, changing endpoint protection, or communicating with external infrastructure.

The key lesson from the incident is that familiar techniques can become difficult to contain when chained together quickly. Detection engineering should focus on correlating the full sequence — user interaction, script execution, staging, persistence, credential-access indicators, and follow-on activity — rather than relying on one process name or isolated alert.

**Tags:** #CyberSecurity #ThreatHunting #DetectionEngineering #ClickFix #TerminalFix #BlueTeam #CTF #IncidentResponse #DFIR
