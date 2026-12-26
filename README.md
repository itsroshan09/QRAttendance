# QR Attendance

A Java Android application for classroom attendance. Students display a subject-specific QR code and staff scan it to record attendance in Firebase Realtime Database.

**Java · Android SDK 34 · Gradle 8.4 · Firebase Realtime Database**

## Why I built this

A classroom scan should answer three questions. Who attended, which subject was being taught and whether the student has already been counted. I built two Android flows to see how far I could get using a QR payload, a camera and one shared database. The most interesting part is deciding what counts as the same attendance event.

## How it works

| Source | Responsibility |
| --- | --- |
| [MainActivity.java](app/src/main/java/com/example/qrattendance/MainActivity.java) | Routes students and staff into separate flows. |
| [StudentLogin.java](app/src/main/java/com/example/qrattendance/StudentLogin.java) | Encodes roll number, name and subject into a QR bitmap with ZXing. |
| [StaffLogin.java](app/src/main/java/com/example/qrattendance/StaffLogin.java) | Opens the scanner, parses the result and writes attendance data. |
| [AllAttendance.java](app/src/main/java/com/example/qrattendance/AllAttendance.java) | Reads the `users` node for the attendance view. |
| [LeaveApplication.java](app/src/main/java/com/example/qrattendance/LeaveApplication.java) | Provides the student leave request screen. |

## Design decisions and trade-offs

The student screen joins roll number, name and subject with spaces. The staff screen splits that string, takes its first three fields, adds a date and time and saves a string under a generated Firebase key. ZXing handles the visual encoding and decoding. The application owns the meaning of the fields.

Before a write, the scanner reads existing records and compares roll number and subject. The date is saved but excluded from that comparison. A later class for the same subject can therefore be treated as a duplicate. Two scanners could also read the same old state before either writes.

## Data layout

| Path | Purpose |
| --- | --- |
| `teachers` | Staff verification records |
| `users/{pushId}` | Attendance string containing roll, name, subject, date and time |
| `applications/{pushId}` | Leave request with roll number, name, date, subject and reason |

The leave form writes a separate record. A leave request and a successful attendance scan represent different events.

## Local setup

### 1. Get the source

```sh
git clone https://github.com/itsroshan09/QRAttendance.git
cd QRAttendance
```

### 2. Configure Android Studio

Open the cloned folder containing `settings.gradle.kts`. Install Android SDK Platform 34 in SDK Manager, select JDK 17 as the Gradle JDK and use the included Gradle 8.4 wrapper. Use a device or emulator running Android 7.0 (API 24) or later.

### 3. Connect a development database

Register `com.example.qrattendance` in an isolated Firebase project, configure Realtime Database with restricted rules and replace `app/google-services.json` locally. Use synthetic records and keep the replacement configuration out of commits. Create the database before downloading the configuration so it points at the intended instance. If access is denied, check which identity the client presents and test against a restricted development instance. Keep production rules closed.

Register test staff through the teacher flow using a development identity. [Staff verification](app/src/main/java/com/example/qrattendance/Staffverify.java) reads `teachers`. Use a second device for the student display. Camera permission is needed on the scanning device.

### 4. Build and launch

Sync the project and select the `app` run configuration. To check compilation independently from a connected device, run the following from the root.

```powershell
.\gradlew.bat :app:assembleDebug
```

On macOS or Linux use `sh gradlew :app:assembleDebug`. Look in `app/build/outputs/apk/debug/` for the debug artifact. Launch the app from Android Studio to exercise the screens.

## Walkthrough

Use two devices connected to the same test database. Display a code for a sample student on one device. On the staff device, grant camera permission, scan the code and check the corresponding entry in the attendance list.

## What to verify

These are manual checks for a local build.

| Scenario | What to inspect |
| --- | --- |
| First scan of `42 Asha DAA` | Inspect `users` for one new child with the three fields followed by date and time. |
| Repeat the same scan | The duplicate check should find the existing roll and subject. |
| Change the subject to `ML` | The roll number is the same but the subject changes, so this should count separately. |
| Enter a multi-word name | Inspect which token becomes the subject. The current split loses field boundaries. |

## What I would improve next

Use a structured payload and a server-validated class session ID. Store one attendance entry per session and student with an atomic conditional write. This would separate repeat scans in one class from genuine attendance on another day.

## Data format and limits

The scanner splits fields on spaces. Start with a single-word name and subject, then check how multi-word values are parsed. A QR image contains readable student information and can be copied. Use fictitious identities for demonstrations.
