# Privacy Policy — WeatherWhat

**Last updated:** December 26, 2026  
**Public Policy URL:** [https://tuelve.github.io/weatherwhat-privacy/](https://tuelve.github.io/weatherwhat-privacy/)

WeatherWhat is a self-contained, client-side, privacy-first weather application. We do **not** operate any application backend servers, user accounts, advertising SDKs, analytics trackers, or cloud databases.

## 1. Data We Collect on Developer Servers
**None.** WeatherWhat collects, transmits, or stores **zero** personal or device data on developer-controlled servers.

## 2. Approximate Location Usage (`ACCESS_COARSE_LOCATION`)
- **Optional & Foreground-Only:** Location permission is completely optional. You can use all features of WeatherWhat by manually searching for a city, street address, or coordinates without granting location access.
- **One-Shot Coarse Lookup (Pure AOSP `LocationManager` on Android):** When you explicitly tap **"Use Approximate Current Location"**, the app requests a single foreground coarse location reading from your operating system (using Android's built-in AOSP `LocationManager` with `forceLocationManager: true` rather than Google Play Services Fused Location). WeatherWhat never accesses location in the background and strips all background/foreground-service location components.
- **On-Device Coordinate Rounding (~1.1 km):** Before making any weather forecast request, your device coordinates are rounded locally in memory to **2 decimal places (~1.1 km / ~0.7 mi)** and raw sensor coordinates are discarded.

## 3. Direct Client-to-API Network Requests
WeatherWhat never transmits partial keystrokes while you type. Network requests use **HTTPS (TLS-encrypted)** directly from your device to public meteorological and open-data APIs only when needed:
1. **Open-Meteo (`api.open-meteo.com`, `archive-api.open-meteo.com`, `geocoding-api.open-meteo.com`):**
   - Receives rounded 2-decimal (`~1.1 km`) latitude/longitude coordinates to return multi-model weather forecasts and historical averages.
   - Receives submitted **city/place search text** when you press Search on a non-address place query (street-address queries and incomplete coordinate fragments are not sent to Open-Meteo).
   - Subject to the [Open-Meteo Privacy Policy](https://open-meteo.com/en/terms).
2. **Photon by Komoot (`photon.komoot.io`):**
   - Receives submitted **street-address / postal search text** (or fallback landmark queries when Open-Meteo has no city match) only after you explicitly press Search, or receives **2-decimal rounded coordinates** to resolve a place name when you submit a coordinate pair or use approximate current location.
   - Powered by OpenStreetMap data; subject to [Komoot / Photon Terms](https://photon.komoot.io/).
3. **Self-Contained WebApp Bundles (`--no-web-resources-cdn`):**
   - Production WebApp builds bundle rendering and font assets locally so opening the app does not contact third-party Google CDNs (`gstatic.com`).

## 4. On-Device Local Storage, Backup Exclusion & Deletion
- Saved locations, recent offline forecast caches (automatically pruned after 14 days), and opt-in historical forecast snapshots (**Store History** toggle) are stored **exclusively locally on your device**:
  - **iOS / iPadOS:** Stored in `Application Support` and the optional `group.io.github.tuelve.weatherwhat` Home Screen Widget container, both marked `isExcludedFromBackup = true` so iCloud and Finder/iTunes backups do not export your location database.
  - **Android:** Configured with `allowBackup="false"`, `fullBackupContent`, and Android 12+ `dataExtractionRules` excluding local app and Home Screen Widget files from both cloud backups and device-to-device transfers.
  - **Home Screen Widgets:** When placed on your Home Screen, OS-scheduled widget refreshes (~30 minutes) reuse only the saved 2-decimal (`~1.1 km`) rounded coordinates directly against `api.open-meteo.com` and never access device GPS in the background.
- Removing a saved location (or replacing a previous GPS location) immediately purges its cached forecast, history snapshots, and climate normals from local storage.
- You can turn off historical storage and permanently delete all stored historical data at any time using the **Clear History** button inside the app, or by clearing app storage / uninstalling the application.

## 5. Data Attributions
- Weather forecast and historical data provided by [Open-Meteo.com](https://open-meteo.com/) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), combining models from ECMWF, NOAA (GFS), DWD (ICON), Météo-France (AROME/ARPEGE), and Environment Canada (GEM).
- Geocoding and address data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL) via Photon.

## 6. Contact
For privacy questions or inquiries, please open an issue at: [https://github.com/tuelve/weatherwhat-privacy/issues](https://github.com/tuelve/weatherwhat-privacy/issues)
