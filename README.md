### Summary of Adjustments Made
- Updated **Built-in Stress Engine** & **Live Pi 5 Hardware Telemetry** to reflect **remote Start / Pause / Stop CPU & RAM stress directly on the Pi 5** via the Python 3 bridge's `/stress` endpoint (`multiprocessing` workers, zero external dependencies).
- Updated **Interactive Telemetry Chart** to reflect true time-based X-axis scaling, rolling windows (`5m`, `15m`, `1h`, `Full`), cursor-anchored zoom/pan, and continuous timeline recording during Pause cooldowns.
- Replaced the outdated LAN stress warning under **Quick Start → Option 2** with the new remote stress behavior (keeping `stress-ng` as an optional native SSH alternative) and added a quick note on opening port `8765/tcp` if UFW is enabled.

---

### Updated `Pi5 Thermal & Stress Bench_v3.md`

```markdown
# Pi5 Thermal & Stress Bench

A zero-dependency, single-file HTML5 dashboard for monitoring Raspberry Pi 5 thermal telemetry and running configurable CPU/RAM stress tests on Ubuntu ARM64—locally or over LAN.

**[Live Demo (GitHub Pages)](https://Negsol.github.io/pi5-thermal-bench/)** *(Simulated Mode & CSV analysis)*

---

## Features

- **Zero Dependencies:** Everything (HTML, CSS, JS, Canvas charting, Web Workers, and embedded Python 3 bridge scripts) is contained in a single `index.html` file.
- **Interactive Time-Based Telemetry Chart:** High-DPI Canvas chart with true time-scaled X-axis ticks, rolling time window presets (`5m`, `15m`, `1h`, `Full`), cursor-anchored scroll zoom, drag-to-pan, hover tooltips, continuous cooldown recording while paused, and automatic point decimation for multi-hour runs.
- **Dual-Mode CPU & RAM Stress Engine:**
  - **On Raspberry Pi 5 (Local or Remote LAN):** When connected to the Python 3 bridge, Start / Pause / Stop and slider changes control real `multiprocessing` worker processes directly on the Pi 5 (bypassing the Python GIL).
  - **Standalone / Simulated Mode:** Falls back to browser Web Workers when no bridge is connected.
  - Supports four configurable load profiles:
    - **Sustained** (constant target load)
    - **Stepped Ramp-Up** (25% → 50% → 75% → 100%)
    - **Thermal Wave** (20% ↔ 100% over a 5-minute cycle)
    - **Burst / Spike** (80% base + 100% spikes)
  - Optional **RAM stress allocation** (0–2048 MB), safely freed on Stop.
- **Thermal Safety Cutoff:** Configurable soft throttle (`80°C`), hard throttle (`85°C`), and auto-pause cutoff (`82°C`) with hysteresis auto-resume (`72°C`) and optional audio alerts.
- **Live Pi 5 Hardware Telemetry & Remote Control:** Connects to a lightweight, zero-dependency Python 3 `ThreadingHTTPServer` bridge (`/metrics` + `/stress`, with CORS and Private Network Access headers) to stream real `/sys/class/thermal`, `/proc/stat`, `/proc/meminfo`, per-core usage, and clock frequency metrics.
- **Simulation Mode:** Automatically falls back to a physics-based Pi 5 cooling model (Active Cooler, Passive Heatsink, or Bare Board) when no Python bridge is running.
- **CSV Export & Import:** Save full sessions to CSV or drag-and-drop past CSV logs to inspect curves, KPIs, and sortable/filterable data tables offline.
- **Themes:** Dark (Grafana-style) and high-contrast Light modes.

---

## Quick Start

### Option 1: Try it online (Simulated Mode & CSV Viewer)
Open the [GitHub Pages link](https://Negsol.github.io/pi5-thermal-bench/) in your browser to test the UI, run browser-based simulation curves, or analyze exported CSV files.

### Option 2: Live Raspberry Pi 5 Monitoring & Stress Control (Local / LAN)
> **Important:** Because GitHub Pages is served over `https://`, browsers block requests to plain `http://` LAN endpoints as Mixed Content. For live Pi 5 hardware telemetry and remote stress control, download `index.html` and open it directly from your computer (`file://`).

1. Download **`index.html`** from this repository and open it in your browser.
2. Go to the **Pi 5 Setup & Help** tab inside the app.
3. Choose **Local (`127.0.0.1`)** if running on the Pi 5 itself, or **Remote / LAN (`0.0.0.0`)** if monitoring and controlling the Pi 5 from another computer.
4. Click **Download `pi5_telemetry.py`** (or copy the single-line command) and run it on your Raspberry Pi 5:
   ```bash
   python3 pi5_telemetry.py
   ```
   *(If connecting over LAN and Ubuntu's UFW firewall is active, allow port `8765/tcp` with `sudo ufw allow 8765/tcp` and check the Pi's IP via `hostname -I`.)*
5. Enter your Pi 5 endpoint (or use the **Quick Set Pi 5 IP** helper in the Help tab) and click **Connect**. You should see **Pi 5 Live** and **Pi 5 Remote OK**.

*(Tip: Clicking **Start / Pause / Stop** from a remote PC directly stresses and stops worker processes on the Raspberry Pi 5 via the `/stress` bridge endpoint—your remote PC stays idle. If you prefer native C-level SIMD stress testing via SSH alongside live monitoring, you can optionally run `stress-ng --cpu 4 --timeout 2h` on the Pi 5.)*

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
```
