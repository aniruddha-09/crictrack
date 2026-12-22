# CricTrack

A Flutter app prototype for tracking cricket deliveries with a phone camera.

> **This is a UI prototype.** The screens work, but the deliveries, speeds and LBW results are made-up sample data. There is no ball-tracking model and no backend yet.

## Screens

- **Login:** phone number, a one-time code (any 6 digits work in mock mode), and a role: player, coach or analyst.
- **Home:** quick stats, the latest session and highlights.
- **Record:** a camera setup guide, a recording screen, video upload and a processing screen that steps through six stages.
- **Sessions:** a list of practice and match sessions.
- **Session detail:** deliveries, pitch map, 3D trajectory, stats and outputs.
- **LBW review:** a wicket view with a verdict of out, not out or umpire's call.
- **Profile:** settings and a sample upgrade page.

## Built with

- Flutter (Dart 3.9 or newer)
- Riverpod for state
- go_router for navigation
- fl_chart and custom painters for the charts, pitch map and trajectory
- camera and image_picker for recording and upload

## Run it

`pubspec.yaml` lists an `assets/images/` folder that is not in the repository, so create it first:

```bash
git clone https://github.com/aniruddha-09/crictrack.git
cd crictrack
mkdir -p assets/images
flutter pub get
flutter run
```

## How the code is organised

```text
lib/
  app/        routes, providers and the main layout
  core/       theme and text
  data/       models, the repository interface and the mock data
  features/   one folder per part of the app
```

Screens read data through `CricketRepository`. To connect a real backend, write a new class for that interface and switch it in `lib/app/providers.dart`. The planned API calls are marked `TODO(backend)`.
