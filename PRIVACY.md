# Privacy Policy

**Last updated:** December 12, 2026
**Application:** APEX GO for Android

APEX GO is designed to keep ride history and settings on your device. The app
does not operate an Apex Go account service or a server that collects ride
histories. Some features require sending information to independent online
service providers, as described below.

## 1. Information handled by the app

Depending on the features you use, APEX GO may access or create:

- Precise or approximate device location for current-position navigation,
  route progress, rerouting, reverse geocoding, and optional ride recording.
- Bluetooth information and telemetry made available by a paired EKD01 display.
- Search text, selected destinations, and route preferences for online routing
  and place lookup.
- Saved settings, favorite places, imported GPX tracks, and ride files.

Settings, favorites, and imported tracks are stored on the device. When ride
recording is enabled, session CSV files may include available bike telemetry,
timestamps, and recent GPS coordinates. Completed files are published to
`Download/ApexDrive/Telemetry/` so you can access or copy them. Anyone who can
access an exported file can see its contents, including location history.

## 2. Online services and disclosures

When you use online features, your device communicates directly with the
relevant provider. Providers may receive your IP address, request time, and
the information needed to answer the request. Their own privacy policies and
retention practices apply.

| Feature | Information that may be sent |
| :--- | :--- |
| Route planning and rerouting | Start, destination, and current route coordinates; cycling profile and route options; the OpenRouteService API key you configured is sent with routing requests. |
| Place search | Search text and, for location-biased Photon searches, the approximate/current coordinates supplied by the app. Search may fall back to Nominatim or OpenRouteService geocoding. |
| Reverse geocoding | Coordinates for the map point or current position whose street/place name is requested. |
| Map display | Requests for map style and tile data covering the displayed map area. The default styles are hosted by CARTO. The map provider can infer the area being viewed and receives ordinary network metadata such as your IP address. |
| Optional obstacle check | Route or track geometry/corridor coordinates needed to query OpenStreetMap obstacle data through Overpass or Geofabrik Postpass. This feature can be turned off in Settings. |

Route progress and turn selection are processed on the device after route data
is received. GPX navigation does not request an online route, although map
tiles, place lookups, and obstacle checks still use the network when those
features are used.

## 3. Diagnostics

The current app configures HTTP diagnostic logging for network calls. Depending
on the build and Android logging configuration, request URLs and response
content may be written to the device's Android system log (Logcat). APEX GO
does not send these logs to an Apex Go-operated logging service. Avoid sharing
diagnostic logs publicly without checking them for sensitive locations,
searches, or other personal information.

## 4. Permissions

| Permission or access | Purpose |
| :--- | :--- |
| Location | Navigation, rerouting, reverse geocoding, and optional GPS in ride recordings. Background location supports an active session when the app is not visible. |
| Bluetooth / Nearby devices | Discovering and communicating with a compatible EKD01 display. |
| Internet / network state | Online routing, geocoding, map content, and obstacle checks. |
| Notifications and foreground service | Showing an ongoing navigation status and keeping an active navigation session visible to Android. |
| Wake lock | Supporting continued operation during an active navigation session while the screen is off. |

You can manage permissions in Android settings. Revoking a permission may
disable the related feature. Ride recording can be disabled in APEX GO
Settings; location access can also be revoked through Android.

## 5. Retention and deletion

The app does not send locally stored ride files or GPX tracks to an Apex
Go-operated server. You can delete files from the app's storage or the
`Download/ApexDrive/Telemetry/` folder. Clearing the app's storage or
uninstalling it removes private app data, subject to Android behavior and any
copies you exported or backed up. APEX GO cannot delete information already
received or retained by external providers; consult those providers for their
data practices.

Donations and project links open third-party websites. Any information you
provide there is handled by those providers under their respective policies.

## 6. Changes and contact

This policy may be updated when app behavior changes. For privacy questions,
please open an issue in the official APEX GO repository.