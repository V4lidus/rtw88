# rtw88 Connectivity Improvements

Summary of changes made on `claude/improve-driver-bandwidth-O2vTK` to improve
connection reliability and reduce disconnections under real-world conditions.

## Changes implemented

### 1. Hardware retry limits raised to maximum (rtw88xxa, rtw8814a, rtw8723d, rtw8703b)

`REG_RETRY_LIMIT` encodes the short-retry limit (high byte) and long-retry limit
(low byte). The previous value `0x3030` (48/48) was conservative; `0x3f3f` (63/63)
raises both to the hardware maximum. At range or under interference the MAC will
attempt each frame far more times before giving up, which dramatically reduces
frame loss that would otherwise trigger a disconnect.

Files changed:
- `rtw88xxa.c` — direct write in `rtw88xxa_init_adaptive_ctrl()`
- `rtw8814a.c` — direct write in hardware init
- `rtw8723d.c` — `WLAN_RL_VAL` macro changed from `0x3030` to `0x3f3f`
- `rtw8703b.c` — `WLAN_RL_VAL` macro changed from `0x3030` to `0x3f3f`

### 2. Short Guard Interval disabled globally (main.c)

Removed `IEEE80211_HT_CAP_SGI_20`, `IEEE80211_HT_CAP_SGI_40` from HT capabilities
and `IEEE80211_VHT_CAP_SHORT_GI_80` from VHT capabilities.

SGI shrinks the OFDM guard interval from 800 ns to 400 ns for a roughly 11% peak
throughput gain, but at the cost of elevated inter-symbol interference when
multipath delay spread approaches that window. On marginal links (range, walls,
RF noise) this leads to burst errors and MCS fallback or disconnections. Disabling
SGI trades a small peak-rate reduction for substantially more stable connections.

### 3. AMPDU density corrected for older chips (rtw8812a, rtw8821a, rtw8723d, rtw8703b)

`ampdu_density` advertises the minimum inter-MPDU start spacing that the hardware
requires from peers. These four chips were set to `IEEE80211_HT_MPDU_DENSITY_16`
(32 µs), which is the most conservative legal value. All newer rtw88 chips
(rtw8814a, rtw8821c, rtw8822b, rtw8822c) use `IEEE80211_HT_MPDU_DENSITY_2` (4 µs).

Changing to `DENSITY_2` aligns these chips with the rest of the driver family and
allows peers to send A-MPDUs at the same density they would use for any other
modern hardware, meaningfully improving throughput in A-MPDU sessions.

### 4. WoWLAN keep-alive period shortened (fw.c)

`rtw_fw_set_keep_alive_cmd()`: `.period` changed from `5` to `2` seconds.

While suspended the firmware sends null-data frames to the AP at this interval to
prevent the AP aging out the station entry. A 5-second gap is long enough for some
APs to expire the association; 2 seconds keeps the entry reliably alive.

### 5. WoWLAN disconnect retry count doubled (fw.c)

`rtw_fw_set_disconnect_decision_cmd()`: `.retry_count` changed from `5` to `10`.

This is the number of consecutive null-data probe failures the firmware tolerates
before declaring a link-loss event and waking the host. Doubling it prevents
spurious wake-ups on momentarily congested or high-latency APs.

### 6. Parallel scan SSID limit increased (main.h)

`RTW_SCAN_MAX_SSIDS` changed from `4` to `8`. This allows the driver to probe for
more networks in a single scan pass, which reduces roaming latency when the device
needs to locate a better AP.

---

## Changes that could NOT be implemented in this driver

The following connectivity-related parameters live in the kernel's mac80211 /
cfg80211 / net core layers and cannot be tuned from a low-level driver:

| Parameter | Kernel location | Why not here |
|---|---|---|
| Auth / association retry count | `net/mac80211/mlme.c` — `IEEE80211_AUTH_MAX_TRIES` / `IEEE80211_ASSOC_MAX_TRIES` | mac80211 state machine, not exposed to drivers |
| Beacon loss tolerance (beacon_loss_count threshold) | `net/mac80211/mlme.c` — `IEEE80211_BEACON_LOSS_COUNT` | mac80211 internal; driver only sets the `hw_flags` |
| Active keep-alive probing while connected | `net/mac80211/mlme.c` — `IEEE80211_CONNECTION_IDLE_TIME` | Controlled by the mac80211 connection monitor |
| Scan dwell time per channel | `net/mac80211/scan.c` — `IEEE80211_SCAN_MIN_REST_TIME` / `MAX_REST_TIME` | mac80211 scheduler |
| Roaming RSSI threshold / trigger | userspace (wpa_supplicant `bgscan`, kernel `cfg80211` roam trigger) | Policy decision above driver level |
| BSS re-association retries | `net/mac80211/mlme.c` | mac80211 state machine |

These constants can be changed by building a custom kernel or patching mac80211
directly — they are deliberately not part of the driver API.
