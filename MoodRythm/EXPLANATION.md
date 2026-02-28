# MoodRhythms - Complete Project Explanation

## Table of Contents
1. [Project Overview](#project-overview)
2. [Tech Stack](#tech-stack)
3. [Project Architecture](#project-architecture)
4. [File-by-File Breakdown](#file-by-file-breakdown)
5. [App Flow (User Journey)](#app-flow-user-journey)
6. [How Weather-Based Music Works](#how-weather-based-music-works)
7. [Firebase Integration](#firebase-integration)
8. [Weather API Integration](#weather-api-integration)
9. [Music Player System](#music-player-system)
10. [Storyboard & UI Structure](#storyboard--ui-structure)

---

## Project Overview

MoodRhythms is an **iOS application** built with **Swift** and **UIKit** that recommends music playlists based on **real-time weather conditions**. The core idea is:

1. User signs up / logs in (Firebase Authentication)
2. App fetches current weather data from WeatherAPI.com
3. Based on the weather condition (Sunny, Rainy, or Other), the app curates a different playlist
4. User can browse and play songs from the recommended playlist using a built-in audio player

The app uses **Firebase** for user authentication and storing user data, **WeatherAPI** for real-time weather, and **AVFoundation** for local audio playback.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| **Swift 5.0** | Programming language |
| **UIKit** | UI framework (Storyboard-based) |
| **Firebase Auth** | User sign-up and login |
| **Firebase Firestore** | Storing user profile data (first name, last name, uid) |
| **Firebase Analytics** | App usage analytics |
| **WeatherAPI.com** | Fetching real-time weather data |
| **AVFoundation (AVAudioPlayer)** | Playing local MP3 audio files |
| **Xcode 14.2** | IDE used to build the project |
| **iOS 15.0+** | Minimum deployment target |

---

## Project Architecture

The project follows a simple **MVC (Model-View-Controller)** pattern:

```
MoodRhythms/
├── Models (Data Structs)
│   ├── WeatherData.swift        → Top-level weather response model
│   ├── LocationData.swift       → Location info (region, country)
│   ├── CurrentData.swift        → Current weather (temp, wind, humidity, condition)
│   └── Condition.swift          → Weather condition (text description + icon URL)
│
├── Views (Storyboard)
│   ├── Main.storyboard          → All UI screens designed visually
│   └── LaunchScreen.storyboard  → App launch/splash screen
│
├── Controllers (ViewControllers)
│   ├── ViewController.swift          → Landing/Welcome screen (Sign Up & Login buttons)
│   ├── SignUpViewController.swift    → User registration screen
│   ├── LogInViewController.swift     → User login screen
│   ├── WeatherViewController.swift   → Weather display + "Suggest Songs" button
│   ├── HomeViewController.swift      → Song list (playlist) based on weather
│   └── PlayerViewController.swift    → Music player with play/pause/next/back/volume
│
├── Helpers
│   ├── Storyboard.swift         → Constants for storyboard identifiers
│   └── Utilities.swift          → UI styling helpers + password validation
│
├── Resources
│   ├── GoogleService-Info.plist → Firebase configuration file
│   ├── Info.plist               → App configuration
│   ├── Assets.xcassets/         → Images (album covers, backgrounds, logos)
│   └── song1.mp3 - song12.mp3  → Local MP3 audio files
│
├── AppDelegate.swift            → App lifecycle + Firebase initialization
└── SceneDelegate.swift          → Scene lifecycle management
```

---

## File-by-File Breakdown

### 1. `AppDelegate.swift`
- Entry point of the app (marked with `@main`).
- Calls `FirebaseApp.configure()` in `didFinishLaunchingWithOptions` to initialize Firebase SDK.
- Manages UISceneSession lifecycle.

### 2. `SceneDelegate.swift`
- Manages the UIWindow and UIWindowScene.
- Handles scene lifecycle events (foreground, background, disconnect, etc.).
- The storyboard auto-initializes the window and attaches it to the scene.

### 3. `ViewController.swift` (Welcome/Landing Screen)
- **First screen** the user sees when the app opens.
- Contains two buttons: **Sign Up** and **Login**.
- Uses `Utilities` class to style the buttons (filled style for Sign Up, hollow/outline for Login).
- Navigation to SignUp or Login screens is handled via **Storyboard segues** (defined in Main.storyboard).

### 4. `SignUpViewController.swift` (Registration)
- Fields: First Name, Last Name, Email, Password.
- **Validation**: Checks all fields are filled; password must be 8+ characters with a special character and digit.
- **Firebase Auth**: Calls `Auth.auth().createUser(withEmail:password:)` to register the user.
- **Firestore**: On success, saves `{firstname, lastname, uid}` to Firestore `"users"` collection.
- On success, navigates to `WeatherViewController` (replaces root view controller).
- Back button returns to the landing `ViewController`.

### 5. `LogInViewController.swift` (Login)
- Fields: Email, Password.
- **Firebase Auth**: Calls `Auth.auth().signIn(withEmail:password:)`.
- On success, navigates to `WeatherViewController`.
- On failure, shows error message in the `errorLabel`.
- Back button returns to the landing `ViewController`.

### 6. `WeatherViewController.swift` (Weather Display)
- **Core screen** after login/signup.
- Calls `WeatherAPI.com` REST API using `URLSession.shared.dataTask`.
- **API URL**: `https://api.weatherapi.com/v1/current.json?key=<API_KEY>&q=bangladesh&aqi=no`
- Decodes JSON response into `WeatherData` struct using `JSONDecoder`.
- Displays: region, country, temperature (°C), wind speed (km/h), humidity, condition text, condition icon, and last updated time.
- **"Refresh" button**: Re-fetches weather data.
- **"Suggest Songs" button**: Passes the `fullWeatherData` object to `HomeViewController` and navigates there.

### 7. `HomeViewController.swift` (Playlist / Song List)
- Receives `WeatherData` from `WeatherViewController`.
- **Weather-to-Playlist Logic**:
  - `"Sunny"` → `configureSongs1()` — 8 upbeat/pop songs (Billie Eilish, Guns N Roses, Maroon 5, etc.)
  - `"Rainy"` → `configureSongs2()` — 9 calm/ambient songs (Fix You, City Lights, Moonlight, etc.)
  - **Anything else** → `configureSongs3()` — 11 mixed/alternative songs (Golden, Silent, Ethereal, etc.)
- Uses a `UITableView` to display the list of songs.
- Each cell shows: song name, album name, and album cover image.
- Tapping a song opens `PlayerViewController` with the full playlist and the selected position.
- **Logout button**: Signs out via `Auth.auth().signOut()` and returns to landing screen.
- Defines the `Song` struct: `{name, albumName, artistName, imageName, trackName}`.

### 8. `PlayerViewController.swift` (Music Player)
- Receives `songs` array and `position` (index of selected song).
- Uses **AVAudioPlayer** to play local MP3 files from the app bundle.
- **UI elements** (built programmatically, not from storyboard):
  - Album cover image (large, at top)
  - Song name, album name, artist name labels
  - Play/Pause button (toggles icon and animates album cover size)
  - Next/Back buttons (advances or goes back in playlist)
  - Volume slider (adjusts `player.volume`)
- When navigating next/back: stops current playback, removes all subviews, re-configures with new song.
- On view disappear: stops playback to prevent background audio.

### 9. `WeatherData.swift` (Model)
- Top-level `Codable` struct with two properties:
  - `location: LocationData`
  - `current: CurrentData`

### 10. `LocationData.swift` (Model)
- `Codable` struct with: `region: String`, `country: String`

### 11. `CurrentData.swift` (Model)
- `Codable` struct with: `last_updated: String`, `temp_c: Float`, `wind_kph: Float`, `humidity: Int`, `condition: Condition`

### 12. `Condition.swift` (Model)
- `Codable` struct with: `text: String` (e.g. "Sunny"), `icon: String` (URL path to weather icon)

### 13. `Helpers/Storyboard.swift` (Constants)
- Defines storyboard identifiers used for navigation:
  - `homeViewController = "HomeVC"`
  - `ViewController = "VC"`
  - `weatherViewController = "WeatherVC"`

### 14. `Helpers/Utilities.swift` (UI Helpers)
- `styleTextField()`: Adds bottom-line border to text fields (dark purple color).
- `styleFilledButton()`: Rounded filled button (dark purple background, white text).
- `styleHollowButton()`: Rounded hollow/outline button (black border).
- `isPasswordValid()`: Regex-based password validation — requires 8+ chars, a lowercase letter, and a special character.

### 15. `GoogleService-Info.plist`
- Firebase configuration file containing:
  - `API_KEY`, `GCM_SENDER_ID`, `BUNDLE_ID`, `PROJECT_ID`, `STORAGE_BUCKET`, `GOOGLE_APP_ID`
  - This connects the app to a specific Firebase project.
  - **Must be replaced with your own Firebase project's config.**

### 16. `Assets.xcassets/`
- Contains all image assets: album covers (`cover1` through `cover13`), background images (`bg`, `bimage`, `Bimg2`), logo, weather icon, and back-arrow icon.

### 17. Audio Files (`song1.mp3` - `song12.mp3`)
- Local MP3 files bundled with the app.
- Referenced by `trackName` property in the `Song` struct.
- Played via `AVAudioPlayer` using `Bundle.main.path(forResource:ofType:)`.

---

## App Flow (User Journey)

```
┌──────────────────┐
│  App Launch       │
│  (AppDelegate     │
│   configures      │
│   Firebase)       │
└────────┬─────────┘
         ▼
┌──────────────────┐
│  ViewController   │  ← Landing Screen
│  [Sign Up]        │
│  [Log In]         │
└──┬──────────┬────┘
   │          │
   ▼          ▼
┌────────┐  ┌────────┐
│ SignUp │  │ LogIn  │
│ Screen │  │ Screen │
│        │  │        │
│Firebase│  │Firebase│
│Auth    │  │Auth    │
│+Store  │  │        │
└───┬────┘  └───┬────┘
    │           │
    ▼           ▼
┌──────────────────┐
│ WeatherView      │  ← Fetches weather from API
│ Controller       │
│                  │
│ Shows: temp,     │
│ humidity, wind,  │
│ condition, icon  │
│                  │
│ [Refresh]        │
│ [Suggest Songs]  │
└────────┬─────────┘
         │ (passes WeatherData)
         ▼
┌──────────────────┐
│ HomeView         │  ← Playlist based on weather
│ Controller       │
│                  │
│ UITableView of   │
│ songs            │
│                  │
│ [Weather] [Logout]│
└────────┬─────────┘
         │ (tap a song)
         ▼
┌──────────────────┐
│ PlayerView       │  ← Audio Player
│ Controller       │
│                  │
│ Album art        │
│ Song/Album/Artist│
│ ◄◄  ▶/❚❚  ►►    │
│ ──●────── volume │
└──────────────────┘
```

---

## How Weather-Based Music Works

The app has a simple weather-to-mood mapping:

| Weather Condition | Mood/Vibe | Playlist Type |
|---|---|---|
| **"Sunny"** | Upbeat, energetic | Pop, rock classics (Billie Eilish, Maroon 5, Taylor Swift, etc.) |
| **"Rainy"** | Calm, reflective | Ambient, mellow (Fix You, Moonlight, Echo, etc.) |
| **Anything else** (cloudy, foggy, etc.) | Mixed, exploratory | Eclectic mix (Golden, Journey, Serenity, etc.) |

The matching is done via a simple string comparison in `HomeViewController.viewDidLoad()`:
- Checks `receivedWeatherData.current.condition.text`
- Calls `configureSongs1()`, `configureSongs2()`, or `configureSongs3()` accordingly
- Each function populates the `songs` array with hardcoded `Song` structs

**Note**: The songs are hardcoded and play from local MP3 files — there is no streaming or external music API.

---

## Firebase Integration

### What Firebase is used for:
1. **Firebase Authentication** — Email/password sign-up and login
2. **Firebase Firestore** — Stores user profile data (`firstname`, `lastname`, `uid`) in a `"users"` collection
3. **Firebase Analytics** — Imported but analytics/ads are disabled in the config

### How it connects:
- `AppDelegate.swift` calls `FirebaseApp.configure()` which reads `GoogleService-Info.plist`
- The plist contains project-specific keys (API_KEY, PROJECT_ID, GOOGLE_APP_ID, etc.)
- `SignUpViewController` uses `Auth.auth().createUser()` + `Firestore.firestore().collection("users").addDocument()`
- `LogInViewController` uses `Auth.auth().signIn()`
- `HomeViewController` uses `Auth.auth().signOut()` for logout

---

## Weather API Integration

- **Service**: [WeatherAPI.com](https://www.weatherapi.com/)
- **Endpoint**: `https://api.weatherapi.com/v1/current.json`
- **Parameters**: `key` (API key), `q` (location query — currently hardcoded to "bangladesh"), `aqi` (air quality — set to "no")
- **Response** is decoded into nested Swift structs:
  ```
  WeatherData
  ├── location: LocationData {region, country}
  └── current: CurrentData {last_updated, temp_c, wind_kph, humidity, condition}
                                                                    └── Condition {text, icon}
  ```
- The weather condition icon is loaded from a URL (`https:<icon_path>`) and displayed as a UIImage.

---

## Music Player System

- Uses `AVAudioPlayer` from the `AVFoundation` framework.
- Songs are MP3 files bundled inside the app (song1.mp3 through song12.mp3).
- The player is configured in `PlayerViewController.configure()`:
  1. Gets the file path from the bundle using `Bundle.main.path(forResource:ofType:)`
  2. Creates an `AVAudioPlayer` instance with the file URL
  3. Sets default volume to 0.5 and starts playback
- **Controls**:
  - **Play/Pause**: Toggles playback, swaps button icon, animates album cover (shrink on pause, expand on play)
  - **Next**: Increments position, stops current, re-configures with next song
  - **Back**: Decrements position, stops current, re-configures with previous song
  - **Volume Slider**: Adjusts `player.volume` (0.0 to 1.0)

---

## Storyboard & UI Structure

The app uses **Main.storyboard** for all screen layouts. Each screen has a **Storyboard ID** used for programmatic navigation:

| Screen | Storyboard ID | Class |
|---|---|---|
| Landing/Welcome | `"VC"` | `ViewController` |
| Sign Up | (via segue) | `SignUpViewController` |
| Log In | (via segue) | `LogInViewController` |
| Weather Display | `"WeatherVC"` | `WeatherViewController` |
| Song List/Home | `"HomeVC"` | `HomeViewController` |
| Music Player | `"player"` | `PlayerViewController` |

Navigation is done by replacing `view.window?.rootViewController` (not using UINavigationController push/pop), which means:
- There is no back navigation stack
- Each screen transition replaces the entire root view controller
- The player screen is the exception — it's presented modally via `present(vc, animated: true)`
