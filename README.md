# StudyPilot - T5: Offline-First Storage, Notifications and Background Sync

**Internship:** Megsyra Solutions - App Development (26T-M2-AD)
**Task:** T5 - Implement offline-first storage, notifications and background data synchronization
**Output:** Resilient mobile experience
**Project:** P03 - AI-Powered Student Productivity App

## Overview

T5 makes StudyPilot keep working without a connection. Tasks are saved on the device, changes made offline are queued and sent when the connection returns, and reminders warn the user before a task is due.

## Features

### Offline-first storage
- Tasks are saved on the device after every change (`LocalStore`, using `shared_preferences`) and restored when the app starts
- The server task list is cached, so it still opens without a connection

### Background synchronization
- Every create, update and delete is added to a **sync queue** that is also saved on the device
- A background timer tries to send the queue every 20 seconds and retries automatically after a failure
- A status pill shows **Syncing**, **N changes waiting**, **Offline** or **All changes synced**
- **Work offline (demo)** switch on the Profile screen to demonstrate offline behaviour, plus a **Sync now** button

### Notifications and reminders
- The app checks the task list every 30 seconds and whenever a task changes
- A banner appears when a task is **due soon** (15, 30 or 60 minutes before, selectable) or **overdue**
- Notification centre (bell icon with an unread badge) lists all reminders and opens the related task
- Reminders can be switched on or off; **Send test reminder** button for demos

## How it works

```
User action -> TaskController -> saved on device (LocalStore)
                              -> SyncService queue -> API (when online)
TaskController changes / timer -> NotificationService -> banner + bell
```

## Limitations (honest notes)

- Reminders are in-app notifications and background sync runs while the app is open. System push notifications and OS-level background tasks (for example WorkManager) need native Android setup and are not part of this task.
- The sync target is the public JSONPlaceholder demo API, which accepts requests but does not store them.
- Login accounts from T2 are still in memory only.

## Project structure (new in T5)

```
lib/
  core/
    services/local_store.dart
    services/sync_service.dart
    services/notification_service.dart
    widgets/sync_status_chip.dart, notification_bell.dart
  features/
    notifications/notifications_screen.dart
    profile/settings_card.dart
```

## How to run

```bash
flutter pub get
flutter run
```

Uses the `shared_preferences` package (listed in `pubspec.yaml`).

## Screenshots

Add your screenshots to a `screenshots/` folder (offline status pill, queued changes, synced status, reminder banner, notification list, settings card).

## What comes next

- T6: AI feature, testing and release build

## Author

Add your name and college here.

## AI assistance

This project was built with AI assistance (Claude by Anthropic), as permitted by the internship guidelines. I ran, tested and customised the code myself.
