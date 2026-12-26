# MyRecipeApp (Jetpack Compose)

[![Kotlin](https://img.shields.io/badge/Kotlin-2.0.21-7F52FF?logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Android](https://img.shields.io/badge/Android-API%2024%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com/)

An Android recipe browsing application built with **Jetpack Compose**, **MVVM**, **Retrofit**, and **Coil 3** that fetches recipe categories from **TheMealDB API** and displays them in a responsive grid.

## Screenshot

<p align="center">
  <img src="https://github.com/user-attachments/assets/6855111d-371e-439c-9bd0-af9a4f974b4f" width="300" alt="MyRecipeApp Categories Grid Screenshot" />
</p>

## Key Features

- **Jetpack Compose & Material 3 UI:** Declarative grid layout built with `LazyVerticalGrid`.
- **MVVM Architecture:** Clean separation between `RecipeScreen` UI, `MainViewModel` state management, and `ApiService` networking.
- **Retrofit + Coroutines:** Asynchronous REST requests to TheMealDB (`GET https://www.themealdb.com/api/json/v1/1/categories.php`) with Gson deserialization.
- **Coil 3 Image Loading:** Asynchronous category thumbnail loading via `coil-compose` and `coil-network-okhttp`.
- **Loading & Error States:** Graceful handling of in-flight requests and network errors.

## Tech Stack & Architecture

```text
Compose UI (RecipeScreen) -> MainViewModel -> Retrofit (ApiService) -> TheMealDB API
```

- **Language:** Kotlin (`2.0.21`), JVM Target 11
- **UI Framework:** Jetpack Compose (BOM `2024.09.00`), Material 3
- **Networking:** Retrofit (`2.11.0`), Gson Converter (`2.11.0`), Kotlin Coroutines
- **Image Loading:** Coil 3 (`3.0.4`) with OkHttp network fetcher
- **SDK:** `minSdk = 24`, `compileSdk = 36`, `targetSdk = 35`

## Prerequisites

- **JDK 11+**
- **Android Studio** with **Android SDK 36**

## Installation & Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/AmirrezaHakam/MyRecipeApp-Compose.git
   cd MyRecipeApp-Compose
   ```
2. **Open in Android Studio**, let Gradle sync complete, and run on an emulator or physical device.
3. **Or build and test from the command line** (use `.\gradlew.bat` on Windows PowerShell):
   ```bash
   # Build debug APK
   ./gradlew assembleDebug

   # Run unit tests
   ./gradlew testDebugUnitTest

   # Run Android lint
   ./gradlew lintDebug
   ```

## Project Structure

```text
.
├── app/
│   ├── build.gradle.kts
│   └── src/main/java/com/example/myrecipeapp/
│       ├── ui/theme/        # Color.kt, Theme.kt, Type.kt
│       ├── ApiService.kt    # Retrofit endpoint definitions
│       ├── Category.kt      # Recipe category data models
│       ├── MainActivity.kt  # App entry point
│       ├── MainViewModel.kt # UI state & API fetch logic
│       └── RecipeScreen.kt  # Compose grid, loading & error UI
├── gradle/                  # Version catalog (libs.versions.toml) & wrapper
├── build.gradle.kts
└── settings.gradle.kts
```

## Contributing & Security

- Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.
- To report a security issue, see [SECURITY.md](SECURITY.md).
- Notable changes are tracked in [CHANGELOG.md](CHANGELOG.md).

## License

No license file is currently present in this repository. Created for learning and portfolio purposes; all rights reserved unless otherwise specified.
