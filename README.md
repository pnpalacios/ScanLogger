# Scan Logger (Android)

Scans and logs **Wi‑Fi routers/access points**, **Bluetooth (classic)**, **Bluetooth LE** devices,
**devices connected to your Wi‑Fi network**, and **cell towers** (serving + neighbors: LTE, 5G NR, WCDMA, GSM, CDMA), then saves the logs as **Excel (.xlsx)** files.

[![Download Scan Logger for Android](download.svg)](https://github.com/pnpalacios/ScanLogger/releases/latest/download/ScanLogger.apk)

Open this page on your phone and press the button, then open the downloaded file. Allow "Install unknown apps" for your browser if Android asks.

## Features
- Live list of everything found, sorted by signal strength. Tap a device for full details.
- Keeps scanning in the background (screen off) with a notification and a **Stop & save** button.
- **Autosave to Excel** when the Excel file reaches about **1, 2, 4, 5, 10, 15, 20, 23, 30, 50 or 100 MB** (or Off). The default, 23 MB, is a 25 MB email limit minus 2 MB.
- Each Excel file has a **Summary** sheet (one row per unique device: first/last seen, times seen,
  strongest/weakest signal) and **Log** sheets with every observation. Big logs spill over to "Log 2", "Log 3"…
  (Excel allows about 1 million rows per sheet).
- **Device menu**: tap any device to tick **🔔 Alert** (beep every time it is scanned, plus a notification), **✏️ Nickname**
  (your own name for it), **🚫 Ignore** (don't log it while it's around) or **🔇 Mute** (keep logging, hide it from the list).
  "⭐ Marked devices" lists them all. Every Excel log includes a **Device Rules** sheet with these settings, which
  Signal.Search reads.
- **Email** one or more saved logs. The app remembers the address you used last. You can also share logs
  to Drive, open them, or delete them.
- Copies of saved logs also go to **Downloads/ScanLogger**. You can turn this off.

Logged columns: Timestamp, Type, Name/SSID, Address (BSSID/MAC/IP), RSSI dBm, Frequency, Channel, Band,
Security, Est. distance, Details (Wi‑Fi standard and width, Bluetooth device class, BLE manufacturer, open ports, etc.).

## Android limits to know about
- **Location must be ON** and the app needs precise Location permission. Without it, Android hides Wi‑Fi and Bluetooth
  results. Nothing is uploaded anywhere.
- **Wi‑Fi scan throttling:** Android allows about 4 Wi‑Fi scans every 2 minutes. To scan more often, go to
  Developer options and turn off **Wi‑Fi scan throttling**.
- **MAC addresses:** many phones and watches use random Bluetooth/Wi‑Fi MAC addresses that change, so one device
  can show up as several entries. Since Android 10, apps can't read the MAC addresses of other devices on your LAN,
  so LAN devices are listed by IP, hostname and open ports.
- **BLE with screen off:** some phones pause unfiltered BLE scans while the screen is off. Turn on
  "Keep screen on while scanning" if BLE results stop.
- **Battery saver:** set the app's battery usage to **Unrestricted** so long scans aren't killed.
- **Email size:** most email services reject attachments over about 20–25 MB. An Excel file is much smaller than the raw
  log, but large logs are better shared to Google Drive.

Requires Android 8.0 or newer.
