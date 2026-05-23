# Real-Time Tactical Disaster Simulation

A two-tier application that simulates emergency response across the
**Kavrepalanchok district** of Nepal. It pulls live road, hospital and
forest data from OpenStreetMap, plots dual-algorithm routes (A* primary
and Dijkstra secondary) with hazard-aware reweighting, lets responders
report obstacles and casualties from a Flutter mobile client, and
animates ambulance dispatch in real time on top of an OSM raster map.

This repository contains:

```
tactical_disaster_simulation/
|
|-- flutter_app/         Flutter (3.22+) client - UI, map, Firebase, auth
|-- python_backend/      Flask routing engine - A*, Dijkstra, hazards
|-- firebase/            Firestore rules, indexes and setup guide
|
|-- README.md            this file
`-- SETUP.md             step-by-step Ubuntu setup + run instructions
```

Read **`SETUP.md`** to bring the project up locally on Ubuntu, and
**`firebase/firebase_setup_guide.md`** for the Firebase project creation
steps.

---

## Architecture in one picture

```
+--------------------------------------+
|              Flutter app             |   GetX state mgmt
|  +-------------+   +--------------+  |   flutter_map + latlong2
|  | Home tab    |   | Casualty tab |  |   geolocator GPS
|  | (map card)  |   | (75% map)    |  |
|  +-------------+   +--------------+  |
|        |                  |          |
|        |  http POST /route|          |
|        v                  v          |
|     Routing service (Dart)           |
+------------|-------------------------+
             |  REST (JSON)
             v
+--------------------------------------+
|         Python Flask backend         |   A* + Dijkstra
|  +-----------+  +-----------------+  |   Hazard reweighting (inf)
|  |  /route   |  | /nearest_ambul. |  |   Overpass cache
|  +-----------+  +-----------------+  |
|  +-----------+  +-----------------+  |
|  | /reeval.  |  |    /healthz     |  |
|  +-----------+  +-----------------+  |
+------------|-------------------------+
             |   Overpass POST (bbox)
             v
+--------------------------------------+
|         OpenStreetMap Overpass       |
+--------------------------------------+

           Firebase  <----- Auth & realtime sync ----->  Flutter
            users / hazards / casualties / ambulances / routes
```

---

## What's implemented (mapped to blueprint sections)

| Section | Feature | Where |
| ------- | ------- | ----- |
| 2 | Tech stack: Flutter + flutter_map + Firebase + Flask + Overpass | both apps |
| 3 | District-scoped data model (bbox 27.45..27.95, 85.40..85.95) | `flutter_app/lib/config/app_config.dart`, `python_backend/services/overpass_loader.py` |
| 4 | REST endpoints `/route`, `/nearest_ambulance`, `/reevaluate`, `/healthz`, `/refresh_overpass` | `python_backend/app.py` |
| 5 | A* with `f(n) = g(n) + h(n)` Haversine heuristic | `python_backend/routing/astar.py` |
| 5 | Dijkstra secondary planner | `python_backend/routing/dijkstra.py` |
| 5 | Hazard reweighting: flood/fire -> infinity; landslide x3; danger zone x2 | `python_backend/routing/hazard.py` |
| 6 | Dual-path demo: golden dotted primary + sky-blue continuous secondary | `flutter_app/lib/widgets/map_widget.dart` |
| 7 | Three-tab nav with Facebook-style avatar (no label on profile tab) | `flutter_app/lib/screens/main/main_screen.dart`, `lib/widgets/facebook_avatar.dart` |
| 8 | Hazard reporting workflow with chip picker + map pin + note | `flutter_app/lib/screens/home/report_dialog.dart` |
| 9 | Casualty workflow: 75% map, dispatch + 12 FPS animation, hospital release | `flutter_app/lib/screens/casualty/casualty_screen.dart` |
| 10 | Dynamic forest emoji -> fire/water symbol when hazard nearby | `flutter_app/lib/widgets/map_widget.dart` |
| 11 | Ambulance dispatch with lock/release + Haversine fallback | `python_backend/services/ambulance_dispatcher.py`, `flutter_app/lib/screens/casualty/casualty_screen.dart` |
| 12 | Firestore collections: `users`, `hazards`, `casualties`, `ambulances`, `routes` | `firebase/firestore.rules`, `flutter_app/lib/services/firestore_service.dart` |
| 13 | Demo seeding for Kavrepalanchok (4 ambulances + 4 hazards) | `flutter_app/lib/services/demo_data_service.dart` |

---

## Tech stack

**Client**

- Flutter 3.22+, Dart 3.4+
- `flutter_map ^8.2.2`, `latlong2`
- `firebase_core 4.4.0`, `firebase_auth 6.1.2`, `cloud_firestore 6.1.0`
- `get ^4.7.3` (GetX state management)
- `geolocator ^14.0.2` for GPS
- `fluttertoast`, `uuid`, `permission_handler`

**Backend**

- Python 3.10+
- Flask 3.0.3, flask-cors 4.0.1
- `requests` for Overpass

**External services**

- OpenStreetMap Overpass API (district query)
- OSM tile servers (rendered by `flutter_map`)
- Firebase (Authentication + Firestore)

---

## Running quickly

```bash
# Terminal 1 - backend
cd python_backend
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python app.py                  # listens on 0.0.0.0:5000

# Terminal 2 - Flutter (after firebase setup, see SETUP.md)
cd flutter_app
flutter pub get
flutter run                    # Android emulator default backend
                               # http://10.0.2.2:5000 maps to host's :5000
```

Full instructions are in **SETUP.md**.

---

## Files of note

- `flutter_app/lib/main.dart` - entry point, Firebase init, GetX bindings.
- `flutter_app/lib/widgets/map_widget.dart` - shared map with dual-path
  rendering and forest -> fire / water emoji switching.
- `flutter_app/lib/services/routing_service.dart` - HTTP client for the
  Flask routing endpoints (with offline fallback to a straight line).
- `python_backend/routing/astar.py` - canonical A* with binary heap.
- `python_backend/routing/hazard.py` - influence radius and infinity
  penalty per hazard type.
- `firebase/firestore.rules` - per-collection access control.

Happy responding!
