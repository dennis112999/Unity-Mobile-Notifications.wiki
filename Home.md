# NotificationManager Wiki

Welcome to the **NotificationManager Wiki**! This cross-platform notification manager for Unity simplifies scheduling and managing local notifications on both Android and iOS. This guide provides instructions for installation, setup, usage, and advanced configurations.

- **[Installation](#installation)**
- **[Usage](#usage)**
- **[Platform-Specific Notes](#platform-specific-notes)**

---

## Installation

### Step 1: Download the Repository

Clone or download this repository to get the latest version of `NotificationManager`.

### Step 2: Add Scripts to Unity Project

Copy the main `NotificationManager` script and platform-specific handler scripts (`AndroidNotificationHandle.cs` and `iOSNotificationHandle.cs`) into your Unity project’s `Scripts` folder.

### Step 3: Attach to a GameObject

In the Unity Editor, create an empty GameObject in your starting scene (for example, name it **NotificationManager**) and attach the `NotificationManager` script to it. This setup ensures notifications are accessible throughout your project.

---

## Usage

### Initializing the Notification Manager

In your main script, initialize the `NotificationManager` by calling `NotificationManager.Instance.Initialize()` in the `Start()` method of your main GameObject:

```csharp
void Start()
{
    NotificationManager.Instance.Initialize();
}
```

### Scheduling a Notification

To schedule a notification, use the AddScheduledNotification method. For example, to schedule a notification after 10 minutes:

```csharp
NotificationManager.Instance.AddScheduledNotification(
    "Reminder",
    "Don't forget to check the app!",
    1,       // Badge count
    600,     // Delay in seconds (10 minutes)
    1001     // Notification ID
);
```

### Clearing Notifications

To clear all scheduled and delivered notifications, call:

```csharp
NotificationManager.Instance.AllClearNotification();
```

---

## Platform-Specific Notes

### Android
* **Permissions**: Ensure the android.permission.POST_NOTIFICATIONS permission is granted.
* **Icon Settings**: Customize Android notification icons in `AndroidNotificationHandle.cs`. By default, the small icon is `notify_col`.

### iOS
* Badge Count: iOS automatically resets the app icon badge when the app is opened. You can manually set the badge count to zero by calling `iOSNotificationCenter.ApplicationBadge = 0` if needed.
* Foreground Display: Notifications won’t display in the foreground by default. To enable this, adjust the `ShowInForeground` property in `iOSNotificationHandle`.
