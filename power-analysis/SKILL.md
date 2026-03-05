---
name: power-analysis
description: "Analyze Android bugreport power management data and generate structured analysis reports (Markdown + HTML). Use this skill whenever the user provides bugreport ZIP files for power/battery analysis, mentions power management, Deep Doze discharge rate, suspend/resume analysis, kernel wakelocks, alarm wakeups, or wants to compare power metrics across multiple bugreports. Also trigger when the user says 'analyze power', 'power report', or provides .zip bugreport files for analysis."
---

# Power Management Analysis Skill

Analyze Android bugreport ZIP files and produce professional power management reports. This skill covers the full pipeline: data extraction, individual report writing, cross-report comparison, and HTML report generation.

## Quick Start

When the user provides one or more bugreport ZIP files:

1. **Extract data** — Run `analyze-power.mjs` on each ZIP
2. **Write individual reports** — One Markdown report per bugreport (11 sections)
3. **Write comparison report** (if 2+ bugreports) — Cross-report analysis (13 sections)
4. **Generate HTML** (if requested) — Dark-theme professional HTML version

## Phase 1: Data Extraction

Run the extraction script. The parser must be built first (one-time setup).

**IMPORTANT**: Before running any commands, check if `LOGCAT_AI_ROOT` is set. If not, ask the user for the path to their logcat-ai project root and set it inline. Do NOT guess or hardcode a path.

```bash
# One-time: ensure parser is built
cd $LOGCAT_AI_ROOT && npm run build -w packages/parser

# Extract power data from bugreport(s) — works from any directory
LOGCAT_AI_ROOT=<path-to-logcat-ai> node ~/.claude/skills/power-analysis/analyze-power.mjs <bugreport1.zip> [bugreport2.zip] ...
```

The script outputs 16 sections of structured data per bugreport:
1. Device Info
2. Health Score
3. Power Manager State (wakefulness, wake locks, suspend blockers)
4. Battery Statistics (discharge, Doze duration, rates)
5. Doze State snapshot
6. Doze Settings vs AOSP defaults
7. Kernel Wake Locks (top 10 by total time)
8. Alarm Wakeup Stats (top apps)
9. Suspend Statistics (attempts, aborts, success rate, data source, last failed device)
10. Insights Summary
11. ANR Analysis
12. Kernel Events
13. Raw Battery Stats (first 100 lines)
14. Estimated Power Use by component
15. Raw Kernel Suspend Data (abort sources, wakeup sources)
16. Connectivity Stats (cellular, WiFi, Bluetooth)

**Save the full output** — you'll reference it throughout the report writing.

## Phase 2: Individual Analysis Report

Write one Markdown report per bugreport. Save to `doc/power-management-analysis-<identifier>.md`.

### Report Header

```markdown
# Power Management Analysis Report

**Bugreport**: `<filename.zip>`
**Device**: <Model>, Android <version> (API <level>), <SoC>
**Build**: `<build fingerprint>` (<user|userdebug>), <kernel version>
**Analysis Date**: <YYYY-MM-DD>
**Statistics Period**: <start datetime> ~ <end datetime> (**<duration>**)
```

### 11 Required Sections

Follow this exact structure. Read `references/report-sections.md` for detailed guidance on each section.

| # | Section | Key Content |
|---|---------|-------------|
| 1 | **Executive Summary** | 3-4 bullet points: Deep Doze rate, top suspend abort source, top wakeup source, connectivity anomaly |
| 2 | **Power Manager State Snapshot** | mWakefulness, battery level, plug type, active wake locks table, suspend blockers table |
| 3 | **Battery Statistics** | Overall usage table, Doze mode stats (Deep/Light duration, discharge, rate), connectivity power summary (cellular/WiFi/BT/GPS) |
| 4 | **Kernel Suspend/Resume Analysis** | Suspend cycle counts, abort source breakdown table with percentages, last active wakeup sources, device suspend failures |
| 5 | **Kernel Wake Lock Analysis** | Top 10 table (name, total time, count, avg time, description), key observations |
| 6 | **Application-Level Partial Wake Lock Analysis** | Top 10 partial wakelocks table, per-UID summary table |
| 7 | **Alarm Manager Wakeup Analysis** | Top alarm apps table with wakeup counts and top alarm names, frequency analysis |
| 8 | **Device Idle (Doze) State** | Snapshot state table, Doze parameters vs AOSP defaults table, maintenance window timeline |
| 9 | **Estimated Power Consumption** | Per-component power table, top UIDs, computed vs actual drain gap analysis |
| 10 | **Findings & Recommendations** | 3 tiers: Critical (P0), High Priority (P1), Medium Priority (P2). Each with issue/impact/evidence/recommendation |
| 11 | **Data Sources Used** | Table of bugreport sections referenced |

### Analysis Guidelines

- **Deep Doze discharge rate** is the single most important metric. Ideal: < 20 mAh/h. Calculate: `discharge_mAh / duration_hours`
- **timerfd** is the most common suspend abort source across Trimble T70 devices (72-99%)
- **Suspend stats data source**: `suspendStats.source` field indicates data origin — `merged` (section counters + kernel log details), `suspend_stats_section` (section only), or `kernel_log` (kernel log only). Section counters come from `/sys/power/suspend_stats` via `dumpsys suspend_control_internal`, available in both user and userdebug builds, not affected by log buffer overflow
- **Abort observations ≠ abort events**: Kernel log abort source counts (e.g., timerfd 274) are log observations, NOT abort event counts (e.g., 46 from suspend_stats `fail`). One abort event may produce multiple log entries. Always state actual abort count first, then present observations separately with clear labeling
- **user vs userdebug build**: user build has almost no kernel suspend entry/exit logs, but suspend_stats section counters are still available — note this when `source` is `merged` or `suspend_stats_section`
- **Computed vs actual drain gap**: Compare `Computed drain` (power model) vs `actual drain` (coulomb counter) from the `Capacity:` line — do NOT use `Discharge:` from Stats section (it equals Computed drain on many devices). If overestimate > 50%, note power profile calibration issue
- **WiFi in Deep Doze**: If WiFi kernel active > 10% during Deep Doze, flag as anomaly — apps may bypass Doze network restrictions
- **Normalize rates for comparison**: Always convert counts to per-hour rates when comparing across different statistics periods
- All tables use `|` Markdown format. Bold critical values with `**`
- Use `>` blockquotes for analytical commentary after data tables
- Write analysis in **Traditional Chinese** (繁體中文), technical terms in English

## Phase 3: Comparison Report (2+ bugreports)

When analyzing multiple bugreports, write a comparison report to `doc/power-management-comparison-report.md`.

### 13 Required Sections

| # | Section | Content |
|---|---------|---------|
| 1 | **Bugreport Overview** | Side-by-side metadata table (filename, build type, period, capacity, battery level) |
| 2 | **Core Metrics Comparison** | Discharge rates, Deep Doze rates with ASCII bar chart, Light Doze |
| 3 | **Kernel Suspend Analysis** | Suspend stats comparison, timerfd cross-report consistency, full abort source matrix |
| 4 | **Kernel Wake Lock Analysis** | Normalized per-hour comparison table, key observations per wakelock |
| 5 | **Connectivity** | WiFi state comparison, cellular state comparison, correlation analysis (radio active vs discharge rate) |
| 6 | **Alarm Wakeup Analysis** | Normalized per-hour rates, GCM heartbeat trend, Settings periodic job trend |
| 7 | **Partial Wakelock Analysis** | Normalized per-hour comparison, key observations (deviceidle_maint consistency, GMS trend) |
| 8 | **Doze Configuration** | Confirm settings consistency across reports, list AOSP deviations |
| 9 | **Estimated Power** | Computed vs actual drain gap for each report, unaccounted percentage |
| 10 | **Additional Observations** | Report-specific anomalies (e.g., ipa_pm_notify, SELinux denials), build type impact on analysis capability |
| 11 | **Root Cause Analysis** | Hierarchical decomposition tree (hardware baseline → modem → timerfd/alarm → WiFi), WiFi impact quantification, cross-report consistency matrix |
| 12 | **Prioritized Recommendations** | P0/P1/P2/P3 tiers with action/expected impact/effort/evidence |
| 13 | **Conclusion** | 5-6 numbered key findings, recommended next steps |

### Comparison Guidelines

- **Normalize everything to per-hour rates** when comparing different statistics periods (e.g., 6 days vs 14 hours)
- Include **ASCII bar charts** for key metrics (Deep Doze rate, alarm frequency, OOS percentage)
- Use the format:
  ```
  Deep Doze Discharge Rate (mAh/h)
  Ideal    ────── 20 ─┤
  Report1  ────── XX ─┤ ███████░░░░ (N.Nx)
  Report2  ────── XX ─┤ █████████░░ (N.Nx)
  ```
- **Cross-report consistency** determines confidence: if all reports show the same pattern → "confirmed"; if 2/3 → "likely"; if 1/3 → "needs further observation"
- Quantify WiFi impact: baseline (no WiFi) + WiFi delta ≈ measured rate

## Phase 4: HTML Report Generation

When the user requests an HTML version, generate a self-contained HTML file with dark theme. Read `references/html-style-guide.md` for the complete CSS and component patterns.

Key design elements:
- Dark theme (bg: #0f1117, surface: #1a1d27, accent: #6c8cff)
- Summary cards grid at top (4 cards: reports count, Deep Doze rate range, key issue, top recommendation)
- Severity badges: critical (red), warning (amber), ok (green), info (cyan)
- ASCII bar charts converted to visual `<div>` bars with percentage widths
- Sticky TOC sidebar
- Highlight rows in tables for anomalous values
- Responsive layout, print-friendly styles
- Self-contained (all CSS inline, no external dependencies)

## Android Domain Knowledge Reference

### Deep Doze Discharge Rate Benchmarks
| Rating | Rate (mAh/h) | Color |
|--------|-------------|-------|
| Excellent | < 10 | Green |
| Good | 10-20 | Green |
| Marginal | 20-40 | Amber |
| Poor | 40-80 | Red |
| Critical | > 80 | Red |

### Doze State Machine
```
Screen off → INACTIVE → Light Idle ⇄ Light Maintenance (5-30m)
                │
          Motion detection
                │
                ▼
         SENSING → LOCATING → Deep Idle ⇄ Deep Maintenance
         (exponential: idle_to → idle_to*factor → ... → max_idle_to)
```

### AOSP Default Doze Parameters
| Parameter | Default | Description |
|-----------|---------|-------------|
| inactive_to | 30m | Time before entering inactive |
| idle_to | 5m | First Deep Idle duration |
| idle_factor | 2.0 | Exponential growth factor |
| max_idle_to | 6h | Maximum idle duration |
| light_idle_to | 5m | First Light Idle duration |
| light_max_idle_to | 15m | Maximum Light Idle duration |

### Kernel Suspend Abort Sources
| Source | Meaning |
|--------|---------|
| timerfd | Userspace timer (AlarmManager, timerfd_create) |
| qrtr_ws | QMI Router — Modem communication |
| em7590_wake_ws | Sierra EM7590 LTE Modem |
| eventpoll | Kernel epoll event |
| bq40z50-monitor-info | TI BQ40Z50 battery gauge IC |
| NETLINK | Network subsystem event |
| hal_bluetooth_lock | Bluetooth HAL |
| battery_charger | PMIC charging controller |

### BatteryStats CHECKIN Kernel Wakelock Format
```
9,0,l,kwl,<name>,<totalTimeMs>,<count>
```
