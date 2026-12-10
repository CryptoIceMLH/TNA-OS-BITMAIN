# TNA-OS-Bitmain — HTTP API Reference

**Firmware:** v0.12.23 · **Updated:** 2026-12-10 · **Applies to:** Antminer S19 / S21 series (all A113D Amlogic control boards)

REST/JSON API for **every Bitmain board running TNA-OS**. This is the integration contract
for building monitoring dashboards, control panels, fleet managers, and automation against a
miner.

> **Companion to the [TNA-OS user manual](README.md).** The manual covers the dashboard and
> every setting for humans; this reference is the machine-facing contract — every endpoint,
> field, and unit. The layout follows the TNA-OS Canaan API reference: the same OS, so the same
> sections; only the hardware-specific fields differ.

**One API, every model.** The endpoints, request/response shapes, auth, and error handling
are **identical** across the supported miners — a client written against one works against the
others unchanged. They all run the same firmware from the same source tree; the model is
detected at runtime.

| Model | ASIC | Chips/board | Cores/chip | Boards | Status |
|---|---|---|---|---|---|
| Antminer S19 XP | BM1366 | 110 | 894 | 3 | Validated |
| Antminer S19K Pro | BM1366 | 77 | 894 | 3 | Validated |
| Antminer S19j Pro 104T | BM1362 | 126 | 672 | 3 | Validated |
| Antminer S21 | BM1368 | 108 | 1276 | 3 | Validated |
| Antminer S21 Pro | BM1370 | 65 | 2040 | 3 | Validated |
| Antminer S21 XP | BM1370 | 91 | 2040 | 3 | 🧪 Pending live validation |

**🧪 = the chip family is implemented and auto-detected, but not yet confirmed hashing on that exact
model's hardware.** **Hydro models (S19 XP Hydro, S21+ Hydro) are not supported** — they use a
different control board, a different APW power supply and higher board voltages. Support is on
hold until we have one to test. Other S19j Pro variants (96T, 100T) are auto-detected from the hashboard EEPROM
and fall back to live chip enumeration. The API surface is identical regardless of status.

Where hardware genuinely differs, the **fields** differ — not the endpoints. Fields that don't
apply to the connected hardware read `0` / `-1` / `false` / `""`. **Detect the model from
`deviceModel`** (or its alias `minerModel`); do not infer it from chip count. On a mixed rig
both read `"TNA-OS Hybrid"` — use `boards[].asicModel` for per-board truth.

**Mixed-chip rigs are supported.** A single miner may carry boards of different families (e.g.
two BM1366 + one BM1362). Per-board fields in `boards[]` are authoritative; the top-level
aggregates sum across whatever is fitted.

- **Base URL:** `http://<miner-ip>` (default HTTP port **80**)
- **Content type:** `application/json` (request bodies and all responses)
- **Running version:** `GET /api/system/info` → `version`
- **Web UI:** the same server serves the Angular dashboard at `/`

> **Conventions:** `<miner-ip>` is your miner's LAN address (e.g. `192.168.1.100`). Fields most
> apps need are documented inline; rarely-needed diagnostic and compatibility fields are
> collected in **Appendix A** to keep the main reference clean.

---

## 0. Security model

**The HTTP API is intentionally unauthenticated** — no token, no login — so any app on the LAN
can monitor and control the miner. Treat it as fully open to everyone on the network: anyone
who can reach the miner can read telemetry **and** change settings (pools, frequency, voltage,
Wi‑Fi), cut the PSU rail, restart/reboot it, and start a firmware update (§3.10; only to a
newer, free, official release).

Two endpoints are genuinely destructive and worth gating in your own tooling:
`POST /api/system/uninstall` (wipes TNA-OS back to stock) and `POST /api/power/off` (stops
mining and cuts the rail).

The static file server rejects path traversal (`..` or NUL) with **403**, so the API cannot be
walked out of the web root to read system files. Pool passwords and the WiFi password are never
returned by the API or written to the log.

---

## 1. Getting started

```bash
# Read everything (the primary telemetry endpoint)
curl http://<miner-ip>/api/system/info

# Set frequency + voltage
curl -X PATCH http://<miner-ip>/api/system \
  -H "Content-Type: application/json" \
  -d '{"frequency": 525, "coreVoltage": 13300}'
```

```python
import requests
BASE = "http://192.168.1.100"

info = requests.get(f"{BASE}/api/system/info").json()
print(f"{info['hashRate_1m']/1000:.2f} TH/s | {info['temp']}°C | {info['power']:.0f} W")

requests.patch(f"{BASE}/api/system", json={"frequency": 525, "coreVoltage": 13300})
```

### 1.1 Authentication
**None.** All endpoints are open. The miner is intended to run on a **trusted LAN**. There is
no HTTPS and no token — do not expose it to the internet; put it behind your own
firewall/reverse-proxy if remote access is needed.

### 1.2 CORS
Fully open — every response includes:
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET,POST,PATCH,OPTIONS
Access-Control-Allow-Headers: *
```
Browser apps can call the API directly. `OPTIONS` preflight returns `204 No Content`.

### 1.3 Status codes & errors
- **Success:** the requested data, or `{"ok": true}` for writes.
- **Failure:** `{"ok": false, "err": "<reason>"}`.
- **Unknown `/api/*` path:** `404` with `{"ok": false, "error": "unknown endpoint", "path": "…"}`
  (Canaan answers `{"ok": true}` here; Bitmain returns a real 404).
- **Static files:** `404` for a missing file, `403` for a path-traversal attempt.

Treat a write as **fire-and-forget** and re-read `GET /api/system/info` to confirm the effect.
Connections time out (10 s to send a request, 30 s to read the answer), so a stalled client
cannot hold the API.

### 1.4 Polling rate
Telemetry refreshes roughly **once per second**. Polling faster returns the same snapshot.
**1–5 s** is the sensible range for dashboards.

### 1.5 Unit conventions

| Quantity | On the wire | Convert for display |
|---|---|---|
| Hashrate | **GH/s** (number) | `/ 1000` → TH/s |
| Voltage (rail, top-level) | **millivolts** (integer) | `/ 1000` → V |
| Voltage range (`minVoltage` / `maxVoltage`) | **Volts** (number) | — |
| Voltage (per-board) | **millivolts** (integer) | `/ 1000` → V |
| Temperature | **°C** (number) | — |
| Frequency | **MHz** (number) | — |
| Power | **Watts** (number) | — |
| Fan speed | **percent** (0–100) | — |
| Network rate | **kbps** (number) | — |
| Network total | **MB** (number, since daemon start) | — |
| Difficulty | share difficulty (number) | — |

### Quick reference

| Method | Path | Purpose | § |
|---|---|---|---|
| GET | `/api/system/info` | Full live state — everything the UI shows | 2.1 |
| GET | `/api/system/asic` | Static per-chip-family metadata (ranges, options, presets) | 2.2 |
| GET | `/api/system/logs` | Last 100 lines of the daemon log | 2.3 |
| GET | `/api/history/len`, `/api/history/data` | Chart time-series | 2.4 |
| GET | `/api/system/ethernet/status` | Live Ethernet status (read-only) | 2.5 |
| PATCH | `/api/system` | Update settings (freq, voltage, fans, pools, modes, …) | 3.1, 3.2 |
| POST / DELETE | `/api/presets`, `/api/presets/:name` | Save / remove a V/F preset | 3.3 |
| PATCH | `/api/thermal/thresholds` | Warn/hot/danger temps per mode | 3.4 |
| POST | `/api/board/:id/reset` · `/enable` · `/frequency` | Per-board control | 3.5 |
| POST / GET | `/api/power/on` · `/api/power/off` · `/api/power/state` | Rail ON / OFF (no reboot) | 3.6 |
| POST | `/api/system/restart` · `/reboot` · `/power-cycle` · `/uninstall` | Daemon / device | 3.7 |
| POST | `/api/system/ping` | Ping a host from the miner | 3.8 |
| POST | `/api/wifi/configure` | Save WiFi creds → reboot into station mode | 3.9 |
| POST / GET | `/api/system/ota` | Firmware update over the network | 3.10 |
| POST | `/api/psu/hp/fan` · `/api/psu/hp/reset-peaks` · `/api/psu/calibrate-adc` | PSU controls | 3.11 |
| POST | `/api/system/locate` | Find Me | 3.12 |
| GET | `/api/army/*`, `/api/stratum_proxy/*`, `/api/alert/info`, `/api/influx/info`, `/api/otp/status` | Stubs | 5 |

---

## 2. Monitoring endpoints (read)

### 2.1 `GET /api/system/info`
The primary snapshot — everything the dashboard shows, refreshed every second.

```bash
curl http://<miner-ip>/api/system/info
```

Returns one large JSON object. The fields apps typically use:

#### Identity
```jsonc
"ASICModel": "Hybrid",           // "BM1362" | "BM1366" | "BM1368" | "BM1370" | "Hybrid" (mixed rig)
"asicModel": "Hybrid",           // alias of ASICModel
"deviceModel": "TNA-OS Hybrid",  // human model, or "TNA-OS Hybrid"
"minerModel": "TNA-OS Hybrid",   // alias of deviceModel
"asicCount": 346,                // total chips across active boards; 0 while idle
"smallCoreCount": 281352,        // Σ chips × cores/chip
"expectedHashrate": 296800.0,     // GH/s (v0.12.5) — Σ over ACTIVE boards of that board's live
                                 //   MHz × chips × cores/chip / 1000 (Bitmain's stock "ideal"
                                 //   figure; correct on mixed-chip rigs). Same field as Canaan.
"version": "0.12.0",             // firmware version
"hostname": "TNA-Miner",
"hostip": "192.168.1.100",
"macAddr": "02:DC:CE:CB:BE:59",
"uptimeSeconds": 46,             // miner daemon uptime
"systemUptimeSecs": 10324        // since kernel boot
```

#### Hashrate & shares
| Field | Units | Window | Notes |
|---|---|---|---|
| `hashRate` | GH/s | lifetime average | Ramps up over uptime; slow to converge after a reboot. |
| `hashRate_1m` | GH/s | 1-minute rolling | **The dashboard headline.** Smooth and reactive. |
| `hashRate_5m` | GH/s | 5-minute rolling | |
| `hashRate_10m` | GH/s | 10-minute rolling | Shown under the headline as "10m avg". |
| `hashRate_1h` | GH/s | 1-hour rolling | |
| `hashRate_1d` | GH/s | 24-hour rolling | `0` until the buffer fills. |

```jsonc
"sharesAccepted": 98, "sharesRejected": 0, "sharesSubmitted": 97,
"bestDiff": 226485.5,            // best share difficulty ALL-TIME. Kept in
                                 //   /config/best_diff.json — survives reboots and network
                                 //   updates (a full flasher install starts it fresh)
"bestSessionDiff": 1520.3,       // best since this daemon started
"stratumDifficulty": 6053.0,     // current pool-set difficulty
"poolDifficulty": 6053.0,        // alias of stratumDifficulty
"hwErrors": 0,                   // cumulative hardware-error count
"hashEfficiency": 28.25,         // GH/s per watt
"wPerTh": 35.4                   // W per TH (lower is better); 0 when not mining
```

> **How hashrate is measured.** Every nonce a chip returns counts as a fixed amount of chip work
> for its family, so the number is smooth moment-to-moment. Per-board `boards[N].hashrate` uses
> the same math scoped to that board.
>
> | Chip family | work per nonce |
> |---|---|
> | BM1362 (S19j Pro) | 192 |
> | BM1366 (S19 XP / S19K Pro) | 256 |
> | BM1368 (S21 / T21) | 256 |
> | BM1370 (S21 Pro / XP / +) | 256 |

#### Power & voltage

Bitmain power comes from one of three PSU types, so this is the one genuinely hardware-specific
part of the API. Check `psuModel` / `psuKind` and `powerMeasured` before using `power`.

```jsonc
"power": 852.5,                  // W
"powerMeasured": false,          // true  = read from the PSU's own meter (APW17 / HP)
                                 // false = MODELLED (profile × (V/profile_V)²) — the APW12
                                 //   has no wattmeter
"minPower": 0.0, "maxPower": 5000.0,

// THREE distinct rail voltages, all in mV — not interchangeable:
"voltage": 13330,                // DELIVERED — measured at the PSU output; droops under
                                 //   load; 0 when the rail is off
"setpointVoltage": 13304,        // COMMANDED — read back from the PSU; survives rail-off;
                                 //   this is what a ramp targets
"targetVoltage": 13300,          // ASKED — the operator's request, before clamping and
                                 //   quantisation to the PSU's DAC grid
"coreVoltage": 13300,            // alias of targetVoltage
"coreVoltageActual": 13330,      // alias of voltage; 0 when the rail is off
"defaultCoreVoltage": 12940,
"minVoltage": 11.88,             // VOLTS — the fitted PSU's range:
"maxVoltage": 15.12,             //   APW12 11.88–15.12 · APW17 11.8–15.1 · HP 11.0–13.2
"bypassVoltage": 15000,          // mV — the value used to estimate power in psuBypass mode

"psuModel": "APW12",             // "APW12" | "APW17" | "HP-PIC" | ""
"psuProbe": "",                  // v0.12.4: "retrying" while a configured PSU has not answered
                                 //   (re-probed every 30 s; daemon restarts itself when it does)
"psuHwVersion": "0x76", "psuFwVersion": "0x19",
"psuState": 1,                   // raw PSU state byte (vendor-specific)
"psuEnabled": true,              // rail EN (GPIO 437) asserted
"psuBypass": false,              // true = plain external 12 V, no PSU control
"psuKind": "auto",               // "auto" | "bypass" | "hp_pic"

"powerState": "running",         // "idle" | "running"
"autoPowerOn": true,             // start mining at boot
"powerError": ""                 // last Power ON/OFF failure ("" = ok)
```

**HP common-slot PSU (`psuKind: "hp_pic"`) only.** `-1` / `0` / `""` = not available. The HP PIC
only answers once the rail is ENABLED; in standby `hpStatus` is `"standby"` and values are `-1`.
```jsonc
"hpVin": -1.0, "hpIin": -1.0, "hpPin": -1.0,
"hpVout": -1.0, "hpIout": -1.0, "hpPout": -1.0,
"hpTemp1": -1.0, "hpTemp2": -1.0,
"hpFanRpm": 0, "hpFlags": 0,
"hpEnergyWs": -1.0,              // cumulative input energy, watt-seconds
"hpUptimeS": 0,                  // PSU on-time, s
"hpStatus": "",                  // "live" | "standby" | "absent" | "busy" | ""
"hpModel": ""                    // EEPROM identity label (readable in standby)
```

> HP 750 W (PMBus) support was removed in v0.12 — `psuKind` no longer accepts `hp_pmbus`.

#### Temperature
```jsonc
"temp": 31.9,                    // °C — hottest board sensor (the headline)
"vrTemp": 31.5,                  // °C — second board sensor
"boardtemp1": 31.9, "boardtemp2": 31.5,
"overheat_temp": 75.0,           // °C — normal-mode Danger temperature (bdocOverheatTemp
                                 //   when BDOC is on). Mirrors thermalThresholds.normal.danger;
                                 //   PATCHing it is a legacy alias for that threshold
"cpuTemp": 35.0                  // control-board SoC
```
Per-board `temp1` / `temp2` (TMP75/TMP1075) and per-chip `chipTemps` (BM1368 only) are in
`boards[]`.

#### Fans
```jsonc
"fanspeed": 20,                  // current duty % (auto mode while idle: 20 %)
"manualFanSpeed": 20,            // your saved manual setting (re-applied every 10 s in manual;
                                 //   in auto it is only stored, the fans don't jump)
"autofanspeed": 1,               // 1 = PID auto-fan, 0 = manual
"fanRpm": [2456, 2496, 2556, 2536],  // per-fan RPM (4 fans)
"fanDuty": [20, 20],             // per-PWM-channel duty %
"pidTargetTemp": 45.0,
"pidP": 8.0, "pidI": 0.3, "pidD": 0.5,
"tachWarmingUp": false           // true briefly at spin-up before RPM is valid
```

#### Mining integrity
| Field | Type | Notes |
|---|---|---|
| `shitcoinDetected` | bool | `true` when a connected pool serves **non-Bitcoin** SHA-256 work — detected from the job's nbits network difficulty (< 100 T for 10 jobs in a row; one Bitcoin-grade job clears it). While `true`, the dev fee is 4 % instead of 2 % (`devFeePct`); the miner is **not** throttled (it was throttled to 100 MHz before v0.12). Detected **per pool**, so a low-quota decoy BTC pool can't mask a shitcoin pool. |
| `shitcoinPoolIdx` | int | Which pool index tripped it |

#### Network
| Field | Type | Notes |
|---|---|---|
| `ethRxKbps` / `ethTxKbps` | number | Live throughput (kbps) |
| `ethRxTotalMB` / `ethTxTotalMB` | number | Cumulative since daemon start (MB) |
| `ethIPv4` | string | Active IP |
| `ethMac` | string | Interface MAC |
| `networkMode` | string | `"ethernet"` \| `"wifi"` \| `"ap"` |
| `ethAvailable` / `ethLinkUp` / `ethConnected` | int | `1` = eth0 present / physical link / interface up |
| `ssid` | string | Joined WiFi SSID (station mode) |
| `wifiStatus` | string | `"connected"` \| `"ap"` \| `""` |
| `wifiChipset` | string | Bound dongle chipset |
| `wifiSignalPct` / `wifiLinkQualityPct` | int | 0–100 bars. **Use these, not `wifiRSSI`.** |
| `wifiRSSI` | int | dBm only when the driver reports real dBm, else `0` |
| `wifiPass` | string | Always `""` — the stored password is never returned |
| `apMode` | bool | `true` while running the `TNA-Setup` hotspot |
| `apSsid` / `apIp` | string | `"TNA-Setup"` / `"192.168.4.1"` in AP mode, else `""` |

#### Frequency
```jsonc
// LIVE vs TARGET: bind settings forms to the target, not the live value.
"frequency": 185.0,              // MHz LIVE (lowest active board); 0 when idle
"targetFrequency": 185.0,        // MHz TARGET — what the operator set
"defaultFrequency": 185,         // = targetFrequency (kept for older clients)
"chipFrequencies": []            // reserved — no per-chip clock readback on Bitmain chips
```
The ramp (v0.12.1): BM1366/68/70 broadcast one PLL write to every chip in small steps (default
6.25 MHz every 250 ms) with a reception re-sync every 50 MHz; BM1362 walks the 83-row LuxOS PLL
ladder, one row every 4 s. All boards ramp in parallel. Not API-writable — set in
`/config/tna-os.toml` `[miner]` and restart the daemon: `ramp_mode` (`"broadcast"` | `"per_chip"`,
the pre-v0.12.1 LuxOS pace), `ramp_step_mhz` (1–25), `ramp_interval_ms` (100–10000),
`uart_relay` (`true` | `false`). PSU voltage ramp (v0.12.2): `psu_ramp_down_step_v` / `psu_ramp_down_ms` (default 0.1 V / 1000 ms), `psu_ramp_up_step_v` / `psu_ramp_up_ms` (0.1 V / 3000 ms).

#### Dev fee (read-only)
TNA-OS is free with a 2 % dev fee: the developer's pool takes part in the normal pool rotation with a 2 % share, and the user's pools share the other 98 % by their own quotas. While any connected pool serves non-Bitcoin work (`shitcoinDetected: true`), the fee is 4 % of the whole machine instead. These fields only report it; there is nothing to set.

| Field | Type | Unit | Notes |
|---|---|---|---|
| `devFeePct` | int | % | `2`, or `4` while `shitcoinDetected` is `true` |
| `devFeeState` | string | | `idle` (no user pool configured, or mining stopped because no pool is reachable) · `connecting` · `mining` · `blocked` (the dev pool cannot be reached; dev-fee turns still happen and that work is lost) |
| `devFeeHashrate` | number | GH/s | Average hashrate credited to the dev fee since start |
| `devFeeShares` | object | | `{ accepted, rejected }` at the dev pool |
| `noPoolStop` | bool | | `true` while mining is stopped because none of your pools has been reachable for 2 minutes (boards held in reset, rail stays on); `false` again once a pool is back and the boards are re-enabled. The dev pool does not count. |

The dev fee is not part of `stratum.pools` and is not a pool slot.

#### Pools — `stratum` object
Supports **up to 8 pools**, **V1 (stratum+tcp) and V2 (Stratum V2) mixed**, with quota-weighted
work distribution.

```jsonc
"stratum": {
  "poolMode": 1,                 // 0 = fallback (pool 1 + backup), 1 = multipool (quota)
  "activePoolMode": 1,           // alias
  "usingFallback": false,
  "totalBestDiff": 226485.5,
  "pools": [
    {
      "url": "stratum+tcp://stratum.braiins.com:3333",
      "host": "stratum+tcp://stratum.braiins.com:3333",
      "port": 3333,
      "user": "bc1q…worker",
      "pass": "x",               // masked
      "protocol": "v1",          // "v1" | "v2"
      "connected": true,
      "status": "alive",         // "alive" | "disconnected" | "dead"
      "accepted": 98, "rejected": 0, "submitted": 98,
      "bestDiff": 226485.5,
      "poolDifficulty": 6053.0,
      "poolDiffErr": false,
      "quota": 1, "effectiveQuota": 100,   // effective = live weight (redistributed when a pool dies)
      "pingRtt": 0.0, "pingLoss": 0.0
    }
  ]
}
```

> Pool index in this array is **0-based**; the UI labels pools 1-based (Pool 1 = index 0).

> **Legacy top-level mirror.** Flat fields mirror the primary pool for simple clients — prefer
> `stratum.pools[]`: `stratumURL`, `stratumPort` (`0` — parse the port from the URL),
> `stratumUser`, `fallbackStratumURL`, `fallbackStratumPort`, `fallbackStratumUser`.

#### Per-board / per-chip — `boards[]`
Always **three entries** (slots 0–2), one per hashboard connector. `state: "empty"` = no board
in the slot; `"failed"` = a board is there but did not come up (including a board whose EEPROM
answers but whose chain returns 0 chips). The UI draws empty slots grey and failed ones red.

```jsonc
{
  "id": 0,
  "state": "active",             // "empty" | "initializing" | "active" | "failed"
  "runtimeState": "active",
  "enabled": true,
  "asicModel": "BM1366",         // per-board chip family — authoritative on hybrids
  "minerModel": "Antminer S19 XP",
  "chips": 110,                  // chips detected
  "chipsPerBoard": 110,
  "domainSize": 10, "domains": 11,
  "frequency": 525.0,            // MHz live (this board)
  "hashrate": 5826.7,            // GH/s (this board)
  "voltageActual": 14234,        // mV live at the board input
  "requestedVoltageMv": 13400,   // mV commanded
  "targetFreqMhz": 525.0,        // MHz target
  "freqOverride": false, "freqOverrideMhz": 0.0,
  "temp1": 30.6, "temp2": 31.5,  // °C — board sensors
  "thermalZone": "normal",       // "normal" | "warn" | "hot" | "danger"
  "sensorFault": false,
  "faultReason": null,           // string when state == "failed", else null
  "chipNonces30s": [4, 5, 3, …], // per-chip nonce counts, last 30 s (length = chips)
  "chipNonceWindowSecs": 30,
  "chipNonces60s": [9, 11, 7, …],// per-chip nonce counts, rolling last 1 minute
  "chipSilentSecs": [0, 0, 30, …],// s since each chip's last nonce (30 s granularity)
  "chipHashrateGhs": [52.1, …],  // GH/s per chip = board hashrate × the chip's share of
                                 //   the last minute's nonces
  "chipHwErrors": [0, 2, 0, …],  // cumulative HW errors per chip since boards came up
  "chipTempsSupported": false,   // true only on BM1368 (S21 / T21)
  "chipTemps": [0.0, 0.0, …],    // per-chip die °C — BM1368 only; all 0 elsewhere
  "chipTempWindowSecs": 5
}
```

**Per-chip arrays** are indexed by chip position on the chain (0 = first chip), length `chips`.
Each nonce is credited to the chip that found it: on BM1366 / BM1368 / BM1370 by the nonce
range each chip was given at init (works for any chip count), on BM1362 by the chip address in
the nonce.

**Per-chip die temperature exists only on BM1368 (S21 / T21).** BM1362 (S19j Pro), BM1366
(S19 XP, S19K Pro) and BM1370 (S21 Pro / XP) have no readable on-die sensor:
`chipTempsSupported` is `false` and `chipTemps` reads `0`. Board temps `temp1` / `temp2` are
always real.

#### History — `history` object
The same series as `GET /api/history/data` (§2.4).

#### Other v0.12 fields
| Field | Notes |
|---|---|
| `locateActive` / `locateSecondsLeft` | Find Me running / seconds left (§3.12) |
| `oledEnabled` / `oledBrightness` | Display on/off (off = night mode, saved) / contrast 0–255 |
| `stratum_keep` | `1`/`0` TCP keepalive on pool sockets — see Appendix A |
| `tnaSwitch` | TNA Switch accessory state — same object as `GET /api/switch` (§3.14) |

Other top-level objects: `thermalThresholds`, `immersionConfig`, `solar`, `army` — see
**Appendix A**.

---

### 2.2 `GET /api/system/asic`
Static model capabilities + the tuning envelope (uses the first board's chip type).

```jsonc
{
  "ASICModel": "Hybrid",
  "deviceModel": "TNA-OS Hybrid",
  "asicCount": 346,
  "chipsPerBoard": 110,           // first board's value
  "domainSize": 10, "domains": 11,
  "psuModel": "APW12", "psuHwVersion": "0x76", "psuFwVersion": "0x19",
  "defaultFrequency": 400,        // MODEL default (not the operator target)
  "defaultVoltage": 12000,        // mV, model default
  "absMaxFrequency": 600,
  "absMaxVoltage": 15000,         // mV, chip-family ceiling
  "frequencyOptions": [110, 135, 160, …],         // MHz rungs from the profile table
  "voltageOptions": [11880, 11900, 12000, …, 15120],  // mV — 0.1 V ladder across the
                                                       //   fitted PSU's real range
  "userPresets": [ { "name": "…", "frequency": 500, "voltage": 12.8 } ],
  "swarmColor": "orange"          // compatibility constant
}
```

`voltageOptions` is a clean 0.1 V ladder across the fitted PSU's real range (APW12
11.88–15.12 V, 35 rungs — 11.88, 11.9 … 15.1, 15.12; APW17 11.8–15.1 V, 34 rungs since v0.12 — the old 11.0 V APW17 floor
offered rungs its 8-bit register could not reach). Manage `userPresets` via §3.3.

### 2.3 `GET /api/system/logs`
Last 100 lines of the daemon log (read from the end of the file; the log is capped at 4 MB).
```json
{ "logs": "[2026-11-19T10:08:27Z INFO ...] ...\n..." }
```

### 2.4 `GET /api/history/len` and `GET /api/history/data`
```json
{ "len": 742 }
```
`data` returns parallel arrays, indexed **1:1** by sample (`temp_10m` / `fan_10m` pair with
`hashrate_10m`):
```jsonc
{
  "hashrate_1m": [ … ], "hashrate_10m": [ … ], "hashrate_1h": [ … ], "hashrate_1d": [ … ],  // GH/s
  "temp_10m": [ … ],              // °C — hottest board
  "fan_10m": [ … ],               // fan duty %
  "timestamps": [ … ], "timestamps_1m": [ … ], "timestamps_1h": [ … ], "timestamps_1d": [ … ],
  "timestampBase": 1420080686542  // epoch ms; add to each offset for absolute time
}
```

### 2.5 `GET /api/system/ethernet/status`
**Read-only.** Live Ethernet state. The miner runs DHCP; static IP is not yet writable.
```jsonc
{
  "networkMode": "ethernet",
  "ethAvailable": 1, "ethLinkUp": 1, "ethConnected": 1,
  "ethIPv4": "192.168.1.100", "ethMac": "02:DC:CE:CB:BE:59",
  "ethUseDHCP": 1, "ethStaticIP": "192.168.1.100",
  "ethGateway": "192.168.1.1", "ethSubnet": "", "ethDNS": "192.168.1.1"
}
```

---

## 3. Control endpoints (write)

### 3.1 `PATCH /api/system`
The main control endpoint. Send only the fields you want to change. Returns `{"ok": true}`.
Changes apply immediately and persist to `/config/tna-os.toml` (survive reboot and network
updates).

```bash
curl -X PATCH http://<miner-ip>/api/system \
  -H "Content-Type: application/json" \
  -d '{"frequency": 525, "coreVoltage": 13300, "fanspeed": 80}'
```

#### Writable fields
| Field | Type | Unit | Effect |
|---|---|---|---|
| `frequency` | number | MHz | Target frequency — every board ramps to it (§2.1 Frequency). |
| `coreVoltage` | number | mV | Target rail voltage, clamped to the fitted PSU's range; ramps in 50 mV steps. |
| `fanspeed` | int | % | Manual fan duty (with `autofanspeed: 0`). |
| `autofanspeed` | int | | `1` = PID auto-fan, `0` = manual. |
| `pidTargetTemp`, `pidP`, `pidI`, `pidD` | number | | Fan PID target and gains. |
| `poolMode` | int | | `0` = fallback, `1` = multipool. |
| `pools` | array | | Full pool list — **see 3.2**. |
| `stratumURL`, `stratumPort`, `stratumUser` | | | Primary-pool shorthand. |
| `stratum_keep` | int | | `1`/`0` TCP keepalive on pool sockets (Appendix A). |
| `hostname` | string | | Device hostname (reboot to apply). |
| `autoPowerOn` | bool | | Start mining at boot. Takes effect next boot. |
| `psuKind` | string | | `auto` / `bypass` / `hp_pic`. Reboot to apply. |
| `psuBypass` | bool | | Plain 12 V mode (no PSU control). |
| `bypassVoltage` | number | mV | Used to estimate power in bypass mode. |
| `bdocMode`, `bdocOverheatTemp` | bool / °C | | BDOC: removes the V/F clamps; single reset threshold (40–120). |
| `immersionMode`, `immersionConfig` | bool / object | | Immersion cooling: `{ pumpChannel, pumpSpeed, radiatorChannel, tempOffset }`. |
| `overheat_temp` | number | °C | Legacy alias of the normal-mode Danger threshold. |
| `ignoreTempSensorFault` | bool | | Keep mining through TMP75 faults (boards with no sensors only). |
| `oledEnabled`, `oledMessage`, `oledBrightness` | bool / string / int | | Display on/off (off = night mode, saved), message, contrast. |
| `solar` | object | | Solar integration config (Appendix A). |

> **Verify writes** by re-reading `GET /api/system/info`.

> **TNA Switch enabled:** `frequency` and `coreVoltage` are ignored (the switch owns them); every
> other field in the same PATCH still applies. See §3.14.

### 3.2 Configuring pools (V1 + V2)
Send the **full** pool list in one `PATCH`. Up to 8 pools; mix V1 and V2 freely.

```bash
curl -X PATCH http://<miner-ip>/api/system \
  -H "Content-Type: application/json" \
  -d '{
    "poolMode": 1,
    "pools": [
      { "url": "stratum.braiins.com", "port": 3333, "user": "acct.worker1", "pass": "x", "quota": 50, "protocol": "v1" },
      { "url": "stratum.braiins.com", "port": 3333, "user": "acct.worker2", "pass": "x", "quota": 50, "protocol": "v2",
        "sv2Key": "<pool-sv2-authority-key>" }
    ]
  }'
```

| Pool field | Type | Notes |
|---|---|---|
| `url` | string | Host **without** scheme. |
| `port` | int | Pool port (default 3333). |
| `user` | string | Worker/username (pool-specific). |
| `pass` | string | Password (`"x"` if the pool ignores it). |
| `quota` | int | Relative weight in multipool (`poolMode: 1`). |
| `protocol` | string | `"v1"` (stratum+tcp) or `"v2"` (Stratum V2). |
| `sv2Key` | string | **V2 only** — the pool's SV2 authority public key. |

Notes:
- `poolMode: 0` (fallback) mines pool 1, moves to the backup on failure, and returns when pool 1
  recovers.
- `poolMode: 1` (multipool) picks a pool by quota for every new piece of work (every 200 ms), so
  each pool mines continuously; a dead pool's quota is redistributed to the survivors after a
  60 s grace period.
- **When every pool is down for 2 minutes, mining stops** (`noPoolStop: true`); pools retry every
  30 s and mining resumes automatically.
- New installs ship with a placeholder Braiins pool — replace it with your own.
- A worker the pool doesn't recognise yields rejects — a pool-account issue, not a miner bug.

### 3.3 `POST /api/presets` and `DELETE /api/presets/:name`
Named frequency/voltage pairs, scoped per chip family (shown in `/api/system/asic` →
`userPresets`).
```bash
curl -X POST http://<miner-ip>/api/presets \
  -H "Content-Type: application/json" \
  -d '{"name":"Efficient","chip":"BM1366","frequency":500,"voltage":12.8}'

curl -X DELETE "http://<miner-ip>/api/presets/Efficient"
```
`frequency` and `voltage` (V) accept decimals. Names with spaces work (URL-encode them in the
DELETE path). Returns `{"ok":true}` or `{"ok":false,"err":"..."}`.

### 3.4 `PATCH /api/thermal/thresholds`
Tune the thermal ladder. All keys optional; send only what changes:
```jsonc
{
  "normal":    { "warn": 60, "hot": 62, "danger": 75 },  // °C — the live ladder
  "immersion": { "offset": 15 },                          // °C added to all three when immersion on
  "bdoc":      { "bdocOverheat": 95 },                    // °C — sole trigger while BDOC (50–120)
  "rebootCooldown": 50                                    // °C — cool-to target before a reboot (20–80)
}
```
Applies immediately and persists. `danger` is a **rig-wide** protection, not a single-board reset
(Appendix B).

### 3.5 `POST /api/board/:id/{action}`
Per-board control. Board id **0–2**.
```bash
# Re-enumerate one board (200 ms reset pulse); the other boards keep mining
curl -X POST http://<miner-ip>/api/board/0/reset

# Disable: hold the board in reset (rail stays on) / enable: re-enumerate and mine
curl -X POST http://<miner-ip>/api/board/0/enable \
  -H "Content-Type: application/json" -d '{"enabled": false}'

# Per-board frequency override
curl -X POST http://<miner-ip>/api/board/0/frequency \
  -H "Content-Type: application/json" -d '{"override": true, "mhz": 500}'
```
The per-board frequency override is refused while the TNA Switch is enabled (§3.14).

### 3.6 Power ON / OFF — `POST /api/power/on`, `POST /api/power/off`, `GET /api/power/state`
Energise or cut the PSU rail while the control board, UI, network and telemetry stay up.
```bash
curl -X POST http://<miner-ip>/api/power/on    # energise the rail (EN / GPIO 437), enumerate, mine
curl -X POST http://<miner-ip>/api/power/off   # stop mining, boards into reset, cut the rail
curl http://<miner-ip>/api/power/state
```
```json
{ "powerState": "running", "autoPowerOn": true, "psuKind": "auto",
  "powerError": "", "psuEnabled": true }
```
- **Power ON** — voltage and frequency ramp from their safe floor exactly as at a cold boot; pools
  connect with a fresh session.
- **Power OFF** — stays available for any non-bypass PSU, so a rail that is still live can be cut
  even while the miner shows idle.
- **"No IP, no mining":** the miner stays idle until it has a real uplink IP (Ethernet lease or
  joined WiFi; the setup hotspot doesn't count), then starts on its own.
- **TNA Switch enabled:** Power ON / OFF return
  `{"ok":false,"err":"Locked by TNA Switch — disable the switch on the Heat page first"}` — the
  rotary owns power (§3.14).

### 3.7 `POST /api/system/restart` · `/reboot` · `/power-cycle` · `/uninstall`
- **`restart`** — restarts the mining daemon only (~30 s); Linux, fans, network and UI stay up.
- **`reboot`** — full kernel reboot (~60–90 s). Required for boot-time settings (`autoPowerOn`,
  `psuKind`, `hostname`).
- **`power-cycle`** — hard PSU off-then-on (~5 s). No-op with `psuBypass`. Refused while the TNA
  Switch is enabled.
- **`uninstall`** — **destructive.** Restores stock Bitmain firmware and reboots.

### 3.8 `POST /api/system/ping`
Ping a host from the miner (handy for testing pool reachability).
```bash
curl -X POST http://<miner-ip>/api/system/ping \
  -H "Content-Type: application/json" -d '{"target":"stratum.braiins.com"}'
```
```json
{ "success": true, "rtt": 24.8 }
```
Stratum URL prefixes are stripped automatically. `{"success": false, "rtt": 0.0}` if unreachable.

### 3.9 `POST /api/wifi/configure`
Set WiFi credentials for the **optional USB WiFi dongle** (used from the `TNA-Setup` hotspot).
```bash
curl -X POST http://<miner-ip>/api/wifi/configure \
  -H "Content-Type: application/json" -d '{"ssid":"MyNet","password":"MyPassword"}'
```
Validates `ssid` non-empty and `password` ≥ 8 chars, then saves and reboots into station mode.
Returns `{"ok":true,"msg":"credentials saved, rebooting"}` or `{"ok":false,"err":"..."}`.

**Supported chipsets** (Realtek USB): `RTL8723DU`, `RTL8821CU`, `RTL8811CU`, `RTL8822BU`,
`RTL8812BU`, `RTL8812AU`, `RTL8811AU` (plus in-kernel `rtl8xxxu` for older RTL8188/8192).
Ethernet always wins when a cable is connected.

> **Setup flow:** a dongle with no saved network and no Ethernet raises the open AP `TNA-Setup`
> at `192.168.4.1` with a captive portal. Saved credentials are **never deleted** when the network
> can't be joined: the miner keeps the hotspot up and retries your network every 2 minutes
> (not while a client is connected to the hotspot). Flashing always needs Ethernet.

### 3.10 `POST /api/system/ota` and `GET /api/system/ota` — firmware update over the network
Installs a newer TNA-OS Bitmain release straight from the TNA web flasher. The miner fetches the
release itself; only free releases can be installed this way.

```bash
curl -X POST http://<miner-ip>/api/system/ota \
  -H "Content-Type: application/json" -d '{"version":"v0.12.1"}'
```
`version` is the release name exactly as the flasher lists it (`vX.Y.Z` — one image for every
Bitmain model). Response: `{"ok":true}` when the update has started, or `{"ok":false,"err":"..."}`
(for example when an update is already running).

Then poll `GET /api/system/ota` (about once a second):
```json
{ "state": "downloading", "version": "v0.12.1", "message": "Downloading v0.12.1",
  "received": 12582912, "total": 48000000, "updated": 1794312000,
  "current": "0.12.0", "rootfsRev": "d40f3a2fe7076d1b" }
```

| `state` | Meaning |
|---|---|
| `idle` | No update since boot |
| `checking` | Looking the release up on the flasher |
| `downloading` | Downloading the release; `received` / `total` in bytes |
| `verifying` | Comparing the release with this miner |
| `ready` | Verified; the miner is stopping hashing |
| `writing` | Installing the miner program and web UI. **Do not power off** |
| `rebooting` | Installed; the miner is rebooting into the new version |
| `error` | Not installed; `message` says why |

What it checks before installing anything: that the release is free and newer than the running
version, that its kernel (`/Image` + device tree) is byte-identical to this miner's, and that its
base-OS revision (`/etc/tna-rootfs-rev`) is unchanged. If any of those differ, it stops with
`state: "error"` and a message that the release needs the flasher. Only the miner program
(`/tna-miner`) and the web UI (`/firmware`) are replaced; `/config` (settings, pools, WiFi,
dev-fee ID, best difficulty) and SSH keys are never touched.

A failure before `writing` changes nothing and the miner keeps hashing. If installing fails, the
miner reboots into whatever is installed (each file is swapped in whole, so it is always a complete
set). A power cut during `writing` may need the flasher.

> Like every other endpoint this needs no login (see §0), so anyone on your network can start an
> update, but only to a newer, free, official release.

### 3.11 PSU controls
- **`POST /api/psu/hp/fan`** — `{"value": 0-65535}` HP PSU fan target (HP-PIC only).
- **`POST /api/psu/hp/reset-peaks`** — reset the HP PSU peak/energy accumulators (HP-PIC only).
- **`POST /api/psu/calibrate-adc`** — APW12 only. Measures the unit's real ADC scale against the
  DAC law and writes the fit to the miner log. **Moves the rail — refused unless idle**
  (`{"ok": false, "err": "power off first …"}`). Reports; does not auto-apply.

### 3.12 Find Me — `POST /api/system/locate`
Blinks the status LED (and flashes the OLED, on control boards that have one) for 60 s. It works
with the screen turned off. Body `{"on":true}` starts it, `{"on":false}` stops it early.
Response: `{"ok":true,"locateActive":true,"locateSeconds":60}`.
`GET /api/system/info` shows `locateActive` and `locateSecondsLeft`. (Antminers have no buzzer, so
there is no sound.)


### 3.13 Peripheral scan — `GET /api/i2c/scan` (v0.12.5)

Read-probes every 7-bit address (0x08–0x77) on I²C buses 0–2 — the same as `i2cdetect -r`: a
1-byte read, **no writes to any device**. Used by the Heat page's *Peripherals — I²C scan* card.
```json
{ "ok": true, "buses": [
  { "bus": 0, "devices": [ { "addr": "0x50", "hint": "Hashboard EEPROM (slot = addr − 0x50)" },
                          { "addr": "0x70", "hint": "Hashboard sensor mux (S21 Pro gen)" } ] },
  { "bus": 1, "devices": [] },
  { "bus": 2, "devices": [ { "addr": "0x3C", "hint": "OLED display" } ] } ] }
```
Known labels: 0x20 TNA Switch (PCF8574), bus 0 0x50–0x52 hashboard EEPROM, 0x70–0x72 S21 Pro
sensor mux, 0x48–0x4F temp sensors; bus 1 0x10 APW PSU, 0x58/0x5F HP PSU PIC, 0x57/0x50 HP EEPROM;
bus 2 0x3C OLED, 0x4C control-board temp sensor. Anything else reads `"unknown"`.

### 3.14 TNA Switch — `GET /api/switch`, `POST /api/switch`
The TNA Switch is an optional plug-in accessory (PCF8574 at I²C 0x20, bus 1): a rotary
**OFF / P1 / P2 / P3** plus four toggles. The miner only reads it (every 200 ms); a new knob
position acts after it has been steady for 1 s.

```bash
curl http://<miner-ip>/api/switch
```
```jsonc
{
  "present": true,               // module answers at 0x20
  "raw": "0xFE",                 // last raw port byte (null when absent)
  "knob": "preset1",             // live: "off" | "preset1" | "preset2" | "preset3" |
                                 //   "between" | "invalid"
  "settled": "preset1",          // position the miner last acted on (after the 1 s settle)
  "toggles": [false, false, false, false],
  "enabled": true,               // switch control on (saved)
  "fault": false,                // latched "switch lost" fault (see below)
  "lostSecs": 0,                 // s the module has been silent while enabled
  "voltagePresets": true,        // presets also set voltage — only with psuKind "auto"
                                 //   and no bypass; otherwise they set frequency only
  "presets": [                   // P1..P3: frequency MHz, voltage V (example values — all
                                 //   three start at the default frequency/voltage)
    { "frequency": 400, "voltage": 12.8 },
    { "frequency": 500, "voltage": 13.2 },
    { "frequency": 575, "voltage": 13.6 }
  ]
}
```
The same object is `tnaSwitch` in `GET /api/system/info`.

```bash
curl -X POST http://<miner-ip>/api/switch \
  -H "Content-Type: application/json" \
  -d '{"enabled": true, "presets": [{"frequency":400,"voltage":12.8},
                                    {"frequency":500,"voltage":13.2},
                                    {"frequency":575,"voltage":13.6}]}'
```
Both keys optional. Preset frequency is clamped to 50 MHz … the model maximum, voltage to the
fitted PSU's range; the config is saved. Enabling is refused when no switch is plugged in:
`{"ok":false,"err":"TNA Switch not detected at 0x20 — connect it first"}`.

**Who wins:**
- **The switch wins over the UI/API.** While `enabled`, Power ON/OFF, power-cycle and per-board
  frequency return `"Locked by TNA Switch …"`, and PATCH `frequency` / `coreVoltage` are ignored.
  OFF = rail off; P1–P3 = rail on at that preset.
- **Safety wins over the switch.** The thermal ladder and Danger rail-kill act as always.
- **Switch lost:** if the module stops answering for 30 s while enabled, the rail goes off and
  `fault` latches (`powerError` says so). It stays off until you disable the switch
  (`{"enabled": false}`), which clears the fault and gives control back to the UI/API.
---

## 4. cgminer-compatible endpoint

**Not provided on Bitmain.** TNA-OS Bitmain has its own API only (this document); there is no
`POST /api` cgminer command endpoint. Point monitoring tools at `GET /api/system/info`.

---

## 5. Stub endpoints
Present for UI/tooling compatibility; features not active on this hardware:

| Endpoint | Response |
|---|---|
| `GET /api/army/status` | `{ "mode":0, "enabled":false, "port":2121, "connectedSoldiers":0, "totalSoldierHashrate":0.0 }` (Army has no UI since v0.12) |
| `GET /api/army/soldiers` | `[]` |
| `GET /api/stratum_proxy/status` | `{ "running": false }` |
| `GET /api/stratum_proxy/clients` | `[]` |
| `GET /api/alert/info` | `{ "enabled": false }` |
| `GET /api/influx/info` | `{ "enabled": false }` |
| `GET /api/otp/status` | `{ "enabled": false }` |

---

## 6. Integration recipes

### Home Assistant
```yaml
sensor:
  - platform: rest
    name: "Antminer Hashrate"
    resource: http://192.168.1.100/api/system/info
    value_template: "{{ (value_json.hashRate_10m / 1000) | round(2) }}"
    unit_of_measurement: "TH/s"
    scan_interval: 10
  - platform: rest
    name: "Antminer Temp"
    resource: http://192.168.1.100/api/system/info
    value_template: "{{ value_json.temp }}"
    unit_of_measurement: "°C"
    scan_interval: 10
```

### Poll + control (Python)
```python
import requests
BASE = "http://192.168.1.100"

s = requests.get(f"{BASE}/api/system/info").json()
print(f"{s['hashRate_10m']/1000:.2f} TH/s  {s['power']:.0f}W"
      f"{'' if s['powerMeasured'] else ' (modelled)'}  {s['temp']}°C  "
      f"A:{s['sharesAccepted']} R:{s['sharesRejected']}  dev fee {s['devFeePct']}%")
for b in s["boards"]:
    print(f"  board {b['id']}: {b['asicModel']} {b['chips']} chips {b['thermalZone']}")
for p in s["stratum"]["pools"]:
    print(f"  {p['protocol']} {p['url']} q{p['quota']} {p['status']} "
          f"A:{p['accepted']} R:{p['rejected']}")

# apply a preset
requests.patch(f"{BASE}/api/system", json={"frequency": 500, "coreVoltage": 13000})
```

### curl cookbook
```bash
HR=http://MINER/api/system/info
curl -s $HR | jq '.hashRate_10m/1000'                                  # TH/s
curl -s $HR | jq '.boards[] | {id, asicModel, chips, thermalZone, temp1, temp2}'
curl -s $HR | jq '.stratum.pools[] | {url,protocol,status,accepted,rejected}'
curl -s $HR | jq '{th:(.hashRate_1m/1000), w:.power, c:.temp, state:.powerState, fee:.devFeeState}'
curl -s -X POST http://MINER/api/power/off                             # cut the rail (daemon stays up)
curl -s -X POST http://MINER/api/power/on                              # bring it back
```

---

## 7. Gotchas (read this)
- **Three boards.** `boards[]` always has three entries (slots 0–2); empty slots read `"empty"`.
- **Bind settings forms to the TARGET fields.** `frequency` / `coreVoltageActual` are *measured*
  and read `0` when idle; `targetFrequency` / `coreVoltage` are what the operator set.
- **Three rail voltages, all mV, not interchangeable:** `voltage` (delivered), `setpointVoltage`
  (commanded), `targetVoltage` (asked). But **`minVoltage` / `maxVoltage` are Volts.**
- **`power` may be modelled.** Check `powerMeasured` — the APW12 has no wattmeter, so `power`
  (and `wPerTh`) is derived from the profile.
- **Hashrate is GH/s.** Divide by 1000 for TH/s. Use `hashRate_10m` for a stable figure.
- **Hybrid rigs:** top-level identity reads `"Hybrid"`; use `boards[].asicModel`.
- **Per-chip temps:** only BM1368 (S21 / T21) has them (`chipTempsSupported: true`); everywhere
  else `boards[].chipTemps` is `0`. Board temps `temp1` / `temp2` are always real.
- **Per-chip counts by family:** never compare raw nonce counts between chip families — use
  `chipHashrateGhs`.
- **TNA Switch:** when `tnaSwitch.enabled`, power and frequency/voltage writes are locked (§3.14).
- **Pools array is 0-indexed; the UI shows 1-based.**
- **Stratum V2 pools** need `protocol:"v2"` + `sv2Key`; SV2 accepts arrive in batches.
- **Writes are fire-and-forget** → always re-GET to confirm.
- **`restart` ≠ `reboot`** here: `restart` re-execs the daemon only; `reboot` is the full kernel.
- **Unknown `/api/*` paths return `404`**, not `200`.
- **AP/setup mode:** if `apMode: true`, configure WiFi via `/api/wifi/configure` first.

---

## Appendix A — Advanced / diagnostic fields

These appear in `GET /api/system/info` but most apps can ignore them.

**Control board:** `cpuTemp`, `cpuFreqMhz`, `cpuLoad1m`, `cpuLoad5m`, `cpuLoad15m`,
`ramTotalMb`, `ramUsedMb`.

**GPIO / LED:** `ledRed`, `ledGreen` (status LEDs), `buttonIp` (IP-report button pressed).

**Modes:** `bdocMode`, `bdocOverheatTemp`, `immersionMode`, `ignoreTempSensorFault`.

**Per-board diagnostics (`boards[]`):** `connector`, `uartPath`, `uartBaud`, `resetGpio`,
`nonces30s`, `rxBytes30s`, `regResponses30s`, `dropped30s`, `attempt`.

**`thermalThresholds`:** `{ "normal": { "warn", "hot", "danger" }, "rebootCooldown" }` — shipped
defaults 60 / 62 / 75 °C, cooldown 50 °C.

**`immersionConfig`:** `{ pumpChannel, pumpSpeed, radiatorChannel, tempOffset }`.

**Solar (`solar`):** `enabled`, `pvPower`, `batterySoc`, `batteryV`, `acLoad`, `chargerState`,
`source` — stub subsystem, not yet polled.

**`army`:** `{ mode, enabled, connectedSoldiers, totalSoldierHashrate }` — legacy, always off.

**`stratum_keep`** (`0`/`1`, writable) — TCP keepalive on the pool sockets. Default `1`. When on,
an idle pool connection is probed after 60 s idle, then every 20 s up to 3 times, so a
silently-dropped connection is detected in about 2 minutes instead of at the next share submit.
Applies at the next pool connect; toggling it does not disturb a live connection. Persisted in
`[miner] stratum_keepalive`.

**Aliases / fixed-value compatibility stubs** (do not reflect Bitmain hardware): `ssid` (when not
on WiFi), `flipscreen`, `invertscreen`, `autoscreenoff`, `invertfanpolarity`, `defaultTheme`,
`otp`, `shutdown`, `jobInterval`, `lastResetReason`, `lastpingrtt`, `recentpingloss`, `current`,
`proxyDifficulty` (`10000`), `stratumEnonceSubscribe`, `fallbackStratumEnonceSubscribe`,
`vrFrequency` (`0`), `activeBoards`, `minerModel` (= `deviceModel`).

---

## Appendix B — Thermal behaviour (reference)

| Zone | Trigger (normal mode, shipped default) | Action |
|---|---|---|
| Normal | < warn | — |
| Warn | ≥ 60 °C | Fans → 100 % |
| Hot | ≥ 62 °C | That board's frequency −25 MHz, again every ~30 s while hot (floor 50 MHz); other boards untouched |
| Danger | ≥ 75 °C | **Rig-wide:** every board into reset, then the PSU rail is cut (bypass PSU: boards held in reset); lockout — `powerState` goes `idle` until Power ON or a reboot |

Hysteresis applies before exiting a zone. **Immersion mode** adds the offset to every threshold,
skips the Hot frequency cut, and remaps fans to pump + radiator. **BDOC mode** disables the
warn/hot ladder (single `bdocOverheatTemp` reset) and removes V/F clamps — full manual control.
Thresholds are editable via `PATCH /api/thermal/thresholds`.
