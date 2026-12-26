# QR Attendance

A Java Android application for classroom attendance. Students display a subject-specific QR code and staff scan it to record attendance in Firebase Realtime Database.

## How it works

| Source | Responsibility |
| --- | --- |
| [MainActivity.java](app/src/main/java/com/example/qrattendance/MainActivity.java) | Routes students and staff into separate flows. |
| [StudentLogin.java](app/src/main/java/com/example/qrattendance/StudentLogin.java) | Encodes roll number, name and subject into a QR bitmap with ZXing. |
| [StaffLogin.java](app/src/main/java/com/example/qrattendance/StaffLogin.java) | Opens the scanner, parses the result and writes attendance data. |
| [AllAttendance.java](app/src/main/java/com/example/qrattendance/AllAttendance.java) | Reads the `users` node for the attendance view. |
| [LeaveApplication.java](app/src/main/java/com/example/qrattendance/LeaveApplication.java) | Provides the student leave request screen. |

## Local setup

Open the repository root in Android Studio with Android SDK 34 installed. Use a device or emulator running API 24 or later.

Register `com.example.qrattendance` in an isolated Firebase project, configure Realtime Database with restricted rules and replace `app/google-services.json` locally. Use synthetic records and keep the replacement configuration out of commits.

Sync Gradle and run the `app` configuration. To build a debug APK from the root, use `./gradlew :app:assembleDebug` or `.\gradlew.bat :app:assembleDebug` on Windows.

## Walkthrough

Use two devices connected to the same test database. Display a code for a sample student on one device. On the staff device, grant camera permission, scan the code and check the corresponding entry in the attendance list.

## Data format and limits

The scanner splits fields on spaces. Start with a single-word name and subject, then check how multi-word values are parsed. A QR image contains readable student information and can be copied. Use fictitious identities for demonstrations.
