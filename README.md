# Pi5 Thermal & Stress Bench

A zero-dependency, single-file HTML5 dashboard for monitoring Raspberry Pi 5 thermal telemetry and running configurable CPU/RAM stress tests on Ubuntu ARM64.

**[Live Demo (GitHub Pages)](https://Negsol.github.io/pi5-thermal-bench/)** *(Simulated Mode & CSV analysis)*

---

## Features

- **Zero Dependencies:** Everything (HTML, CSS, JS, Canvas charting, Web Workers) is contained in a single `index.html` file.
- **Interactive Telemetry Chart:** High-DPI Canvas chart with zoom/pan, hover tooltips, time window presets (`5m`, `15m`, `1h`, `Full`), and automatic point decimation for multi-hour runs.
- **Built-in Stress Engine:** Multi-threaded Web Worker CPU load generator with four profiles:
  - **Sustained** (constant target load)
  - **Stepped Ramp-Up** (25% → 50% → 75% → 100%)
  - **Thermal Wave** (20% ↔ 100% over a 5-minute cycle)
  - **Burst / Spike** (80% base + 100% spikes)
  - Optional **RAM stress allocation** (0–2048 MB)
- **Thermal Safety Cutoff:** Configurable soft throttle (`80°C`), hard throttle (`85°C`), and auto-pause cutoff (`82°C`) with hysteresis auto-resume (`72°C`) and optional audio alerts.
- **Live Pi 5 Hardware Telemetry:** Connects to a lightweight, zero-dependency Python 3 bridge to read real `/sys/class/thermal`, `/proc/stat`, `/proc/meminfo`, and clock frequency metrics.
- **Simulation Mode:** Automatically falls back to a physics-based Pi 5 cooling model (Active Cooler, Passive Heatsink, or Bare Board) when no Python bridge is running.
- **CSV Export & Import:** Save full sessions to CSV or drag-and-drop past CSV logs to inspect curves, KPIs, and sortable/filterable data tables offline.
- **Themes:** Dark (Grafana-style) and high-contrast Light modes.

---

## Quick Start

### Option 1: Try it online (Simulated Mode & CSV Viewer)
Open the [GitHub Pages link](https://Negsol.github.io/pi5-thermal-bench/) in your browser to test the UI, run browser-based simulation curves, or analyze exported CSV files.

### Option 2: Live Raspberry Pi 5 Monitoring (Local / LAN)
> **Important:** Because GitHub Pages is served over `https://`, browsers typically block requests to plain `http://` LAN endpoints as Mixed Content. For live Pi 5 hardware telemetry, download `index.html` and open it directly from your computer (`file://`).

1. Download **`index.html`** from this repository and open it in your browser.
2. Go to the **Pi 5 Setup & Help** tab inside the app.
3. Choose **Local (`127.0.0.1`)** if running on the Pi 5 itself, or **Remote / LAN (`0.0.0.0`)** if monitoring from another computer.
4. Click **Download `pi5_telemetry.py`** (or copy the one-liner) and run it on your Raspberry Pi 5:
   ```bash
   python3 pi5_telemetry.py
   ```
5. Click **Connect** (or the status pill in the top bar) inside the dashboard.

*(Note: When monitoring over LAN from another PC, browser Web Workers stress the PC running the browser—not the Pi 5. To stress the Pi 5 remotely, run `stress-ng --cpu 4 --timeout 2h` via SSH.)*

---

## Raspberry Pi 5 Thermal Reference

| Condition | Temp Range | Behavior |
| :--- | :--- | :--- |
| Idle (Active Cooler) | 38–48 °C | 2400 MHz ready |
| 100% Load (Active Cooler) | 60–74 °C | Sustained 2400 MHz |
| Soft Throttle | 80.0 °C | Clock steps down |
| Hard Throttle | 85.0 °C | Aggressive clock cap |
| Recommended Cutoff | 82.0 °C | Auto-pause stress |

---

## CSV Format

Exported and imported CSV files use the following columns:

```csv
timestamp_iso,elapsed_sec,temp_c,cpu_pct,freq_mhz,ram_pct,ram_stress_mb,load_target_pct,workers,state,source
```

---

## License

This project is licensed under the [MIT License](LICENSE).
