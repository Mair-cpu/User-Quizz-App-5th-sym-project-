# User Quizz App - 5th Semester Project

A modern Android quiz application built with Material Design that provides an interactive quiz experience with a navigation drawer and sharing capabilities.

## Features

### Core Functionality
- **Splash Screen**: Beautiful animated splash screen with a 2-second delay that transitions to the main app
- **Navigation Drawer**: Intuitive side navigation menu for quick access to app features
- **Material Design UI**: Modern Material Design 3 components for a polished user interface

### User Interactions
- **Share App**: Share the app with friends through various messaging platforms with a pre-formatted message
- **Rate App**: Direct link to Google Play Store for users to rate and review the application
- **Privacy Policy**: Access to app privacy policy (configurable link)

### Technical Features
- **Status Bar Customization**: Dynamic status bar color that matches app theme (Navy Blue)
- **Edge-to-Edge Display**: Supports full-screen experience on modern Android devices
- **Android 5.0+ Support**: Compatible with Android API 24 (Android 5.0) and above, targeting Android 15 (API 36)

## Project Structure

```
app/
├── src/
│   └── main/
│       ├── java/com/example/quizz/
│       │   ├── MainActivity.java          # Main activity with navigation drawer
│       │   └── SplashScreenActivity.java  # Splash screen with animated entry
│       ├── res/                           # Resources (layouts, strings, colors, drawables)
│       └── AndroidManifest.xml
├── build.gradle.kts                       # App-level dependencies and configuration
└── proguard-rules.pro                     # ProGuard configuration for release builds
```

## Technology Stack

- **Language**: Java
- **Build System**: Gradle with Kotlin DSL
- **Min SDK**: API 24 (Android 5.0)
- **Target SDK**: API 36 (Android 15)
- **UI Framework**: AndroidX with Material Design

## Dependencies

- AndroidX AppCompat
- Google Material Design Components
- AndroidX ConstraintLayout
- AndroidX Activity Components
- Unit testing with JUnit
- Instrumented testing with Espresso

## Getting Started

### Prerequisites
- Android Studio Ladybug or newer
- Java 11 or higher
- Android SDK API 36

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Mair-cpu/User-Quizz-App-5th-sym-project-.git
```

2. Open the project in Android Studio

3. Build and run on emulator or physical device:
```bash
./gradlew build
./gradlew installDebug
```

## Building for Release

To create a release build:
```bash
./gradlew assembleRelease
```

## License

This project is open source and available under the MIT License.

## Author

Created as a 5th Semester academic project.

---

**Note**: The Privacy Policy link in the navigation menu should be updated with your actual privacy policy URL in the `MainActivity.java` file.
