<div align="center">

# Proxy Control Center

**Import, test, and activate public HTTP / SOCKS4 / SOCKS5 proxies on Windows 11, from a local dashboard.**

![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/backend-Flask-000000?logo=flask)
![SQLite](https://img.shields.io/badge/storage-SQLite-003B57?logo=sqlite&logoColor=white)
![Bootstrap 5](https://img.shields.io/badge/ui-Bootstrap%205-7952B3?logo=bootstrap&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows%2011-0078D4?logo=windows11&logoColor=white)
![Tests](https://img.shields.io/badge/tests-60%20passing-3fcf8e)

![Dashboard](dashboard.png)

</div>

---

## Why this exists

Free proxy lists are mostly dead entries. Proxy Control Center turns a raw `free-proxy-list.txt` into something you can act on: it checks every endpoint with a **real HTTPS request**, measures latency, detects the exit IP, and lets you route Windows apps through a working proxy with one click, then puts your original settings back when you are done.

Windows has no native SOCKS selector in its proxy settings. The app solves this with a small **local HTTP bridge** that forwards to whichever upstream you pick, so HTTP, SOCKS4 and SOCKS5 proxies all work the same way.

> [!WARNING]
> **Public proxies are untrusted infrastructure.** Their operators can observe or alter unencrypted traffic. Do not use them for banking, sign-ins, private messages or anything sensitive.
>
> **The Windows system proxy is not a VPN.** Only apps that follow Windows proxy settings use it. Apps with their own network stack keep using your normal connection.

## Features

| Area | What you get |
|---|---|
| **Import** | Parses `http://`, `socks4://`, `socks5://` and bare `ip:port` lists; validates IPs and ports; removes duplicates; preserves the original protocol. Import extra files or reload the original list any time. |
| **Testing** | Real HTTPS request through each proxy (TLS verification on), real latency in ms, exit-IP detection. Test one, a selection, or everything, with a configurable thread pool, live progress and a Stop button. |
| **Dashboard** | Totals, online / offline / untested, average latency, active proxy and connection state, all served by the backend and updated without reloads. |
| **Proxy table** | 10 per page by default, search by IP or port, filter by protocol and availability, sort by IP, latency, protocol or last tested, bulk selection, copy IP, per-row test and activate, detail modal. |
| **Windows integration** | Connect / Disconnect, exit-IP verification before anything changes, automatic restore of your previous settings, crash recovery on next start. |
| **Local bridge** | HTTP requests and HTTPS `CONNECT` tunnelling to HTTP, SOCKS4 and SOCKS5 upstreams. Traffic is never decrypted. |
| **Safety** | Loopback-only servers, CSRF token, Host and Origin checks, strict CSP, validated inputs, no credentials stored, no traffic logged. |
| **UX** | Dark and light themes, animated route diagram, skeleton loading, toasts, `prefers-reduced-motion` support, keyboard-accessible, responsive layout. |
| **Diagnostics** | App, database, bridge, connection and Windows-proxy status, plus the last operation and last error. |

## Screenshots

| Proxies | Active connection |
|---|---|
| ![Proxies](proxies.png) | ![Connected](connected.png) |

| Settings and diagnostics |
|---|
| ![Settings](settings.png) |

<sub>Screenshots use generated demo data, not a real proxy list.</sub>

## How it works

```
Windows apps ──▶ 127.0.0.1:8899 ──▶ Local bridge ──▶ Selected upstream proxy ──▶ Internet
(follow system    (loopback only)    (HTTP + CONNECT)   (HTTP / SOCKS4 / SOCKS5)
 proxy settings)
```

When you click **Connect**:

1. The local bridge starts on `127.0.0.1` and points at the chosen upstream.
2. A real HTTPS request is sent **through the bridge and upstream**. If it fails, Windows settings are **never touched**.
3. Your current values (`ProxyEnable`, `ProxyServer`, `ProxyOverride`, `AutoConfigURL`, `AutoDetect`) are saved to `data/system_proxy_backup.json`.
4. Windows is pointed at the bridge, `localhost` / `127.*` are kept on the bypass list, and WinINet is refreshed through `ctypes`.

When you **Disconnect**, quit, press Ctrl+C or close the console, the saved values are written back and checked. If the app was killed hard, the next start restores them (only if the registry still points at the bridge, so changes you made yourself are not overwritten). If a restore cannot be verified, the bridge stays up so you do not lose connectivity.

## Quick start

**Requirements:** Windows 11, Python 3.11 or newer (tick *Add python.exe to PATH* in the installer). No administrator rights needed.

```bat
git clone https://github.com/<your-user>/proxy-control-center.git
cd proxy-control-center

:: put your list at data\free-proxy-list.txt, then:
install.bat
run.bat
```

The dashboard opens at **http://127.0.0.1:5000**. On first start the database is created and the list is imported automatically.

<details>
<summary>Manual setup</summary>

```bat
py -3 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python app.py
```
</details>

## Proxy list formats

```text
http://203.0.113.10:8080
socks4://203.0.113.11:1080
socks5://203.0.113.12:1080

# SOCKS5
203.0.113.20:1080          # bare entries take the protocol from the last header, default http

socks5 203.0.113.30 1080   # also: "ip port proto", "ip,port,proto"
```

Rejected and counted as invalid: out-of-range octets or ports, private / loopback / reserved addresses, IPv6, `https://` proxies, entries with embedded credentials, and unrecognised lines. A duplicate means the same protocol, IP and port.

## Using it

1. **Proxies** page: press **Test all** (or select rows and **Test selected**). Progress and counts are live; **Stop** cancels the batch.
2. Sort by latency, filter to *Online*, open a row for details.
3. Press the plug icon (or **Connect** in the detail dialog) and confirm. The persistent panel shows the route, exit IP, duration and latency.
4. **Disconnect** restores your previous Windows settings. If the active proxy stops responding you are warned; nothing is ever switched automatically.

## Settings

All values are validated server-side.

| Setting | Default | Range |
|---|---|---|
| Maximum concurrent tests | 50 | 1–200 |
| Connection timeout | 5 s | 1–30 |
| Request timeout | 8 s | 2–60 (≥ connection timeout) |
| Retries after a timeout | 0 | 0–2 |
| Default page size | 10 | 5–100 |
| Test endpoint | `https://api.ipify.org?format=json` | any `https://` URL returning your IP |
| Theme | dark | dark / light / match Windows |
| Startup | open browser | open browser / run quietly |
| Test untested proxies at startup | off | on / off |

Ports can be changed in a `.env` file (see `.env.example`): `PCC_PORT` (default 5000) and `PCC_BRIDGE_PORT` (default 8899). Hosts are fixed to `127.0.0.1` on purpose.

## Security model

- Flask and the bridge bind to `127.0.0.1` only; there is no option to change that.
- State-changing endpoints require a per-session CSRF token; Host and Origin headers are checked (DNS-rebinding defence).
- Strict Content-Security-Policy, `X-Frame-Options: DENY`, `nosniff`, vendored Bootstrap (no CDN calls).
- Uploads: extension allow-list, 5 MB cap, filename never used as a path, content parsed as text only.
- Test traffic ignores any system proxy (so tests cannot loop through the bridge) and keeps TLS verification on.
- Raw exceptions never reach the browser; failures are mapped to short categories. Logs (`logs/app.log`, JSON lines) never contain traffic or destinations.
- Concurrency, connection count and request sizes are capped.

## API

All responses use `{"ok": true, "data": …}` or `{"ok": false, "error": {"code", "message"}}`.

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/dashboard` | Statistics and fastest online proxies |
| GET | `/api/status` | Connection state and batch progress |
| GET | `/api/proxies` | Paginated list (`page`, `page_size`, `q`, `protocol`, `status`, `sort`, `dir`) |
| GET | `/api/proxies/<id>` | Proxy details |
| POST | `/api/proxies/import` | Import a `.txt` / `.lst` / `.list` / `.csv` file |
| POST | `/api/proxies/reload` | Re-import the original list |
| POST | `/api/proxies/<id>/test` | Test one proxy |
| POST | `/api/proxies/test` | Start a batch (`ids` or `scope`: all, untested, offline, online) |
| POST | `/api/proxies/test/cancel` | Cancel the running batch |
| POST | `/api/connect` | Activate a proxy (`{"id": 1}`) |
| POST | `/api/disconnect` | Restore settings and stop the bridge |
| GET / POST | `/api/settings` | Read or update settings |
| GET | `/api/diagnostics` | Health and last operation / error |

## Project structure

```
proxy-control-center/
├── app.py                 # app factory, security hooks, startup / shutdown
├── config.py              # paths, ports, defaults, setting rules
├── services/
│   ├── proxy_parser.py    # tolerant list parser and validation
│   ├── database.py        # SQLite access
│   ├── proxy_tester.py    # real HTTPS test, error classification
│   ├── proxy_manager.py   # batch testing, connection lifecycle, health check
│   ├── proxy_bridge.py    # local HTTP / CONNECT → HTTP / SOCKS4 / SOCKS5 bridge
│   ├── system_proxy.py    # winreg + ctypes, snapshot and restore
│   └── settings.py        # server-side validation
├── routes/                # dashboard, proxies, connection, settings blueprints
├── templates/ static/     # Jinja pages, CSS, vanilla JS, vendored Bootstrap
├── tests/                 # pytest suite
├── install.bat  run.bat   # Windows launchers
└── ProxyControlCenter.spec  # optional PyInstaller build
```

## Development

```bash
pip install -r requirements.txt
python -m pytest tests -q
```

Tests spin up real local HTTP, SOCKS4 and SOCKS5 upstream servers and a local TLS origin, so the bridge and the connect → verify → disconnect → restore flow are exercised end to end. On non-Windows systems the Windows-settings layer can run against an in-memory registry with `PCC_FAKE_REGISTRY=1` (development only).

Optional executable: `pip install pyinstaller` then `pyinstaller ProxyControlCenter.spec`.

## Verification status

**Verified automatically on Linux (60 tests plus a headless-browser run):** parsing and de-duplication, SQLite, pagination / search / filters / sorting, single and batch tests with latency and exit IP over HTTPS with certificate verification, cancellation, settings validation, CSRF / Host / Origin guards, HTTP and `CONNECT` forwarding through HTTP, SOCKS4 and SOCKS5 upstreams, exact settings restoration, crash recovery, failed-connect rollback, and the UI flows without console errors.

**Not yet verified on a real Windows 11 machine:** the actual `winreg` writes, the `InternetSetOptionW` refresh, console-close handling, and the behaviour of specific Windows applications. **Public-internet proxies were not exercised.** If you test on Windows, please open an issue with what you found.

## Troubleshooting

| Symptom | Fix |
|---|---|
| *Port in use* when connecting | Change `PCC_BRIDGE_PORT` in `.env`. |
| Every test fails | Check your own connection and that the test endpoint is reachable; try raising the timeouts. Most free proxies really are dead. |
| App was force-closed while connected | Start it again; the previous settings are restored automatically. Or switch the proxy off in *Settings → Network & internet → Proxy*. |
| An app ignores the proxy | It does not follow Windows proxy settings; this tool cannot route it. |

## Responsible use

Use this software only on networks and with proxies you are permitted to use, and comply with the terms of the services you access. The authors take no responsibility for data exposed through third-party proxies.

## License

Add a `LICENSE` file before publishing. Bootstrap and Bootstrap Icons are bundled under the MIT license.
