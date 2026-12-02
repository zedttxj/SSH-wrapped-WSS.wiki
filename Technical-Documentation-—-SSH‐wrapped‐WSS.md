This document provides the deep technical specification, protocol internals, API reference, security considerations, and source-level walkthrough for **SSH-wrapped-WSS**. For an overview, setup steps, and walkthrough, see the [README](../README.md).

---

## Table of Contents

- [1. Protocol Encapsulation & Stream Bridging](#1-protocol-encapsulation--stream-bridging)
- [2. Component Internals](#2-component-internals)
  - [2.1 Next.js API Route & WebSocket Upgrade Handler](#21-nextjs-api-route--websocket-upgrade-handler)
  - [2.2 Embedded SSH2 Server (`lib/ssh-tunnel.ts`)](#22-embedded-ssh2-server-libssh-tunnelts)
  - [2.3 Local Shell Manager (`db-connect.sh`)](#23-local-shell-manager-db-connectsh)
- [3. HTTP Control API Reference](#3-http-control-api-reference)
- [4. State Lifecycle & Global Persistence](#4-state-lifecycle--global-persistence)
- [5. Security Model & Known Limitations](#5-security-model--known-limitations)
- [6. Troubleshooting Reference](#6-troubleshooting-reference)

---

## 1. Protocol Encapsulation & Stream Bridging

Standard OpenSSH communicates over a raw, full-duplex TCP socket on port `22`. When deployed behind Kubernetes Ingress controllers, load balancers, or corporate firewalls that only permit HTTP/HTTPS traffic (`80`/`443`), port `22` is unreachable.

**SSH-wrapped-WSS** bridges this gap without modifying OpenSSH or exposing a TCP SSH daemon:

1. **Client-Side Stream Substitution (`ProxyCommand`)**: Instead of opening a TCP socket to port `22`, `ssh` invokes `websocat --binary - <WSS_URL>`. OpenSSH reads and writes raw SSH binary protocol frames over `stdin`/`stdout`, and `websocat` forwards those bytes transparently as binary WebSocket frames over TLS (`wss://`).
2. **Server-Side HTTP Upgrade Interception**: The Next.js Pages Router API endpoint attaches a `ws` `WebSocketServer` (`noServer: true`) to the underlying Node.js HTTP server's `upgrade` event, intercepting requests whose normalized pathname equals `/a/b/c/d`.
3. **In-Memory Socket Injection (`Duplex` + `injectSocket`)**: Each WebSocket connection is wrapped in a Node.js `stream.Duplex` instance (`clientSocket`) with minimal `net.Socket` polyfills and passed directly to `ssh2.Server.injectSocket(clientSocket)`. No secondary TCP listener is opened on the container.
4. **Channel Forwarding (`tcpip` -> `net.connect`)**: Once authenticated, the `ssh2` server accepts `tcpip` direct-forwarding requests from OpenSSH (`-L 127.0.0.1:$DATABASE_PORT:...`) and pipes the decrypted SSH channel bidirectionally to an internal `net.connect(TARGET_DB_PORT, TARGET_DB_HOST)` TCP socket.

---

## 2. Component Internals

### 2.1 Next.js API Route & WebSocket Upgrade Handler

Source: [`pages/api/dev-utilities/tool-management/ssh-tunnel.ts`](../pages/api/dev-utilities/tool-management/ssh-tunnel.ts)

- **Upgrade Filtering (`createUpgradeHandler`)**:
  - Parses `request.url` and strips any trailing slash (`pathname?.replace(/\/$/, '')`).
  - Only upgrades requests matching `/a/b/c/d`.
  - Verifies both `globalThis.wss` and `globalThis.sshServerInstance` are initialized; otherwise calls `socket.destroy()`.
- **Duplex Bridge & `ssh2` Polyfills**:
  - `write(chunk, _encoding, callback)`: sends outgoing SSH server bytes over `ws.send(chunk)` when `ws.readyState === ws.OPEN`.
  - `ws.on('message', data)`: normalizes `Buffer` / `Buffer[]` / `ArrayBuffer` into a `Buffer` and calls `clientSocket.push(buffer)` so `ssh2`'s parser reads the incoming SSH bytes.
  - Polyfilled properties/methods required by `ssh2.Server.injectSocket`:
    - `remoteAddress` (`'127.0.0.1'`), `remotePort` (`22`)
    - `localAddress` (`'127.0.0.1'`), `localPort` (`3000`)
    - `connecting` (`false`), `ready` (`true`)
    - `destroy` (`() => { ws.close(); return clientSocket; }`)
    - No-ops: `cork`, `uncork`, `setTimeout`, `setKeepAlive`, `setNoDelay`
- **Close & Error Handling**:
  - `ws.on('close')` calls `setTunnelStatus()` and pushes `null` to end the `Duplex` readable stream.
  - `ws.on('error')` calls `setTunnelStatus()` and destroys `clientSocket`.

### 2.2 Embedded SSH2 Server (`lib/ssh-tunnel.ts`)

Source: [`lib/ssh-tunnel.ts`](../lib/ssh-tunnel.ts)

The module provides two server initialization modes and lifecycle helpers:

| Symbol | Role | Status |
| --- | --- | --- |
| `startSshDB()` | Initializes `ssh2.Server` for direct-TCP (`tcpip`) database forwarding | **Active** (called by API `start`) |
| `startSshBridge()` | Initializes `ssh2.Server` for reverse forwarding (`tcpip-forward` + `client.forwardOut`) | Inactive (commented out in API route) |
| `stopSshBridge()` | Closes local servers, ends active `ssh2` clients, closes `sshServer` | **Active** (called by API `stop`) |
| `getTunnelStatus()` | Returns `'CONNECTED' \| 'CONNECTING' \| 'DISCONNECTED' \| 'ERROR'` | **Active** |
| `setTunnelStatus()` | Sets status to `'CONNECTED'` if `activeLocalServers.size > 0`, else `'CONNECTING'` | **Active** |
| `yourSshServerSetup()` | Returns the module-level `sshServer` instance | **Active** |

#### Negotiated SSH Algorithms

Both `startSshDB()` and `startSshBridge()` explicitly advertise:

- **Host Key Algorithms (`serverHostKey`)**: `ssh-ed25519`, `rsa-sha2-512`, `rsa-sha2-256`, `ssh-rsa`
- **Key Exchange (`kex`)**: `ecdh-sha2-nistp256`, `ecdh-sha2-nistp384`, `ecdh-sha2-nistp521`, `diffie-hellman-group14-sha256`, `diffie-hellman-group14-sha1`
- **Ciphers (`cipher`)**: `aes128-ctr`, `aes192-ctr`, `aes256-ctr`, `aes128-gcm@openssh.com`, `aes256-gcm@openssh.com`

#### Host Key Loading & Configuration Imports

`lib/ssh-tunnel.ts` imports configuration values from `./config`:

```ts
import { POD_SSH_USER, POD_SSH_PASSWORD, SSH_HOST_KEY, DATABASE_HOST, DATABASE_PORT } from './config';
```

If `SSH_HOST_KEY` is falsy, it falls back to `fs.readFileSync(".kube/.ssh/host_key")`.

> **Note:** Both `lib/config` and `.kube/` are excluded in [`.gitignore`](../.gitignore) and must be supplied in your deployment environment.

#### Direct-TCP Database Forwarding (`startSshDB`)

When an authenticated SSH client sends a `tcpip` forwarding request:

1. Server destination resolution ignores the client-supplied `_info` (`info.destIP` and `info.destPort` are commented out) and always uses:
   - `TARGET_DB_HOST = DATABASE_HOST || '127.0.0.1'`
   - `TARGET_DB_PORT = parseInt(DATABASE_PORT, 10)`
2. Opens `const dbSocket = net.connect(destPort, destHost, ...)`.
3. Once connected, calls `const sshChannel = accept()` and pipes `sshChannel.pipe(dbSocket)` and `dbSocket.pipe(sshChannel)`.
4. If `dbSocket` fails before connecting, `reject()` is invoked on the SSH channel request.

### 2.3 Local Shell Manager (`db-connect.sh`)

Source: [`db-connect.sh`](../db-connect.sh)

- **Environment Parsing (`get_env_var`)**: Reads `.env` in the current working directory and strips surrounding single or double quotes for `WSS_URL`, `POD_SSH_USER`, `DATABASE_HOST`, `DATABASE_USER`, `DATABASE_NAME`, and `DATABASE_PASSWORD`.
- **Binary Provisioning (`install_websocat`)**: Checks `command -v websocat` or `${HOME}/.local/bin/websocat`. If absent, downloads the latest GitHub release for `Darwin` (`aarch64` / `x86_64`) or `Linux` (`aarch64` / `x86_64` musl) and marks it executable.
- **Database Client Provisioning (`install_psql_client`)**: Checks `command -v psql`; if missing, prompts for confirmation and installs via `brew` (macOS), `apt-get` (Ubuntu/Debian/Mint/Pop), or `dnf` (Fedora/RHEL/CentOS/Rocky/AlmaLinux).
- **PID Tracking (`get_tunnel_pid`)**: Reads `${HOME}/.local/share/websocat-ssh.pid` and validates with `kill -0`; falls back to `pgrep -f "websocat.*$WSS_URL"`.
- **SSH Invocation (`CMD`)**:

```sh
ssh -f -N \
  -o "ConnectTimeout=15" \
  -o "ExitOnForwardFailure=yes" \
  -o "ServerAliveInterval=15" \
  -o "ServerAliveCountMax=6" \
  -o "TCPKeepAlive=yes" \
  -o "IPQoS=throughput" \
  -o "StrictHostKeyChecking=no" \
  -o UserKnownHostsFile=/dev/null \
  -o HostKeyAlgorithms=ssh-ed25519,rsa-sha2-512,rsa-sha2-256,ssh-rsa \
  -o PubkeyAcceptedKeyTypes=ssh-ed25519,rsa-sha2-512,rsa-sha2-256,ssh-rsa \
  -o ProxyCommand="$TARGET_BIN --binary - $WSS_URL" \
  -L 127.0.0.1:$DATABASE_PORT:$DATABASE_HOST:$DATABASE_PORT \
  -l $POD_SSH_USER -p 22 localhost
```

---

## 3. HTTP Control API Reference

Base route (Next.js Pages Router): `/api/dev-utilities/tool-management/ssh-tunnel`

### `GET /api/dev-utilities/tool-management/ssh-tunnel`

Returns the current bridge status.

- **Response (`200 OK`)**:

```json
{
  "message": "DISCONNECTED"
}
```

Possible values: `"CONNECTED"`, `"CONNECTING"`, `"DISCONNECTED"`, `"ERROR"`.

### `POST /api/dev-utilities/tool-management/ssh-tunnel`

Starts or stops the WebSocket upgrade listener and embedded `ssh2` server.

- **Request Body**:

```json
{
  "action": "start"
}
```

or

```json
{
  "action": "stop"
}
```

- **Responses**:
  - `200 OK`: `{ "message": "<status>" }`
  - `400 Bad Request`: `{ "error": "Missing required fields: 'action' is required" }`
  - `405 Method Not Allowed`: `{ "error": "Method not allowed" }` (for methods other than `GET`/`POST`)
  - `500 Internal Server Error`: `{ "error": "Failed to toggle tunnel" }`

### WebSocket Endpoint (`WSS`)

- **Upgrade Path**: `/a/b/c/d` (trailing slash normalized)
- **Prerequisite**: `POST` with `action: "start"` must have been called on the active server process so `globalThis.wss` and `globalThis.sshServerInstance` exist.

---

## 4. State Lifecycle & Global Persistence

Because Next.js development mode uses Hot Module Reloading (HMR), the API route stores runtime singletons on `globalThis`:

- `globalThis.wss`: `WebSocketServer` instance (`{ noServer: true }`)
- `globalThis.sshServerInstance`: reference returned by `yourSshServerSetup()`
- `activeUpgradeHandler`: module-scoped reference used to detach the previous `server.on('upgrade', ...)` listener before attaching a new one.

**State Transitions:**

1. Initial load: `DISCONNECTED`.
2. `POST {"action": "start"}`: `startSshDB()` sets status to `CONNECTING` and initializes `sshServer`.
3. Client authenticates over WSS: `client.on('ready')` sets status to `CONNECTED`.
4. Last SSH client closes: `client.on('close')` sets status to `DISCONNECTED` (when `activeSshClients.size === 0`).
5. WebSocket closes/errors unexpectedly: `setTunnelStatus()` sets `CONNECTED` if `activeLocalServers.size > 0`, else `CONNECTING`.
6. `POST {"action": "stop"}`: `stopSshBridge()` sets `DISCONNECTED`, terminates all WebSocket clients, closes `globalThis.wss` and `globalThis.sshServerInstance`, and removes `activeUpgradeHandler`.

---

## 5. Security Model & Known Limitations

1. **Pinned Database Target**: `startSshDB()` ignores the client's requested `destIP`/`destPort` and connects only to `TARGET_DB_HOST:TARGET_DB_PORT`, preventing arbitrary SSRF/port pivoting inside the cluster.
2. **Unauthenticated Control & Upgrade Endpoints**: As provided, `/api/dev-utilities/tool-management/ssh-tunnel` and `/a/b/c/d` do not enforce session/JWT middleware inside the file itself. In production, wrap the API handler with admin authentication and restrict access to authorized operators.
3. **Host Key Verification Disabled on Client**: `db-connect.sh` uses `-o StrictHostKeyChecking=no -o UserKnownHostsFile=/dev/null`. Authentication relies on TLS certificate verification for `wss://` plus SSH password credentials (`POD_SSH_USER` / `POD_SSH_PASSWORD`).
4. **Local Port Mismatch Consideration**: `db-connect.sh` hardcodes local forward port `$DATABASE_PORT` (`-L 127.0.0.1:$DATABASE_PORT:$DATABASE_HOST:$DATABASE_PORT` and `psql -h 127.0.0.1 -p $DATABASE_PORT`), while the server connects to `DATABASE_PORT` from `./config`. Ensure `DATABASE_PORT` matches your target PostgreSQL port (e.g. `5432` or `5433`).
5. **Repeated `start` Without `stop`**: Calling `POST {"action": "start"}` repeatedly while `globalThis.wss` is already defined registers additional `globalThis.wss.on('connection', ...)` listeners. Always call `stop` before restarting.
6. **Multi-Replica Deployments**: Because `globalThis.wss` and `globalThis.sshServerInstance` live in single-process memory, `POST {"action": "start"}` and the subsequent WebSocket upgrade must hit the same Next.js pod (or run the dev-utilities pod with a single replica / sticky sessions).

---

## 6. Troubleshooting Reference

| Symptom | Likely Cause | Resolution |
| --- | --- | --- |
| `websocat` fails immediately / TCP socket dropped on `/a/b/c/d` | Bridge not started yet (`!activeSshServer \|\| !activeWss`) | Send `POST {"action": "start"}` to the API route before running `db-connect.sh`. |
| `ENOENT: no such file or directory, open '.kube/.ssh/host_key'` | `SSH_HOST_KEY` unset and `.kube/.ssh/host_key` missing | Set `SSH_HOST_KEY` in `lib/config.ts` or generate an RSA/Ed25519 key at `.kube/.ssh/host_key`. |
| `Password auth` rejected | `POD_SSH_USER` / `POD_SSH_PASSWORD` mismatch between `.env` and `lib/config.ts` | Align `POD_SSH_USER` in `.env` with server `lib/config.ts`, and enter matching `POD_SSH_PASSWORD`. |
| `psql` connects then drops / server logs `Could not connect to target DB` | `DATABASE_HOST` or `DATABASE_PORT` unreachable from inside the pod | Verify `DATABASE_HOST` and `DATABASE_PORT` in `lib/config.ts` from the pod's network namespace. |
| `Tunnel started, but could not retrieve PID.` | `ssh` exited early due to handshake/auth failure or local port `5433` already bound | Check `lsof -i :5433` locally and inspect Next.js server logs for `[SSH Bridge]` errors. |
