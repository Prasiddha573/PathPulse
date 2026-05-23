# Setup Guide (Ubuntu)

A complete, copy-and-paste walkthrough for bringing the Real-Time Tactical
Disaster Simulation up on a fresh Ubuntu 22.04 / 24.04 workstation.

The walkthrough has four parts:

1. Install system prerequisites
2. Run the Python Flask backend
3. Configure Firebase (one-time)
4. Run the Flutter app

Estimated total time: **30-45 minutes** the first time, **2 minutes** afterwards.

---

## 0. Project layout

```
tactical_disaster_simulation/
|-- flutter_app/         Flutter client
|   |-- lib/
|   |-- assets/data/     bundled Overpass snapshot
|   `-- pubspec.yaml
|-- python_backend/      Flask routing service
|   |-- app.py
|   |-- requirements.txt
|   |-- routing/         A*, Dijkstra, hazard reweighting, graph
|   |-- services/        Overpass loader, ambulance dispatcher
|   `-- data/            cached Overpass JSON
|-- firebase/
|   |-- firestore.rules
|   |-- firestore.indexes.json
|   |-- firebase.json
|   `-- firebase_setup_guide.md
|-- README.md
`-- SETUP.md             (this file)
```

---

## 1. System prerequisites

### 1.1 Update apt and install base tools

```bash
sudo apt update
sudo apt install -y curl git unzip xz-utils zip libglu1-mesa \
                    clang cmake ninja-build pkg-config libgtk-3-dev \
                    python3 python3-pip python3-venv
```

### 1.2 Install the Flutter SDK

```bash
# Download a stable Flutter release
cd ~
curl -L -o flutter_linux_stable.tar.xz \
  https://storage.googleapis.com/flutter_infra_release/releases/stable/linux/flutter_linux_3.24.5-stable.tar.xz
tar xf flutter_linux_stable.tar.xz
rm flutter_linux_stable.tar.xz

# Put Flutter and Dart's pub cache on PATH
echo 'export PATH="$HOME/flutter/bin:$HOME/.pub-cache/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Verify
flutter --version
flutter doctor
```

`flutter doctor` will list everything else that needs to be installed. The
most common follow-ups are:

- **Android Studio** -> download the `.tar.gz` from
  <https://developer.android.com/studio>, extract to `~/android-studio`,
  run `~/android-studio/bin/studio.sh`, accept the SDK licenses.
- **Android licenses**: `flutter doctor --android-licenses`
- **Chrome** for the web build target (optional).

### 1.3 Install Node + Firebase CLI

```bash
curl -sL https://firebase.tools | bash
firebase --version
```

### 1.4 Install the FlutterFire CLI

```bash
dart pub global activate flutterfire_cli
flutterfire --version
```

---

## 2. Run the Python Flask backend

### 2.1 Create a virtual environment

```bash
cd "/home/paribartan-timalsina/Prassiddha Code/tactical_disaster_simulation/python_backend"
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

### 2.2 Start the server

```bash
python app.py
```

Output should look like:

```
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:5000
 * Running on http://<lan-ip>:5000
```

Verify in another terminal:

```bash
curl http://localhost:5000/healthz
# -> {"edges": 19, "nodes": 20, "status": "ok"}
```

Leave this terminal open while you work on the Flutter side.

### 2.3 Optional: refresh the Overpass snapshot

The repository ships with a small offline snapshot of Kavrepalanchok roads
(`python_backend/data/kavrepalanchok.json`). To pull a fresh snapshot from
the live Overpass API:

```bash
curl -X POST http://localhost:5000/refresh_overpass
```

---

## 3. Firebase one-time setup

Follow **`firebase/firebase_setup_guide.md`** for the full version. The
condensed steps:

1. Create a Firebase project at <https://console.firebase.google.com/>.
2. Enable **Authentication -> Email/Password**.
3. Create a **Firestore database** in production mode (region `asia-south1`).
4. From the Flutter app folder, run:

   ```bash
   cd "/home/paribartan-timalsina/Prassiddha Code/tactical_disaster_simulation/flutter_app"
   flutterfire configure --project=YOUR_PROJECT_ID
   ```

   This downloads `google-services.json` into `android/app/` and rewrites
   `lib/firebase_options.dart` with the real keys.

5. Push the security rules and indexes:

   ```bash
   cd "/home/paribartan-timalsina/Prassiddha Code/tactical_disaster_simulation/firebase"
   firebase use --add YOUR_PROJECT_ID --alias default
   firebase deploy --only firestore:rules,firestore:indexes
   ```

---

## 4. Run the Flutter app

### 4.1 Bootstrap native platform folders

Because this repository tracks only the Flutter source (`lib/`, `assets/`,
`pubspec.yaml`), you need to generate the platform-specific Android/iOS
folders once:

```bash
cd "/home/paribartan-timalsina/Prassiddha Code/tactical_disaster_simulation/flutter_app"
flutter create .
```

`flutter create .` is a no-op for any file that already exists, so it will
only add the missing `android/`, `ios/`, `linux/`, `windows/`, `web/`,
`macos/` folders. Your `lib/` is left alone.

### 4.2 Install Dart dependencies

```bash
flutter pub get
```

### 4.3 Pick a device

```bash
flutter devices
```

For the Android emulator:

```bash
# Launch the AVD from Android Studio's Device Manager first, then:
flutter emulators --launch <emulator_id>
```

### 4.4 Run the app

**Android emulator** (default - backend is reachable at `10.0.2.2:5000`):

```bash
flutter run
```

**Physical Android device** (USB-debugging on, find host IP with `hostname -I`):

```bash
flutter run --dart-define=BACKEND_URL=http://192.168.x.x:5000
```

**Web build** (uses `localhost:5000`):

```bash
flutter run -d chrome --dart-define=BACKEND_URL=http://localhost:5000
```

### 4.5 First-time walkthrough inside the app

1. **Sign up** with name (e.g. "Ramesh KC"), Nepali phone (10 digits,
   starts with `97` or `98`), email, password (>= 8 chars, letters + digits).
2. You will land on the **Home** tab. The compact map card renders a
   slice of the Kavrepalanchok road graph with seeded demo hazards.
3. Tap **Report Hazard** to drop a flood / fire / landslide / danger
   marker on the larger map and write a note.
4. Switch to the **Casualty** tab to pick a casualty location, request
   the nearest ambulance, watch the dual route render (golden dotted +
   sky blue), and follow the ambulance animate to the casualty and then
   to the hospital at ~12 FPS.
5. Tap the **Facebook avatar** on the right of the bottom nav to open
   your profile and sign out.

---

## 5. Troubleshooting

| Symptom | Fix |
| ------- | --- |
| `flutter run` fails with "Android licenses not accepted" | `flutter doctor --android-licenses` then press `y` repeatedly |
| App opens but map is grey | Tile server is rate-limiting you on a flaky network; pinch out and back in to retry |
| Routes are straight lines instead of road-following | The backend is not reachable. Confirm `python app.py` is running and your `BACKEND_URL` is correct |
| `permission_handler` errors on physical device | Approve the location permission in the app's system settings |
| Firestore writes are denied | `firebase deploy --only firestore:rules` from the `firebase/` folder |
| Overpass timeouts in the backend | The bundled snapshot in `data/kavrepalanchok.json` is used automatically as a fallback; force a refresh with `curl -X POST http://localhost:5000/refresh_overpass` once Overpass is reachable again |

That's it - happy responding!
