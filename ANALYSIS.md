# 轻舟 (Qingzhou) - Repository Analysis

## Project Overview

**Qingzhou (轻舟)** is an Eclipse-based **Android native application** (circa 2012), positioned as a lightweight life-recording tool. Users can record daily activities, view a timeline, and analyze their most frequent activities via charts.

- **Package:** `com.loongsoft.qingzhou`
- **Min SDK:** API 8 (Android 2.2)
- **Target SDK:** API 15 (Android 4.0.3)
- **Build Tool:** Eclipse (non-Gradle)
- **Author:** Loong H (godghost.huang@gmail.com)
- **i18n:** Chinese and English

---

## Project Structure

```
qingzhou/
├── AndroidManifest.xml          # Application manifest
├── libs/
│   ├── achartengine-1.0.0.jar   # Chart library (line charts for frequency data)
│   └── android-support-v4.jar   # Backward compatibility support library
├── src/com/loongsoft/qingzhou/   # 20 Java source files
├── res/                          # Resources
│   ├── layout/                   # 13 layout files
│   ├── drawable/                 # Selectors and shapes
│   ├── anim/                     # Page transition animations
│   ├── menu/                     # Menu definitions
│   ├── values/                   # English strings/styles
│   ├── values-zh/                # Chinese strings
│   └── xml/                      # Preference definitions
└── proguard-project.txt          # ProGuard config (not enabled)
```

---

## Core Architecture

### 1. Data Model

| Class | Purpose |
|---|---|
| **Thing.java** | Core data object representing a record. Fields: description, quantity, created time, modified time |
| **FrequentThing.java** | Aggregate statistics object for frequency analysis (name + count + date) |
| **MetaData.java** | Global application state holder (static variables): username, password, reminder time, etc. |

### 2. Database Layer

| Class | Purpose |
|---|---|
| **QingzhouProvider.java** | Standard Android ContentProvider wrapping SQLite CRUD operations |
| **QingzhouProviderMetaData.java** | Database contract class defining table `things`, columns, and URIs |

- **Database:** `qingzhou.db` (version 1)
- **Table:** `things` (columns: `_ID`, `description`, `quantity`, `created`, `modified`)
- **Authority:** `com.loongsoft.provider.QingzhouProvider`

### 3. Business Logic Layer

| Class | Purpose |
|---|---|
| **ThingManager.java** | Singleton manager for in-memory caching, day-based grouping, CRUD, and Top-10 frequency ranking |
| **Utils.java** | Utility class: date normalization, dp-to-px conversion |
| **Test.java** | Debug utility: generates random fake data with Chinese activity descriptions |

### 4. Activity Flow

```
SplashActivity (Launch screen)
    ├── First run → WelcomeActivity (Onboarding wizard, 4-step ViewPager)
    │                  ├── Intro page
    │                  ├── Feature overview
    │                  ├── Promise/agreement
    │                  └── Settings (name + password)
    │                        └→ SplashActivity → DaysActivity
    ├── Has password → Password verification → DaysActivity
    └── No password → 700ms delay → DaysActivity (Timeline main screen)
                                ├── Tap a day → ADayActivity (Single day editor)
                                │                  └── Inline editing of description/quantity
                                │                  └── Frequent activity suggestion buttons
                                ├── Frequent button → FrequentActivity (Top 10 + AChartEngine charts)
                                └── Settings button → QingzhouPreference (Preferences)
```

### 5. Adapters (ListView)

| Adapter | Serves Activity | Features |
|---|---|---|
| **DaysAdapter** | DaysActivity | 3 view types (first/middle/last-add-button), date + pipe-separated descriptions |
| **ADayAdapter** | ADayActivity | 3 view types, inline EditText editing, delete button, focus management |
| **FrequentAdapter** | FrequentActivity | Simple list showing "activity x count" |

### 6. Settings & Background

| Class | Purpose |
|---|---|
| **QingzhouPreference.java** | PreferenceActivity managing username/password/reminder/about |
| **TimePreference.java** | Custom 24-hour time picker (DialogPreference) |
| **ResetPasswordPreference.java** | Password reset dialog with confirmation validation |
| **ReminderReciever.java** | BroadcastReceiver triggered daily by AlarmManager to send notification reminders |

---

## Third-Party Dependencies

| Library | Version | Purpose |
|---|---|---|
| **AChartEngine** | 1.0.0 | Time series line charts for frequency data |
| **android-support-v4** | - | ViewPager and backward compatibility |
| **android-switch-backport** | (external) | Switch widget backport for older Android versions |

---

## Design Highlights

1. **Clean separation of concerns** — Data model / ContentProvider / ThingManager / Activity each have clear responsibilities
2. **Complete onboarding flow** — Multi-step ViewPager wizard with dot indicators
3. **Inline editing** — ADayActivity allows editing without popup dialogs
4. **Smart suggestions** — Top 10 frequent activities displayed as quick-input buttons
5. **Daily reminders** — AlarmManager + BroadcastReceiver for timed notifications
6. **i18n support** — Complete Chinese (values-zh) and English resource files

## Potential Improvements

1. **MetaData global static state** — Could be replaced with dependency injection or ViewModel
2. **Field typo** — `mDescirption` should be `mDescription`
3. **Deprecated APIs** — Uses deprecated Notification API (pre-4.1)
4. **No database migration** — `onUpgrade` drops and recreates tables
5. **Legacy build system** — Eclipse + Ant project, could migrate to Gradle/Android Studio
6. **No unit tests** — Only `Test.java` for generating fake data, no formal test suite
7. **Plaintext password storage** — Password stored unencrypted in SharedPreferences

---

## Statistics

| Metric | Value |
|---|---|
| Java source files | 20 |
| Activities | 5 (Splash, Welcome, Days, ADay, Frequent) |
| Layout files | 13 |
| Total commits | 3 |
| Database tables | 1 (things) |
