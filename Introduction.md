<div align="center">
  <img src="docs/assets/app-icon.png" alt="SSH-wrapped-WSS Official Icon" width="96" height="96" />
  <h1>SSH-wrapped-WSS</h1>
  <p><strong>Secure, firewall-friendly PostgreSQL database tunneling via SSH encapsulated inside WebSockets (WSS).</strong></p>
  <p>
    <a href="#system-architecture">Architecture</a> •
    <a href="#key-features">Key Features</a> •
    <a href="#tech-stack">Tech Stack</a> •
    <a href="#setup-instructions">Setup Instructions</a> •
    <a href="#usage-guide">Usage Guide</a> •
    <a href="docs/TECHNICAL_DOCS.md">Technical Documentation</a>
  </p>
</div>

---

## Overview

**SSH-wrapped-WSS** enables developers to connect local database tools—such as the `psql` CLI—to private PostgreSQL databases running inside isolated Kubernetes or Docker networks without exposing SSH port `22` to the public internet.

Instead of opening dedicated TCP firewall rules or managing bastion VMs, **SSH-wrapped-WSS** embeds an in-memory SSH gateway directly inside a Next.js web application and tunnels raw binary SSH frames over standard HTTPS/WebSocket (`wss://`) ingress. On the developer's workstation, an interactive shell manager (`db-connect.sh`) pairs OpenSSH with `websocat` to wrap SSH traffic inside WebSocket frames, exposing the remote database securely on `127.0.0.1:5433`.

> For protocol internals, HTTP endpoint specifications, state diagrams, and security details, see the full **[Technical Documentation](docs/TECHNICAL_DOCS.md)**.

---

## Key Features

- **Firewall & Ingress Friendly (`WSS` Transport):** Routes all SSH traffic over standard HTTP/HTTPS WebSocket upgrades (`/a/b/c/d` on port `443`), eliminating the need to expose port `22` externally.
- **Zero-Port Embedded SSH Gateway:** Runs an in-memory `ssh2` server inside Next.js using `injectSocket()` and a Node.js `Duplex` stream adapter—no external `sshd` daemon or extra container port required.
- **Pinned Database Destination:** Enforces server-side destination binding (`TARGET_DB_HOST:TARGET_DB_PORT`), preventing clients from pivoting to arbitrary internal cluster hosts.
- **On-Demand Control API:** Dynamically start, stop, and inspect tunnel state (`CONNECTED`, `CONNECTING`, `DISCONNECTED`, `ERROR`) via HTTP `GET`/`POST` requests.
- **HMR-Safe Singleton Management:** Persists active WebSocket and SSH server instances on `globalThis` across Next.js Hot Module Reloads while cleanly recycling `upgrade` listeners.
- **Interactive Local CLI Manager (`db-connect.sh`):**
  - Automatically detects OS/architecture (macOS `arm64`/`x86_64`, Linux `aarch64`/`x86_64`) and installs `websocat` if missing.
  - Manages background tunnel processes with PID tracking (`~/.local/share/websocat-ssh.pid`).
  - Checks for `psql` and offers one-click package manager installation (`brew`, `apt-get`, `dnf`), then connects automatically with `.env` credentials.

---

## System Architecture

<div align="center">
  <img src="docs/assets/architecture-diagram.png" alt="Figure 1: SSH-over-WebSocket Tunneling Architecture" width="100%" />
</div>

### Step-by-Step Flow Explanation

1. **Control Plane Activation (Start Bridge):** An authorized request activates the bridge on the containerized web application pod, initializing the embedded SSH gateway in memory and registering a WebSocket upgrade listener on `/a/b/c/d`.
2. **Local Tunnel Initialization:** On the workstation, the CLI manager reads connection parameters from `.env` and launches OpenSSH with local port forwarding (`127.0.0.1:5433`) and a `websocat` proxy command that converts SSH's binary standard I/O into WebSocket frames.
3. **WebSocket Upgrade & Stream Bridging:** The `websocat` client initiates an encrypted `wss://` handshake through the cluster's HTTPS ingress (port `443`) to `/a/b/c/d`. Once upgraded, the web server endpoint wraps the WebSocket in a bidirectional stream and injects it directly into the embedded SSH gateway.
4. **SSH Authentication & Channel Request:** Over the WebSocket-backed stream, OpenSSH negotiates encryption and authenticates using the configured pod SSH credentials, then requests a direct TCP forwarding channel for the PostgreSQL session.
5. **Internal Database Proxying:** The embedded SSH gateway opens an outbound TCP connection inside the private cluster network to the pinned internal PostgreSQL host and port, piping queries and result sets bidirectionally between `psql` on `127.0.0.1:5433` and the remote database.

> See [Technical Documentation — Section 1 & 2](docs/TECHNICAL_DOCS.md#1-protocol-encapsulation--stream-bridging) for deep-dive details on `Duplex` polyfills, negotiated SSH algorithms, and `startSshDB()` vs. `startSshBridge()`.

---

## Tech Stack

| Layer | Technology / Component | Purpose |
| --- | --- | --- |
| **Web Framework & API** | Next.js (Pages Router), TypeScript | Hosts the HTTP control endpoint (`/api/dev-utilities/tool-management/ssh-tunnel`) and HTTP upgrade interceptor (`/a/b/c/d`) |
| **WebSocket Server** | `ws` (`WebSocketServer`), Node.js `stream.Duplex` | Accepts `noServer` WebSocket upgrades and bridges binary frames into a Node stream |
| **Embedded SSH Server** | `ssh2`, Node.js `net` & `fs` | Authenticates clients, negotiates SSH-2 ciphers/kex, and proxies `tcpip` channels to PostgreSQL |
| **Client Tunnel & Proxy** | OpenSSH (`ssh`), `websocat` | Establishes `-L 127.0.0.1:5433` local port forwarding over a binary WebSocket `ProxyCommand` |
| **Client Automation** | POSIX Shell (`sh` / `bash`), `curl`, `pgrep` | Interactive terminal menu, `.env` parsing, PID tracking, and dependency auto-installation |
| **Target Database** | PostgreSQL (`psql` CLI) | Internal relational database accessed locally via the forwarded port |
| **Deployment Target** | Docker / Kubernetes Pod + TLS Ingress | Runs the Next.js server inside the private cluster behind port `443` ingress |

---

## Setup Instructions

> **Repository Note:** This repository contains the core tunnel modules ([`db-connect.sh`](db-connect.sh), [`lib/ssh-tunnel.ts`](lib/ssh-tunnel.ts), and [`pages/api/dev-utilities/tool-management/ssh-tunnel.ts`](pages/api/dev-utilities/tool-management/ssh-tunnel.ts)). Host project files (`package.json`, `lib/config.ts`, `.kube/.ssh/host_key`, and `.env`) are excluded by [`.gitignore`](.gitignore). Follow the commands below to integrate into an existing Next.js app or bootstrap a standalone local instance.

### 1. Prerequisites

- **Server / Cluster:** Node.js 18+ (or 20+/24+), Next.js (Pages Router), and network reachability from the Next.js pod to PostgreSQL.
- **Workstation:** macOS or Linux shell with `ssh` and `curl` installed (`websocat` and `psql` are installed automatically by `db-connect.sh` if missing).

### 2. Server-Side Installation (Next.js App)

Clone the repository and install the required runtime packages (`ssh2` and `ws`):

```bash
git clone https://github.com/zedttxj/SSH-wrapped-WSS.git
cd SSH-wrapped-WSS
```

If bootstrapping standalone (without an existing `package.json`), initialize Next.js and install dependencies:

```bash
npm init -y
npm install next react react-dom ssh2 ws
npm install -D typescript @types/node @types/react @types/ssh2 @types/ws
```

Create a `tsconfig.json` with `@/*` path alias support (if one does not exist):

```bash
cat <<'EOF' > tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "paths": {
      "@/*": ["./*"]
    }
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx"],
  "exclude": ["node_modules"]
}
EOF
```

### 3. Generate the Server SSH Host Key

`lib/ssh-tunnel.ts` uses `SSH_HOST_KEY` from `lib/config.ts`, falling back to `.kube/.ssh/host_key`. Generate an Ed25519 host key file:

```bash
mkdir -p .kube/.ssh
ssh-keygen -t ed25519 -f .kube/.ssh/host_key -N ""
```

### 4. Create `lib/config.ts`

Create `lib/config.ts` to supply the credentials and target PostgreSQL endpoint imported by `lib/ssh-tunnel.ts`:

```bash
cat <<'EOF' > lib/config.ts
import fs from 'fs';

export const POD_SSH_USER = process.env.POD_SSH_USER || 'tunneluser';
export const POD_SSH_PASSWORD = process.env.POD_SSH_PASSWORD || 'change-me-strong-password';
export const SSH_HOST_KEY = process.env.SSH_HOST_KEY || fs.readFileSync('.kube/.ssh/host_key', 'utf8');
export const DATABASE_HOST = process.env.DATABASE_HOST || '127.0.0.1';
export const DATABASE_PORT = process.env.DATABASE_PORT || '5433';
EOF
```

### 5. Configure Environment Variables (`.env`)

Create a `.env` file in the directory where you run `db-connect.sh` (and load matching server env vars in your pod):

```bash
cat <<'EOF' > .env
WSS_URL="wss://your-app-domain.example.com/a/b/c/d"
POD_SSH_USER="tunneluser"
POD_SSH_PASSWORD="change-me-strong-password"
DATABASE_HOST="postgres.internal.svc.cluster.local"
DATABASE_PORT="5433"
DATABASE_USER="postgres"
DATABASE_NAME="app_db"
DATABASE_PASSWORD="your-db-password"
EOF
```

> **Local Testing Tip:** When testing locally against a Next.js dev server on port `3000`, set `WSS_URL="ws://localhost:3000/a/b/c/d"`.

### 6. Make `db-connect.sh` Executable & Start the Server

```bash
chmod +x db-connect.sh
npx next dev
```

---

## Usage Guide

Follow this end-to-end walkthrough to start the bridge, open the local tunnel, query PostgreSQL, and cleanly shut everything down.

### Step 1: Check Initial Bridge Status (Optional)

Verify that the Next.js control endpoint is reachable:

```bash
curl -s http://localhost:3000/api/dev-utilities/tool-management/ssh-tunnel
```

Expected response:

```json
{"message":"DISCONNECTED"}
```

### Step 2: Start the Server-Side SSH-over-WSS Bridge

Send a `POST` request with `{"action": "start"}` to arm the embedded `ssh2` server and attach the WebSocket upgrade listener on `/a/b/c/d`:

```bash
curl -s -X POST http://localhost:3000/api/dev-utilities/tool-management/ssh-tunnel \
  -H "Content-Type: application/json" \
  -d '{"action":"start"}'
```

Expected response:

```json
{"message":"CONNECTING"}
```

### Step 3: Launch the Client Tunnel Manager (`db-connect.sh`)

Run the interactive script on your workstation:

```bash
./db-connect.sh
```

**What happens automatically on first run:**
- If `websocat` is not found in `$PATH` or `~/.local/bin/websocat`, `db-connect.sh` detects your OS (`Darwin` or `Linux`) and CPU architecture (`arm64`/`aarch64`/`x86_64`), downloads the latest binary from GitHub releases, and marks it executable.
- You are then shown the interactive status menu:

```text
==========================================
    WebSocket SSH Tunnel Manager
==========================================
 Status: 🔴 INACTIVE
------------------------------------------
  1) Start SSH Tunnel
  2) Stop / Kill Active Tunnel
  3) Exit
==========================================
Choose an option [1-3]:
```

### Step 4: Option `1` — Start SSH Tunnel

1. Type `1` and press **Enter**.
2. OpenSSH spawns `websocat --binary - $WSS_URL` as its `ProxyCommand` and prompts for the SSH password configured in `POD_SSH_PASSWORD` on the server.
3. Enter the password and press **Enter**.
4. Once authenticated:
   - OpenSSH backgrounds itself (`-f -N`) and binds local port `127.0.0.1:5433`.
   - The script saves the tunnel process ID to `~/.local/share/websocat-ssh.pid`.
   - The server-side status transitions to `CONNECTED`.

### Step 5: Option `3` — Connect to PostgreSQL (`psql CLI`)

Re-run `./db-connect.sh` while the tunnel is active:

```bash
./db-connect.sh
```

Notice the menu now displays `🟢 ACTIVE` and unlocks **Option 3**:

```text
==========================================
    WebSocket SSH Tunnel Manager
==========================================
 Status: 🟢 ACTIVE (PID: 12345)
------------------------------------------
  1) Start SSH Tunnel
  2) Stop / Kill Active Tunnel
  3) Connect to PostgreSQL (psql CLI)
  4) Exit
==========================================
Choose an option [1-4]:
```

1. Type `3` and press **Enter**.
2. If `psql` is not installed, the script prompts:
   `Would you like to install the PostgreSQL client now? (y/N)` — enter `y` to auto-install via Homebrew (`macOS`), `apt-get` (`Ubuntu/Debian`), or `dnf` (`Fedora/RHEL`).
3. `db-connect.sh` launches `psql -h 127.0.0.1 -p 5433 -U $DATABASE_USER -d $DATABASE_NAME` (automatically passing `PGPASSWORD` if `DATABASE_PASSWORD` is set in `.env`).
4. Run SQL queries normally inside `psql`, and type `\q` when finished.

### Step 6: Option `2` — Stop / Kill Active Tunnel

When you are done working:

1. Run `./db-connect.sh`.
2. Type `2` and press **Enter** to kill the background tunnel process and remove `~/.local/share/websocat-ssh.pid`.
3. (Optional) Select `4` (when active) or `3` (when inactive) to exit the menu without changing tunnel state.

### Step 7: Shut Down the Server-Side Bridge

Disable the server-side WebSocket endpoint and `ssh2` gateway when maintenance is complete:

```bash
curl -s -X POST http://localhost:3000/api/dev-utilities/tool-management/ssh-tunnel \
  -H "Content-Type: application/json" \
  -d '{"action":"stop"}'
```

Expected response:

```json
{"message":"DISCONNECTED"}
```

---

## Documentation

- **[Technical Documentation (`docs/TECHNICAL_DOCS.md`)](docs/TECHNICAL_DOCS.md)** — Deep dive into protocol encapsulation, `Duplex` socket polyfills, `ssh2` server configuration, HTTP API contracts, state lifecycle, security model, and troubleshooting.

- **[Demonstration Video (`https://drive.google.com/file/d/1zjvFXYHnmnd5WeXJgDgvBW2Ui4qJpZsN/view?usp=sharing`)](https://drive.google.com/file/d/1zjvFXYHnmnd5WeXJgDgvBW2Ui4qJpZsN/view?usp=sharing)**