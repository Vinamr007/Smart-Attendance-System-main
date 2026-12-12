# Smart Attendance System

An Android attendance application for hostels that supports student registration, location-based attendance, face-assisted verification, leave requests, notifications, and Excel reports.

## Features

- Student and warden login
- Student registration with camera or gallery photos
- ML Kit face detection
- CameraX face-presence verification
- Attendance restricted to the warden-configured location
- Present and absent student views
- Student leave requests
- Firebase notifications and real-time updates
- Daily, weekly, and monthly attendance reports
- Excel report generation and synchronization

## Tech Stack

- Java
- Android SDK
- Android Gradle Plugin 8.12.3
- Gradle 8.13
- Firebase Realtime Database, Storage, Authentication, and Messaging
- Google Play Services Location
- ML Kit Face Detection
- CameraX
- TensorFlow Lite
- Apache POI

## Requirements

- Android Studio with Android SDK 36
- JDK 17
- An Android device or emulator running Android 8.0 (API 26) or newer
- A Firebase project
- Camera and location access on the device

## Firebase Setup

1. Create a Firebase project or open an existing project.
2. Add an Android app with the package name `com.example.hostel`.
3. Download `google-services.json`.
4. Place it at `app/google-services.json`, replacing the existing project configuration.
5. Enable these Firebase Realtime Database paths:
   - `Students`
   - `Attendance`
   - `WardenLocation`
   - `HostelLocation`
   - `LeaveRequests`
   - `Notifications`
   - `login_logs`
   - `AttendanceTime`
6. Enable Firebase Storage and create permissions that allow the app to upload to `student_faces/`.
7. If notifications are required, configure Firebase Cloud Messaging and add an appropriate device/server setup.
8. Update Firebase Realtime Database URLs hardcoded in the source and rules for your own project.

Use development-only permissive Firebase rules while testing. For a production deployment, replace them with authenticated, role-based rules that restrict student and warden operations.

## Build and Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Vinamr007/Smart-Attendance-System-main.git
   cd Smart-Attendance-System-main
   ```
2. Open the project in Android Studio.
3. Let Gradle synchronize and install the required SDK components.
4. Connect a physical device or start an emulator.
5. Run the `app` configuration.

You can also build an APK from the terminal:

```bash
./gradlew assembleDebug
```

The debug APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

Run local unit tests with:

```bash
./gradlew test
```

## Permissions

The app requests:

- Camera
- Fine and coarse location
- Notification permission on Android 13 and newer
- Storage access for reading or writing Excel reports

Camera and location permissions are required for the attendance workflow.

## Application Flow

1. A student registers with a name, ID, password, phone number, email, and a clear photo containing one face.
2. ML Kit validates that the uploaded image contains a detectable face.
3. The student signs in with the ID and password.
4. The app verifies that the device is within 100 meters of the warden-configured location.
5. The CameraX screen verifies the live presence of a face.
6. The attendance record is saved in Firebase Realtime Database.
7. Warden and student screens read attendance, leave requests, notifications, and reports.

The current face-authentication flow validates face presence. It does not compare a live face against the registered student's photo.

## Database Overview

```text
Students/
  <studentId>/
    name
    email
    studentId
    password
    phone
    imageUrl

Attendance/
  <studentId>/
    <recordId>/
      date
      status
      studentId
      studentName
      timestamp

WardenLocation/
  latitude
  longitude

LeaveRequests/
  <requestId>/
    fromDate
    toDate
    reason
    status
    studentId
    studentName

Notifications/
  <notificationId>/
    title
    message
    studentId
    timestamp
```

Firebase Storage stores registered student photos under `student_faces/<studentId>.jpg`.

## Security Notes

- The warden credentials are currently hardcoded in `login.java`. Replace them with Firebase Authentication or server-managed credentials before production use.
- Student passwords are currently stored as plain text in Realtime Database. Use Firebase Authentication or password hashing through a secure backend.
- The bundled `google-services.json` identifies a specific Firebase project. Replace it before deploying a separate instance.
- Configure Firebase Storage and Realtime Database rules carefully; do not use public write access in production.

## Project Structure

```text
app/src/main/java/com/example/hostel/  Android activities and helpers
app/src/main/res/layout/              Android XML layouts
app/src/main/res/drawable/            Drawables and backgrounds
app/src/main/assets/facenet.tflite    TensorFlow Lite model asset
app/google-services.json              Firebase Android configuration
```
