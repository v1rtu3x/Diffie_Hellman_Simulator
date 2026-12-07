# Diffie–Hellman Simulator GUI

This directory contains the React/Vite operator view for the two-ESP32 educational Diffie–Hellman demonstration. It is a project client, not a standalone cryptographic implementation: the backend owns the session state, device registration, public-key relay, and equality check.

## Start the GUI

Start the backend first from `Server/`:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install aiohttp
python Backend/main.py
```

Then, in a second terminal, run these commands from `Server/GUI`:

```bash
npm ci
npm run dev
```

Open <http://localhost:5173>. Vite proxies `/api` and `/ws` to the backend GUI API at `http://localhost:5051`. The development server is configured in `vite.config.js`; no frontend environment variable is required for the local workflow.

The repository has a committed `package-lock.json` but no `engines` declaration. Use the existing lockfile with `npm ci` and record `node --version` and `npm --version` for a reproducible environment.

## Architecture

```text
React components
      │ fetch /api + WebSocket /ws
      ▼
Vite dev proxy :5173 ─────► aiohttp GUI API :5051
                                  │ snapshots/events
                                  ▼
                         Python backend session
                                  │ newline JSON TCP :5050
                 ┌────────────────┴────────────────┐
                 ▼                                 ▼
             ESP32-A                           ESP32-B
```

The GUI subscribes to snapshots and events when it opens `/ws`. It calls:

| Route | Purpose |
|---|---|
| `GET /api/status` | Read devices, session state, events, and archived-run count |
| `GET /ws` | Receive the initial snapshot and subsequent events/snapshots |
| `POST /api/session/start` | Send `{ "p": 23, "g": 5 }` or chosen demo parameters |
| `POST /api/session/reset` | Reset the current demo session |

The backend’s raw ESP32 TCP listener is separate from the GUI API. A GUI `PASS` means the backend received two equal shared-secret values from the registered device IDs; it is not peer authentication or a production protocol verification.

## Expected disconnected state

Starting the backend without boards is a useful software-only check. The GUI should show its WebSocket as connected while both device cards remain offline/not registered and `Ready to start` remains `NO`. Do not turn that state into a hardware or successful-exchange claim.

## Visibility control

The `Reveal secrets for demo mode` checkbox controls whether the two reported demo values are displayed in the visualization panel. It is a presentation control, not cryptographic protection: values still travel through the unauthenticated local demo protocol and remain in the backend event/session state.

## Validate the frontend

Run the existing package scripts from this directory:

```bash
npm run lint
npm run build
```

`npm run build` writes the normal Vite output under `dist/`; it is generated and should not be committed.

## Troubleshooting

- **The page cannot connect:** confirm the backend is listening on port 5051 and that Vite was started from this directory. The proxy target is `http://localhost:5051`.
- **API calls return connection errors:** check `curl http://127.0.0.1:5051/api/status` from the same host and inspect the backend terminal.
- **The GUI connects but devices are missing:** this is expected until both ESP32 nodes register on the backend’s TCP port 5050. Check firmware Wi-Fi credentials, `BACKEND_IP`, and the serial logs.
- **The GUI shows a session failure:** inspect the backend event timeline for `DEVICE_RESPONSE_TIMEOUT`, `BOARD_DISCONNECTED`, `INVALID_STATE`, or `VERIFICATION_MISMATCH`; a GUI badge does not identify the root cause by itself.
- **Dependency drift appears:** remove `node_modules/` and rerun `npm ci`; do not replace the lockfile with `npm install` for a validation run.

## Scope and safety

The default demonstration uses tiny Diffie–Hellman parameters (`p=23`, `g=5`). Bare Diffie–Hellman does not authenticate peers or prevent a man-in-the-middle attack. The backend and device transport have no authentication or TLS, so use a trusted lab network and do not expose the listeners as a production service.
