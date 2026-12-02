# BatteryPulse Read-Only (Android)

A strictly **read-only** Jetpack Compose Android app that displays live battery health and charging telemetry without modifying any system settings, battery stats, charging limits, or background state.

## Read-Only Guarantee
- **Zero permissions** in `AndroidManifest.xml` (no `WRITE_SETTINGS`, no `INTERNET`, no storage/location permissions).
- Reads exclusively from `android.os.BatteryManager`, sticky `Intent.ACTION_BATTERY_CHANGED`, and read-only `PowerProfile` reflection.
- Overnight drain tracking runs purely in memory during unplugged sessions with zero disk or system mutations.

## Metrics Displayed
- **Exact Battery Health %**: Computed from `BATTERY_PROPERTY_CHARGE_COUNTER` (µAh) ÷ current level vs. design capacity (`PowerProfile.getBatteryCapacity()`).
- **Voltage & Current**: Live `EXTRA_VOLTAGE` (V / mV) and `BATTERY_PROPERTY_CURRENT_NOW` / `CURRENT_AVERAGE` (mA).
- **Power Input & Output Power**: Real-time `V × A` (Watts) split into charging input power and discharging output power.
- **Charge Time Remaining**: Uses `BatteryManager.computeChargeTimeRemaining()` (API 28+) with a capacity-based fallback.
- **Charger & Cable Compatibility**: Evaluates negotiated `max_charging_voltage` and `max_charging_current` against `EXTRA_PLUGGED` (`AC`, `USB`, `Wireless`) to detect USB-PD fast charging vs. cable/adapter bottlenecks.
- **Total Charge Cycles**: Reads `BatteryManager.EXTRA_CYCLE_COUNT` on Android 14+ (API 34+); displays `Unavailable` if the OS/OEM does not report it.
- **Battery Life Left & Overnight Drain**: Estimates remaining discharge time from `CHARGE_COUNTER ÷ |CURRENT_AVERAGE|`, measures unplugged idle drain (`%/hr`), and projects 8-hour overnight drain.

## Build & Run
1. Open the `BatteryPulseReadOnly` folder in **Android Studio** (Ladybug or newer, JDK 17).
2. Let Gradle sync (`compileSdk = 35`, `minSdk = 26`).
3. Run on a physical Android device (emulators report static/simulated `BatteryManager` values).
