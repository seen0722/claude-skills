# Report Sections — Detailed Writing Guide

Each section below describes what data to extract, how to present it, and what analysis to provide.

## Section 1: Executive Summary

3-4 bullet points highlighting the most critical findings. Always include:
1. **Deep Doze discharge rate** and comparison to ideal (< 20 mAh/h)
2. **Top suspend abort source** (usually timerfd) with count and percentage
3. **Top hardware/software wakeup contributor** (modem, WiFi, GMS)
4. **Connectivity anomaly** if present (high WiFi traffic in Doze, OOS percentage)

If comparing to a previous report, add a blockquote noting the delta.

## Section 2: Power Manager State Snapshot

Source: `analyze-power.mjs` Section 3 (Power Manager State)

### 2.1 Main State Table
| Parameter | Value | Note |
|-----------|-------|------|
| mWakefulness | Dozing/Awake/Asleep | Current state |
| mIsPowered | true/false | Charging? |
| mPlugType | 1=AC, 2=USB, 4=Wireless | |
| mBatteryLevel | N% | |
| mLastSleepReason | timeout/application/... | |
| mUseAutoSuspend | true/false | |
| mDeviceIdleMode | true/false | Doze active? |

### 2.2 Active Wake Locks
List each with type, tag, uid, pid, duration. If none → "快照時無任何 active wake lock。"

### 2.3 Suspend Blockers
Table with name and ref count. All ref count=0 is healthy.

**Conclusion**: Summarize whether snapshot is healthy or shows anomalies.

## Section 3: Battery Statistics

Source: `analyze-power.mjs` Section 4 (Battery Statistics) + Section 16 (Connectivity)

### 3.1 Overall Battery Usage Table
Key fields: Battery Capacity, Total Discharge, Time on Battery, Screen On Time (% and count), Screen Off/On Discharge, Total Partial Wakelock Time, Connectivity Changes.

### 3.2 Doze Mode Statistics Table
| Mode | Duration | Discharge | Discharge Rate |
Deep Doze and Light Doze rows. Include cycle count and longest cycle.

**Critical callout**: If Deep Doze rate > 20 mAh/h, add bold blockquote explaining the significance.

### 3.3 Connectivity Power Summary
Table: Radio | Active Time | Power | Data
Rows: Cellular, WiFi, Bluetooth, GPS

Add cellular RAT breakdown (LTE/OOS percentages) and signal strength distribution if available.

## Section 4: Kernel Suspend/Resume Analysis

Source: `analyze-power.mjs` Section 9 (Suspend Statistics) + Section 15 (Raw Kernel Suspend Data)

**Data source priority**: Check `suspendStats.source` field:
- `suspend_stats_section`: Counters from `dumpsys suspend_control_internal` (`/sys/power/suspend_stats`). Available in both user and userdebug builds. Cumulative, not affected by log buffer overflow.
- `kernel_log`: Parsed from kernel log entries. May be incomplete on user build or long-running devices due to log buffer overflow.
- `merged`: Section counters (authoritative totals) + kernel log abort/wakeup source details.

**Important**: If `source` is `kernel_log` and `totalSuspendAttempts` is 0, it likely indicates log buffer overflow, NOT that no suspend occurred.

### 4.1 Suspend Cycle Statistics
| Event | Count | Description |
Suspend entry, Pending abort, Task freeze abort, Device fail

### 4.2 Suspend Abort Source Breakdown

**CRITICAL — Observations ≠ Abort Events**:
- **Abort count** (e.g., 46) comes from `/sys/power/suspend_stats` `fail` counter = actual abort events
- **Source observations** (e.g., timerfd 274) come from kernel log pattern matching = log entry count

One abort event may produce multiple log entries (kernel checks pending wakeup sources multiple times per attempt). Observations can be **much larger** than abort count (e.g., 274 observations for 46 aborts). Always state the actual abort count first, then present observations separately.

Format:
```
**Actual abort events: N** (from suspend_stats)

| Wakeup Source | Log Observations | % of Observations | Description |
```

Sort by count descending. Calculate percentage using total source observations as denominator (not abort event count). Always add a callout explaining the observation vs event distinction to prevent reader confusion.

### 4.3 Last Active Wakeup Source (if userdebug)
| Source | Count | Percentage | Description |

### 4.4 Last Failed Device (from suspend_stats section)
Shows `last_failed_dev`, `last_failed_step`, `last_failed_errno` if available. Identifies the specific device driver and suspend phase that failed most recently.

### 4.5 Device Suspend Failure (if any)
Note the failing device and error code.

## Section 5: Kernel Wake Lock Analysis

Source: `analyze-power.mjs` Section 7 (Kernel Wake Locks)

### 5.1 Top 10 Table
| Rank | Wake Lock | Total Time | Count | Avg Time | Description |
Format time: >= 60s → "Xm Ys", 1-59s → "Xs", < 1s → "NNNms"

Provide description for each known wakelock:
- PowerManagerService.WakeLocks → 上層 partial wakelock 匯總
- em7590_wake_ws → Sierra EM7590 LTE Modem
- qcom_rx_wakelock → Qualcomm modem RX 喚醒
- hal_bluetooth_lock → BT HAL
- bq40z50-monitor-info → TI BQ40Z50 電池電量計
- NETLINK → 網路事件通知
- qup_uart → Qualcomm UART 串口

## Section 6: Application-Level Partial Wake Lock Analysis

Source: Parser `parsePartialWakeLocks()` extracts from DUMPSYS BATTERYSTATS "All partial wake locks:" section. Format: `Wake lock <uid> <name>: <time> (<count> times) max=N actual=N realtime`

### 6.1 Top Partial Wake Locks Table
| Rank | Wake Lock | Owner | Total Time | Count |

### 6.2 Per-UID Summary Table
| UID | App | Total Wakelock Time | Main Wakelocks |

Common UIDs: 1000=system, 1001=phone, 1002=bluetooth, u0aXXX=apps

## Section 7: Alarm Manager Wakeup Analysis

Source: `analyze-power.mjs` Section 8 (Alarm Wakeup Stats)

### 7.1 Top Alarm Apps Table
| Rank | App (UID) | Wakeups | Top Alarms |

### 7.2 Frequency Analysis
Calculate interval: `statistics_period_minutes / wakeup_count`
- GCM Heartbeat: typical 13-45 min (shorter on cellular, longer on WiFi)
- Settings PERIODIC_JOB_UPDATE: should be ~60 min
- DeviceIdleController.deep: corresponds to Doze maintenance windows

## Section 8: Device Idle (Doze) State

Source: `analyze-power.mjs` Section 5 (Doze State) + Section 6 (Doze Settings)

### 8.1 Snapshot State Table
mState, mLightState, mScreenOn, mCharging, mDeepEnabled, mLightEnabled

### 8.2 Doze Parameters vs AOSP Table
| Parameter | Value | AOSP Default | Diff |
Flag any significant deviations (e.g., inactive_to 1m vs 30m = "縮短 30x")

### 8.3 Maintenance Window Timeline
```
15m → 30m → 1h → 2h → 4h → 6h (上限)
```

## Section 9: Estimated Power Consumption

Source: `analyze-power.mjs` Section 14 (Estimated Power Use)

### 9.1 Per-Component Table
| Component | Estimated Power (mAh) | Note |

### 9.2 Top Power UIDs (if available)

### 9.3 Gap Analysis

Compare **Computed Drain** (power model estimate) vs **Actual Drain** (coulomb counter measurement).

**Important**: Do NOT use `Discharge: NNN mAh` from "Statistics since last charge:" — it equals `Computed drain` on many devices, making the gap always 0%. Instead, use the `actual drain` value from the `Capacity:` line in "Estimated power use (mAh):":
```
Capacity: 13395, Computed drain: 1018, actual drain: 536-1072
```

`actual drain` may be a range (e.g., `536-1072`). Use the midpoint for comparison and show the full range.

| Metric | Value |
|--------|-------|
| Computed Drain (power model) | NNN mAh |
| Actual Drain (coulomb counter) | X–Y mAh (midpoint: Z) |
| Overestimate | NNN mAh |
| Overestimate % | NN.N% |

If overestimate > 50%, add callout: "power model 與 coulomb counter 差距顯著，power profile 校準可能需要調整"

## Section 10: Findings & Recommendations

### 10.1 Critical Issues (P0)
Table: # | Issue | Impact | Evidence | Recommendation

Typical critical issues:
- Deep Doze rate > 2x ideal
- timerfd abort > 50%
- Power profile inaccuracy > 80% unaccounted

### 10.2 High Priority (P1)
WiFi in Doze, modem wakelock, cellular OOS, specific app wakelocks

### 10.3 Medium Priority (P2)
GMS sensor collection, Play Store background jobs, SELinux denials

### 10.4 Cross-Report Comparison (if previous data exists)
Delta table showing changes between reports

## Section 11: Data Sources Used

| Section | Data Source |
List each bugreport section referenced in the analysis.

Final line: bugreport filename and size.
