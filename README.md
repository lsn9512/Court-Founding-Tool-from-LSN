# Court-Founding-Tool-from-LSN
Tool to help you found the tennis court - internal use version

## Project Overview

Tennis Court Booking Automation System ("網球場地狙擊手") for Tokyo Metropolitan Parks. Targets facilities at `https://kouen.sports.metro.tokyo.lg.jp`, specifically 有明テニスA/B/C, 日比谷公園, and 芝公園.

## Running the System

```bash
# Start radar monitoring (detects available slots)
python Tennisbot_new/tennis_monitor_daily.py

# Start sniper HTTP server (executes bookings) — runs on port 8080
python pc_sniper.py

# Docker entry point (installs deps + starts radar)
python Tennisbot_new/start_daily.py
```

**Dependencies installed by `start_daily.py`:** `httpx`, `pandas`, `jpholiday`  
The sniper additionally requires Playwright with Chromium.

## Testing

```bash
python Tennisbot_new/Test/test_login.py   # Test website login flow
python Tennisbot_new/Test/test_book.py    # End-to-end booking test
```

## Architecture

The system is a **two-process pipeline**:

```
Radar (tennis_monitor_daily.py)
  → polls Tokyo parks API every 10s
  → classifies each slot: SNIPE / NOTIFY_ONLY / IGNORE
  → on SNIPE: POSTs booking request to Sniper via HTTP

Sniper (pc_sniper.py)
  → HTTP server on 0.0.0.0:8080
  → receives requests from Radar
  → drives Playwright/Chrome to log in and complete the booking form
  → sends result via Bark push notification + Google Apps Script email webhook
```

The two components can run on separate machines — `PC_SNIPER_IP` in `tennis_monitor_daily.py` sets the Sniper's address (default `10.38.76.72`).

## Slot Classification Logic (Radar)

Slots are classified in `tennis_monitor_daily.py` based on:
1. **Whitelist**: Hardcoded `WHITELIST` list overrides everything → auto-SNIPE
2. **Weekday daytime**: Silently ignored (not worth booking)
3. **Weather**: Calls Open-Meteo API (Tokyo: 35.6355, 139.7891); outdoor courts skipped if rain or high wind
4. **Auto-target**: 有明テニスB (indoor) and certain premium outdoor courts on weekends/evenings → SNIPE
5. **Fallback**: NOTIFY_ONLY

## Sniper Deduplication & Retry

- **Blacklist** (`blacklist.txt`): Persists successfully booked slots; prevents re-attempting the same slot
- **Recent-task cache**: In-memory deduplication within `COOLDOWN_SECONDS` (300s) to drop duplicate webhook calls
- **MAX_RETRIES**: 2 retry attempts on network errors

## Court Configuration

Target courts are defined in `Tennisbot_new/Payload_Daily.csv` with columns: `parkName`, `bldCd`, `instCd`, `selectPpsClPpscd`, `selectAreaBcd`. These map to URL/form parameters used when searching the booking site.

## Key Constants to Know

| File | Constant | Purpose |
|------|----------|---------|
| `tennis_monitor_daily.py` | `CHECK_INTERVAL` | Polling interval (10s) |
| `tennis_monitor_daily.py` | `WHITELIST` | Override slots to always SNIPE |
| `tennis_monitor_daily.py` | `PC_SNIPER_IP/PORT` | Sniper server address |
| `pc_sniper.py` | `COOLDOWN_SECONDS` | Dedup window (300s) |
| `pc_sniper.py` | `BLACKLIST_FILE` | Path to booked-slots cache |

## Logs

- `sniper_log.txt` — booking attempt results (success, court disappeared, errors)
- `Tennisbot_new/radar_log.txt` — slot detection and classification history
