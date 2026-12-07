# 🔐 Diffie–Hellman Simulator (ESP32 + backend + GUI)

An educational demonstration of a two-device Diffie–Hellman exchange. Two ESP32 nodes connect to a Python relay, and a React GUI shows registration, public-key relay, shared-secret results, and backend event history.

> **Educational boundary:** the default `p=23, g=5` values are intentionally tiny. Bare Diffie–Hellman does not authenticate peers or prevent a man-in-the-middle attack, and two matching integers are not proof of a production-secure protocol. The current backend and device link also have no authentication or TLS; keep the demo on a trusted, controlled network.

## Components and ports

| Component | Entry point | Actual interface |
|---|---|---|
| Backend | `Server/Backend/main.py` | ESP32 newline-delimited JSON TCP relay on `0.0.0.0:5050`; GUI HTTP/WebSocket API on `0.0.0.0:5051` |
| GUI | `Server/GUI` | Vite development server on `http://localhost:5173`; proxies `/api` and `/ws` to port 5051 |
| Firmware | `ESP32_FW` | PlatformIO `esp32_a` and `esp32_b` environments, both `board = esp32dev`, Arduino framework |

The backend exposes `GET /api/status`, `GET /ws`, `POST /api/session/start`, and `POST /api/session/reset`. With no boards connected, `/api/status` is a truthful disconnected state: `devices` is empty and `session.ready_to_start` is false.

## Quick start: software-only state

The backend and GUI can be inspected without hardware. Use separate terminals and run commands from the stated directories.

### 1. Start the backend

Linux/macOS:

```bash
cd Diffie_Hellman_Simulator/Server
python3 -m venv .venv
source .venv/bin/activate
python -m pip install aiohttp
python Backend/main.py
```

Windows PowerShell uses `\.venv\Scripts\Activate.ps1` instead of `source .venv/bin/activate`; Windows `cmd.exe` uses `\.venv\Scripts\activate.bat`. The backend prints the GUI API address when port 5051 is ready.

Check the disconnected API state from another terminal:

```bash
curl http://127.0.0.1:5051/api/status
```

### 2. Start the GUI

From the GUI directory:

```bash
cd Diffie_Hellman_Simulator/Server/GUI
npm ci
npm run dev
```

Open <http://localhost:5173>. `npm ci` uses the committed `package-lock.json`; the project does not declare an `engines` field, so record the local `node --version` and `npm --version` when reproducing a run.

Without ESP32 devices, the GUI should show the backend as connected but both device cards as offline/not registered. A `PASS` exchange cannot be claimed from this software-only state.

## Hardware lane

The firmware requires a local, ignored credentials file. From `ESP32_FW`:

```bash
cd Diffie_Hellman_Simulator/ESP32_FW
cp include/secrets.h.example include/secrets.h
# Edit include/secrets.h with the controlled Wi-Fi SSID and password.
```

Before compiling, edit `include/config.h` so `Config::BACKEND_IP` is the laptop or relay host reachable from the Wi-Fi network. The current source uses `172.20.10.9` and TCP port `5050` by default; this is not discovered dynamically.

Compile without flashing:

```bash
pio run -e esp32_a
pio run -e esp32_b
```

The two environments define `DEVICE_ID` as `ESP32-A` and `ESP32-B`. The checked-in upload examples use `COM3` and `COM4`; on another host, override the authorized board port explicitly, for example:

```bash
pio run -e esp32_a -t upload --upload-port /dev/ttyUSB0
pio run -e esp32_b -t upload --upload-port /dev/ttyUSB1
```

Flashing and observing an exchange are separate from a successful compile. Use only explicitly identified, connected boards and a backend reachable at the configured address. This cleanup has no authorized ESP32 attached, so physical flashing and a hardware exchange are **NOT RUN**.

## Demonstration workflow

When two configured boards are genuinely connected:

1. Start the backend and GUI.
2. Power or reset both ESP32 nodes and wait for both heartbeat indicators to become healthy.
3. Confirm the GUI reports `ESP32-A` and `ESP32-B` as ready.
4. Leave the educational defaults `p=23`, `g=5`, or choose other values accepted by the firmware (`p >= 3`, `2 <= g < p`).
5. Start the exchange and inspect public keys, results, events, and the backend verification status.
6. Treat `PASS` as equality of the two reported demo values, not authentication or a production security result.

## How the exchange is represented

For private values `a` and `b`, the devices compute:

```text
A = g^a mod p
B = g^b mod p
shared_A = B^a mod p
shared_B = A^b mod p
```

The backend relays public keys and compares the two reported shared values. It does not authenticate the devices, negotiate a secure cipher, or establish a trust store.

## Troubleshooting

- **`ModuleNotFoundError: aiohttp`:** activate the backend virtual environment and run `python -m pip install aiohttp` from `Server`.
- **GUI shows `Disconnected`:** confirm `python Backend/main.py` is still running from `Server` and that port 5051 is free; the Vite proxy targets `http://localhost:5051`.
- **GUI connects but devices are absent:** this is expected until both boards register. Check Wi-Fi, `BACKEND_IP`, TCP port 5050, and the serial logs.
- **Firmware cannot find `secrets.h`:** copy `include/secrets.h.example` to the ignored `include/secrets.h` and fill in the placeholders.
- **Duplicate-device error:** build the two PlatformIO environments so their compile-time IDs remain `ESP32-A` and `ESP32-B`.
- **Session timeout or reset:** the backend watchdog reports `DEVICE_RESPONSE_TIMEOUT` after 20 seconds without device progress; inspect backend and serial event logs before treating it as a cryptographic failure.

## Project map

```text
Server/Backend/       Python relay and GUI API
Server/GUI/           React/Vite operator view
ESP32_FW/             shared Arduino firmware for both device identities
Docs/Internal Documentation/  architecture and connectivity notes
Docs/Standard/        retained RFC reference material
```

See the [GUI setup and architecture guide](Server/GUI/README.md) and the [firmware connectivity notes](Docs/Internal%20Documentation/ESP32%20Firmware%20Connectivity%20Document.md) for component-level details.
