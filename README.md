# CarePoint — Hospital Management & Appointment Booking Website

A responsive Flutter Web coursework demo with a navy, royal blue, sky blue and green visual system. It uses Firebase Authentication and Cloud Firestore for accounts, appointments, doctor/department data, and support requests. Clinical records, prescriptions, billing, and sample notifications are clearly labelled demo content.

## 15 main pages
1. Overview / Home
2. Patient dashboard
3. Doctors
4. Departments
5. Book appointment
6. My appointments
7. Patient profile
8. Medical records
9. Prescriptions
10. Billing & payments
11. Doctor dashboard
12. Admin dashboard
13. Notifications
14. Help & support
15. Settings

Also includes separate Login and Registration screens.

## Technology
- Flutter Web / Dart
- Firebase Authentication (email and password)
- Cloud Firestore (users, doctors, appointments)
- Responsive navigation for desktop and smaller screens

## Setup and Firebase deployment
1. Install Flutter and verify with `flutter doctor`.
2. Open this folder in VS Code.
3. In the terminal, run:
   ```powershell
   flutter pub get
   ```
4. Install FlutterFire CLI:
   ```powershell
   dart pub global activate flutterfire_cli
   ```
5. Configure Firebase from this project folder (the existing `lib/firebase_options.dart` contains this project's current web configuration; do not overwrite it unless intentionally changing Firebase projects):
   ```powershell
   dart pub global run flutterfire_cli:flutterfire configure
   ```
   Choose your Firebase project and enable its Web app when prompted.
6. In Firebase Console, enable **Authentication > Sign-in method > Email/Password** and ensure the default Cloud Firestore database exists.
7. Deploy Firestore security rules and indexes from the project directory:
   ```powershell
   firebase deploy --only firestore:rules,firestore:indexes --project campus2-79e7e
   ```
   `firestore.indexes.json` contains the composite indexes for patient appointments (`patientId` + `createdAt`) and doctor schedules (`doctorUid` + `createdAt`). The Admin appointments query only sorts by `createdAt` and uses Firestore's automatic single-field index.
8. Assign trusted account roles by updating the corresponding `users/{uid}.role` field in the Firebase Console to `patient`, `doctor`, or `admin`. New registrations always create patient accounts; roles must never be selectable in the public registration form. For a doctor's schedule, set that doctor's Firestore `doctors/{doctorId}.userId` to the doctor's Firebase Auth UID.
9. Run:
   ```powershell
   flutter run -d chrome
   ```

## Deploying to Vercel

The project includes `vercel.json` and `scripts/vercel-build.sh`. The script uses Flutter 3.47.5, verifies the downloaded SDK checksum, builds the existing `web/index.html` / `lib/main.dart` Flutter Web app with a root base href, and Vercel serves the resulting `build/web` directory. The rewrite sends browser-side routes back to `index.html`.

In Vercel, import the repository and set:

- **Root Directory:** the directory containing `pubspec.yaml` and `vercel.json` (the repository root for this project)
- **Framework Preset:** Other
- **Build Command:** `bash scripts/vercel-build.sh`
- **Output Directory:** `build/web`
- **Install Command:** `true` (Flutter dependencies are installed by the build script)
- **Environment Variables:** none required for Firebase; `lib/firebase_options.dart` contains the existing web app configuration and must be included in the repository

After changing these settings, trigger a new production deployment from the latest commit. Do not select `web` as the root directory or publish the repository root; the deploy output must be `build/web`.

## Firestore collections used
- `users` — patient profiles, trusted role assignment, and notification preferences
- `doctors` — doctor directory entries; Admin can add/edit/delete non-seeded doctors
- `departments` — departments; Admin can add/edit/delete non-seeded departments
- `appointments` — appointment requests, patient-owned and doctor-assigned views
- `supportRequests` — signed-in user support form submissions

The Admin Dashboard's **Seed demo data** button adds missing doctors/departments using stable document IDs. Repeated runs do not duplicate seeded documents. The directory uses local sample data until Firestore records are available.

## Important academic / security notes
- This is a coursework demonstration, not a certified production hospital system. Do not use it to store or manage real patient data.
- Medical records, prescriptions, invoices, dashboard totals, and notifications are illustrative DEMO content. Payment processing and Firebase Storage profile-photo upload are intentionally not implemented.
- Promote users to `admin` only through a trusted Firebase Console/admin process. Firestore rules enforce role access and prevent users from changing their own role.
- Do not use real patient medical data in a student demo.
- Keep deployed Firestore Security Rules and indexes synchronized with `firestore.rules` and `firestore.indexes.json`. Navigation visibility is not an authorization boundary.
- Do not commit real Firebase secrets or private patient data to GitHub.
