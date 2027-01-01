![APEX GO Banner](assets/apex_go_banner.png)

# APEX GO

[![Platform Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com)
[![Navigation Cycling](https://img.shields.io/badge/Navigation-Cycling-00B8D9?style=for-the-badge&logo=googlemaps&logoColor=white)](#key-features)
[![EKD01 BLE](https://img.shields.io/badge/Display-EKD01_Bluetooth-006B70?style=for-the-badge&logo=bluetooth&logoColor=white)](#ekd01-display-integration)
[![Privacy](https://img.shields.io/badge/Privacy-You_choose-5B8C5A?style=for-the-badge&logo=shield&logoColor=white)](PRIVACY.md)
[![License](https://img.shields.io/badge/License-Proprietary_Freeware-FF007F?style=for-the-badge)](LICENSE)
[![Support Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/j4ckp0t85)
[![Donate PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/donate/?business=ZDARGHTS7LUDA&no_recurring=1&currency_code=EUR)

**APEX GO** is a cycling and e-bike navigation companion, with optional Bluetooth integration for the Varstrom EKD01 display. Plan a ride, follow turn-by-turn directions, bring your own GPX tracks, and keep useful ride information close at hand.

APEX GO is part of the Apex companion apps. Online route planning and map content use third-party services; the app also supports navigating imported GPX tracks without requesting an online route.

---

## Support the Project

APEX GO is provided free of charge. There are no subscriptions, in-app purchases, or advertising paywalls. If the app is useful to you, voluntary support helps fund ongoing development.

| Platform | Link | Description |
| :--- | :--- | :--- |
| **Ko-fi** | [Support via Ko-fi](https://ko-fi.com/j4ckp0t85) | Send a one-time tip or buy a coffee. |
| **PayPal** | [Donate via PayPal (EUR)](https://www.paypal.com/donate/?business=ZDARGHTS7LUDA&no_recurring=1&currency_code=EUR) | Make a voluntary project donation. |

Donations are optional and do not purchase a license, guarantee support, or create an obligation to provide updates. See [LICENSE](LICENSE) for the distribution terms.

---

## Key Features

### Cycling maps and online route planning

Explore an interactive map, search for an address or place, or select a destination directly on the map. APEX GO uses [OpenRouteService](https://openrouteservice.org/) to calculate cycling routes, with profiles for everyday cycling, e-bikes, mountain bikes, and road bikes. Choose a profile to suit the ride and review the proposed route before starting.

During navigation, the map follows your position and shows the current maneuver, upcoming turns, remaining distance, and arrival information. Spoken instructions help you keep your attention on the road. If you leave an online route, the app can recalculate a route to your destination.

Online routing requires an internet connection and your own OpenRouteService API key, entered in Settings. Map styles and tiles are supplied separately by CARTO; place search uses other online providers. See [PRIVACY.md](PRIVACY.md) for details.

### Optional obstacle check (beta)

Enable the optional obstacle check in Settings to look for mapped access restrictions and obstacles along an online route or imported GPX track. The check uses **Overpass API** and **Geofabrik Postpass**, selecting between the two providers according to availability. It relies on OpenStreetMap data, not live traffic or real-time road-closure reports.

When a mapped blocker is found on an online route, APEX GO can try to calculate an alternative. An imported GPX track is checked as-is and is not changed to create a detour. The app reports when a check is unavailable or incomplete: an unchecked route is not a verified clear route. This beta feature needs an internet connection, and even a successful check cannot identify every hazard or guarantee that a route is passable.

### Import GPX and navigate offline

Bring GPX tracks or routes from other sources into your on-device library. Preview the selected track or segment, inspect its route and elevation profile, and keep notes for later. Multi-part files let you choose the continuous section you want to follow.

Start near the beginning of the selected track and follow its geometry with position, distance, spoken guidance, and compatible EKD01 display instructions. Guidance is generated from the track's shape, so a bend is an approximate cue, not necessarily a verified road junction. If you leave the track, APEX GO guides you back instead of requesting an online reroute.

GPX guidance works without an OpenRouteService key or an internet connection, including a network-free track view. Online map tiles depend on connectivity or cached data, and the optional obstacle check requires internet access.

### Saved places and points of interest

Keep frequently visited destinations in your personal POI library. Save a place from a search result, coordinates, or a point selected on the map; give it a name, an optional label, and notes. Browse places by label, edit or remove them, and select one as a destination when planning a ride.

Saved places also appear as labeled markers on the main map, so you can open a destination directly from the map. The library is stored on your device and does not require an account.

### Auto zoom and full-screen maps

Optional **auto zoom** brings the map closer as you approach a maneuver and widens the view on longer stretches, helping you see both junction detail and the road ahead. You can also use the manual zoom controls and turn auto zoom off.

Expand the map to a full-screen view when you want more room to follow or explore the route. GPX track previews can also be opened full-screen for a closer look before riding.

### EKD01 display integration

When paired with a compatible Varstrom EKD01-TB display and supported e-bike setup, APEX GO can send navigation maneuvers to the display over Bluetooth Low Energy and show available live bike telemetry in the app. The exact data and controls depend on the display, firmware, and BLE features exposed by the connected setup.

![EKD01 BLE Navigation Display](assets/ekd01_navigation_guide.jpg)

1. **Current maneuver (`65.0 m` + large left arrow):** Shows the active turn direction and the remaining distance to that junction (turn left after riding 65 m). While cruising farther from a turn, the main arrow shows straight until you approach the maneuver.
2. **Next maneuver preview (`0.4 km` + small right arrow):** Shows the upcoming turn after the current instruction and the **cumulative distance from your current position** to that turn (here, about 400 m ahead you will turn right).
3. **Remaining route distance (`5.3 km` + checkered flag):** Shows the total distance left to reach your destination.

APEX GO is a companion, not a substitute for the display, motor controller, brakes, or rider judgment. Review the [Disclaimer](DISCLAIMER.md) before use.

### Live cockpit and ride recording

The cockpit brings navigation and available bike data together in a smooth interface designed for 60 FPS animation. A connected display can provide live speed, battery level, and assist status; available readings depend on the hardware and firmware. Display controls, including assist level and lights, are available for compatible setups. With the matching experimental N22 display patch and motor firmware, the riding mode can also be changed while the bike is stopped. Actual animation performance depends on the device and system load.

Ride recording can save a session to a CSV file with available bike telemetry and recent GPS coordinates. View recording status in the app; completed files are published to the device's `Download/ApexDrive/Telemetry/` folder for the rider to access or copy. Recorded CSV sessions can be imported and analyzed using the companion application [Apex Telemetry](https://github.com/j4ckp0t85/apex-telemetry).

With the experimental extended N22 display patch and matching motor firmware, recordings include controller cadence, rider power, load voltage, current, drivetrain, energy, state, and flags. The `Extended_Source` and `Extended_Age_ms` columns identify fresh hardware samples (up to three seconds old); unavailable extended fields are `null`. On older firmware or after expiry, the existing modeled values remain in use. `Motor_Temp_Source` identifies measured motor temperature; the controller temperature is still an estimate, not a sensor reading. Existing recordings remain readable and recoverable.

Auto Assist uses fresh hardware cadence, rider power and motor temperature when available, otherwise it falls back to estimates. It disables itself when a fresh controller sample reports cruise mode. These experimental firmware readings and automatic control should be verified on the actual bike before riding; estimated temperature is not a substitute for a motor temperature sensor.

Ride recording can be turned off in Settings. Treat exported files as sensitive location and ride-history data.

---

## Getting Started

1. Download the official APK from the repository's **Releases** page.
2. Grant the location, Bluetooth/Nearby devices, and notification permissions needed for the features you use.
3. For online route planning, create or provide an OpenRouteService API key and enter it in Settings.
4. Choose a destination to plan an online route, or import a GPX track to navigate a saved route.
5. To use display features, pair with a compatible EKD01-TB and confirm the bike is stationary before changing settings or interacting with the phone.

An internet connection is needed for online route planning, place search, map content, and obstacle checks. Imported GPX track guidance can run without fetching a route from the routing service.

---

## Permissions

Android may request permissions depending on Android version and the feature being used.

| Permission | Why APEX GO uses it |
| :--- | :--- |
| Location | Current-position navigation, route progress, rerouting, reverse geocoding, and optional GPS points in recorded rides. Background location supports an active ride when the app is not in the foreground. |
| Nearby devices / Bluetooth | Finding and communicating with a compatible EKD01 display. |
| Notifications | Showing ongoing navigation and foreground-service status. |
| Internet and network state | Online routing, place lookup, map styles/tiles, and optional obstacle checks. |
| Wake lock / foreground service | Keeping an explicitly started navigation session running reliably while the screen is off, subject to Android and device settings. |

You can deny permissions for features you do not use. Some functions will then be unavailable. More detail is in [PRIVACY.md](PRIVACY.md).

---

## Privacy and AI Transparency

APEX GO does not use an Apex Go-operated account or ride-tracking backend. However, online features send relevant searches, coordinates, route details, or map requests to third-party providers. Optional ride recordings are stored on the device and may include GPS coordinates. Read the full [Privacy Policy](PRIVACY.md) before using the app.

AI tools may have assisted development and documentation. The app's navigation, rerouting, obstacle-check, and ride guidance behavior is implemented as conventional software logic; the app does not run a generative AI assistant. See [AI_DISCLOSURE.md](AI_DISCLOSURE.md).

---

## Safety

Plan and review your route before moving. Do not hold, read, or operate a phone while riding. APEX GO guidance can be delayed, incomplete, inaccurate, unavailable, or inconsistent with current road conditions. Always follow traffic laws, signs, terrain, and your own judgment. A route shown as clear is not a guarantee that it is safe or passable.

Read [DISCLAIMER.md](DISCLAIMER.md) for important limitations and terms.

---

## Project Documents

- [License](LICENSE)
- [Disclaimer](DISCLAIMER.md)
- [Privacy Policy](PRIVACY.md)
- [AI Disclosure](AI_DISCLOSURE.md)

*APEX GO is an independent community project and is not affiliated with OpenRouteService, Komoot, OpenStreetMap, Geofabrik, Varstrom, Tongsheng, or Android. Product names and trademarks belong to their respective owners.*