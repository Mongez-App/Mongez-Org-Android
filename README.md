<p align="center">
  <img src="design_system/src/main/res/playstore-icon.png" alt="Mongez Org Logo" width="120" height="120" />
</p>

<h1 align="center">Mongez Org — Organization & Team Management App</h1>

<p align="center">
  <strong>Your organization's dedicated companion for seamless onboarding, verification, and team progress tracking.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white" alt="Platform" />
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Language" />
  <img src="https://img.shields.io/badge/UI-Jetpack_Compose-4285F4?logo=jetpackcompose&logoColor=white" alt="UI" />
  <img src="https://img.shields.io/badge/Architecture-MVI_+_Clean-blueviolet" alt="Architecture" />
  <img src="https://img.shields.io/badge/Min_SDK-26-brightgreen" alt="Min SDK" />
  <img src="https://img.shields.io/badge/Target_SDK-37-blue" alt="Target SDK" />
  <img src="https://img.shields.io/badge/Version-1.0.0-orange" alt="Version" />
</p>

---

## 📖 About

**Mongez Org** (Arabic: مُنْجَز — *"Accomplished"*) is the organization-facing Android companion application within the **Mongez** ecosystem. Designed for educational institutions, tech communities, and organizations, it streamlines the multi-step organization verification workflow, captures service offerings and physical locations via **Google Maps**, and empowers administrators to create teams, monitor team progress, and manage events effortlessly.

---

## ✨ Features at a Glance

| Feature | Description |
| :--- | :--- |
| 🔐 **Authentication** | Sign in with email and password via **Firebase Auth**, featuring password visibility toggles and a password recovery flow. |
| 📝 **5-Step Organization Onboarding** | Guided multi-step registration wizard collecting **Account Credentials**, **Basic Info & Logo**, **Services & Target Audience**, **Contact & Google Maps Location**, and **Verification Status**. |
| ✅ **Organization Verification** | Dedicated verification status screen confirming when an organization's application and supporting documents have been reviewed and accepted. |
| 👥 **Teams Management** | Create new teams, search existing teams in real time, monitor overall **Team Progress** bars, and manage team **Courses**, **Events**, and **Members**. |
| 🏠 **Dashboard** | Central organization command center *(upcoming analytics and overview modules)*. |
| ⚙️ **Profile & Settings** | View organization identity (name and email), toggle **Dark Mode**, switch app **Language (`EN` / `AR`)**, and securely log out. |

---

## 🖼️ Screenshots

### Sign In
<p align="center">
  <img src="docs/screenshots/Sign_In.png" alt="Sign In Screen" width="100%" /><br />
  <sub><b>Sign In · Password Visibility Toggle · Forgot Password</b></sub>
</p>

### Verification (5-Step Organization Registration)
<p align="center">
  <img src="docs/screenshots/Verification.png" alt="Five-Step Organization Verification" width="100%" /><br />
  <sub><b>Create Account · Basic Info & Logo · Services & Audience · Contact & Google Maps Location · Verified Status</b></sub>
</p>

### Dashboard, Teams, Courses, Events & Members
<p align="center">
  <img src="docs/screenshots/Other_Screens.png" alt="Dashboard, Teams, Courses, Events, and Members" width="100%" /><br />
  <sub><b>Dashboard · Teams & Progress · Team Courses · Team Events · Pending & Team Members</b></sub>
</p>

### Profile & Settings
<p align="center">
  <img src="docs/screenshots/Profile_Settings.png" alt="Profile & Settings Screen" width="100%" /><br />
  <sub><b>Organization Profile · Dark Mode Toggle · Language (`EN` / `AR`) · Logout</b></sub>
</p>

---

## 🏗️ Architecture

Mongez Org follows **Multi-Module Clean Architecture** with the **MVI (Model-View-Intent)** pattern on the presentation layer. The project enforces strict layer separation — dependencies flow **inward** from outer layers (App → Presentation → Domain), while the Data layer implements Domain-defined interfaces.

### Module Dependency Graph

```text
┌──────────────────────────────────────────────────────┐
│                      :app                            │
│   (Hilt DI init, Navigation Host, Splash Screen)     │
└────┬────────┬──────────┬──────────┬─────────┬────────┘
     │        │          │          │         │
     ▼        ▼          ▼          ▼         ▼
┌─────────┐ ┌──────┐ ┌──────────┐ ┌────┐ ┌──────────────┐
│:present-│ │:data │ │:navigat- │ │:do-│ │:design_system│
│ation    │ │      │ │ion       │ │main│ │              │
└────┬────┘ └──┬───┘ └──────────┘ └────┘ └──────────────┘
     │         │                    ▲           ▲
     │         └────────────────────┘           │
     └──────────────────────────────────────────┘

```

### Layer Responsibilities

| Module | Layer | Responsibility | Depends On |
| --- | --- | --- | --- |
| **`:app`** | Application | Hilt DI initialization, `NavHost` setup, splash screen, shared signing keystore | All modules |
| **`:presentation`** | Presentation | MVI contracts (`State`, `Intent`, `Effect`), ViewModels, UI Screens, UI Mappers | `:domain`, `:design_system` |
| **`:domain`** | Domain | Pure Kotlin business logic, Use Cases, Repository interfaces, `Result<T>` wrapper, custom exceptions | None *(zero Android dependencies)* |
| **`:data`** | Data | Repository implementations, Retrofit API services, DTOs, Mappers, `safeApi` network wrapper, Room DB, DataStore | `:domain` |
| **`:design_system`** | Design System | Reusable Compose components, design tokens (colors, typography, spacing, radius, elevation, motion), fonts, icons, illustrations | Compose Foundation only |
| **`:navigation`** | Navigation | Centralized route definitions and navigation graph contracts | — |
| **`build-logic`** | Build Infrastructure | Convention plugins (`mongez.android.application`, `mongez.compose`, `mongez.android.hilt`, etc.) for consistent Gradle configuration | Gradle API |

### MVI Flow (Presentation Layer)

```text
User Action ──▶ Intent ──▶ ViewModel ──▶ Use Case (Domain) ──▶ Repository (Data)
                               │                                       │
                               ◀────── Result<T> ◀─────────────────────┘
                               │
                          ┌────┴────┐
                          ▼         ▼
                       State     Effect
                     (persist)  (one-shot)
                          │         │
                          ▼         ▼
                    UI Render   Navigation /
                               Snackbar /
                               Toast

```

### Domain Result Wrapper

```kotlin
sealed class Result<out T> {
    data class Success<out T>(val data: T) : Result<T>()
    data class Failure(val exception: Throwable) : Result<Nothing>()
    object Loading : Result<Nothing>()
}

```

---

## 📂 Project Structure

```text
Mongez-Org/
├── app/                          # Application entry point
│   ├── src/main/java/.../
│   │   ├── MongezOrgApp.kt      # Hilt Application class
│   │   ├── MainActivity.kt      # Single Activity host
│   │   └── ui/theme/            # App-level theme bridge
│   └── google-services.json     # Firebase config
│
├── presentation/                 # Feature screens (MVI)
│   └── src/main/java/.../presentation/
│       ├── auth/                 # Login & Multi-Step Registration
│       │   ├── login/            # contract/ uiState/ view/ viewmodel/
│       │   └── register/        # 5-step onboarding wizard & verification
│       ├── dashboard/           # Home screen hub
│       ├── teams/               # Team list, search, creation, courses, events & members
│       ├── profile/             # Organization profile, theme & language settings
│       ├── main/                # Main scaffold & floating bottom navigation bar
│       └── utils/               # Presentation utilities
│
├── domain/                       # Pure Kotlin business core
│   └── src/main/kotlin/.../domain/
│       ├── auth/                 # model/ repository/ usecase/
│       ├── organization/        # model/ repository/ usecase/ (onboarding & verification)
│       ├── teams/               # model/ repository/ usecase/
│       ├── profile/             # model/ repository/ usecase/
│       ├── settings/            # model/ repository/ usecase/ (theme & language)
│       ├── core/                # Result<T>, exceptions, base use cases
│       └── utils/               # Domain utilities
│
├── data/                         # Data access & networking
│   └── src/main/java/.../data/
│       ├── sources/
│       │   ├── remote/services/ # Retrofit API interfaces
│       │   └── local/           # Local data sources
│       ├── repositories/        # Repository implementations
│       │   ├── auth/            # Firebase + backend auth
│       │   ├── organization/    # Organization onboarding & verification
│       │   ├── teams/           # Team CRUD & progress tracking
│       │   ├── profile/         # Organization profile management
│       │   └── settings/        # DataStore theme & language persistence
│       ├── dtos/                # Data Transfer Objects
│       ├── mapper/              # DTO → Domain model mappers
│       ├── local/               # Room DB (dao/ db/ entity/)
│       ├── di/                  # Hilt data modules
│       └── utils/network/       # safeApi, handleException
│
├── design_system/                # Visual identity & components
│   └── src/main/java/.../designsystem/
│       ├── theme/               # MongezTheme, CompositionLocals
│       ├── foundation/          # Design tokens
│       │   ├── color/           # Semantic color system
│       │   ├── typography/      # Poppins + IBM Plex Sans Arabic
│       │   ├── spacing/         # 8dp grid system
│       │   ├── radius/          # Corner radius scale
│       │   ├── elevation/       # Shadow levels
│       │   ├── motion/          # Animation durations & easings
│       │   └── modifier/        # Common modifier extensions
│       ├── components/          # Reusable App* composables
│       │   ├── button/          # AppButton variants
│       │   ├── textfield/       # AppTextField variants
│       │   ├── card/            # AppCard, TeamCard...
│       │   ├── navigation/      # AppNavigationBar
│       │   ├── stepper/         # 5-step horizontal progress indicator
│       │   ├── dialog/          # AppDialog variants
│       │   └── ...
│       ├── screens/             # Screen-specific composables
│       └── resources/           # Fonts, icons, illustrations, playstore-icon.png
│
├── docs/                         # Documentation & screenshots
│   ├── screenshots/             # Sign_In.png, Verification.png, Other_Screens.png, Profile_Settings.png
│   ├── ArchitectureLayers.md
│   ├── DesignSystem.md
│   ├── GitBranchNamingConventions.md
│   └── handshake_contract.md
│
├── navigation/                   # Route definitions
│   └── src/main/java/.../navigation/
│
├── build-logic/                  # Gradle convention plugins
│   └── convention/src/.../
│       ├── AndroidApplicationConventionPlugin.kt
│       ├── AndroidLibraryConventionPlugin.kt
│       ├── AndroidLibraryComposeConventionPlugin.kt
│       ├── ComposeConventionPlugin.kt
│       ├── AndroidHiltConventionPlugin.kt
│       └── KotlinLibraryConventionPlugin.kt
│
├── keystores/                    # Shared debug signing keystore
├── gradle/libs.versions.toml    # Centralized version catalog
└── settings.gradle.kts          # Module inclusion

```

---

## 🔐 Onboarding & Verification Flow

Mongez Org uses **Firebase Authentication** paired with a **5-step progressive registration wizard** to onboard and verify organizations before granting dashboard access.

```text
┌──────────────┐      Firebase Token      ┌──────────────┐
│   Create     │ ──────────────────────▶ │   Firebase    │
│   Account    │                         │   Auth        │
└──────┬───────┘                          └──────┬───────┘
       │                                         │ JWT
       ▼                                         ▼
┌────────────────────────────────────────────────────────┐
│              5-Step Organization Wizard                │
│  [1] Credentials ──▶ [2] Basic Info & Logo             │
│  ──▶ [3] Services & Audience ──▶ [4] Contact & Map     │
└──────────────────────────┬─────────────────────────────┘
                           │
                           ▼
                    ┌──────────────┐
                    │   Backend     │
                    │   REST API    │
                    └──────┬───────┘
                           │
                           ▼
                    ┌──────────────┐
                    │ [5] Verified │ ──▶ Dashboard & Teams
                    └──────────────┘

```

---

## 📱 Screen-by-Screen Breakdown

### 1. Sign In Screen

* Email and password authentication form with password visibility toggle
* **Forgot Password** recovery trigger
* Direct navigation to the 5-step organization **Sign Up** wizard
* Input validation with real-time error feedback

### 2. Multi-Step Organization Registration (Steps 1–4)

* **Step 1 — Create Account:** Organization Name, Email, Password, and Confirm Password fields with step progress indicator.
* **Step 2 — Basic Info:** Organization logo uploader, **Industry Field** dropdown selector (e.g., *Technology*), and optional organization description.
* **Step 3 — Services & Audience:** Dynamic list builders (`+` / delete) for **Target Audience** (e.g., *CS Graduates*) and **Services Provided** (e.g., *Learning*, *Mentorship*), plus **Number of Members**.
* **Step 4 — Contact & Location:** Contact email, phone number, optional website URL, address input paired with an interactive **Google Maps** pin selector, optional registration number, and dynamic **Documents (Optional)** URL attachments.

### 3. Verification Confirmation (Step 5)

* Displays the **Verified!** status once the organization's onboarding submission is reviewed and accepted
* Primary **Go to Dashboard** CTA button

### 4. Dashboard Screen

* Home tab in the floating bottom navigation bar
* Central hub displaying upcoming organization analytics and modules (*Dashboard is Coming Soon*)

### 5. Teams, Courses, Events & Members

* **Teams List:** Header with quick-create **`+`** button, real-time **Search teams** bar, and cards showing team initials, title (*MAD Alex*), **Team Progress** percentage bar, and linked events
* **Team Details Tabs:** Switch between **Courses** (with search and course cards such as *Flutter*), **Events** (scheduled items and deadlines), and **Members** (Pending Members and Team Members)

### 6. Profile & Settings Screen

* Displays organization initials badge, name (*ITI Alex Branch*), and registered email
* **Dark Mode** toggle switch
* **Language** selector (`EN` / `AR`)
* **Logout** action

---

## 🧩 Dependencies

### Core Android & Kotlin

| Library | Version |
| :--- | :--- |
| ![Kotlin](https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?logo=kotlin&logoColor=white) | `2.2.10` |
| ![AGP](https://img.shields.io/badge/Android_Gradle_Plugin-9.2.1-3DDC84?logo=android&logoColor=white) | `9.2.1` |
| ![KSP](https://img.shields.io/badge/KSP-2.2.10--2.0.2-7F52FF) | `2.2.10-2.0.2` |
| ![Core KTX](https://img.shields.io/badge/AndroidX_Core_KTX-1.19.0-blue) | `1.19.0` |
| ![AppCompat](https://img.shields.io/badge/AppCompat-1.7.0-blue) | `1.7.0` |
| ![Lifecycle](https://img.shields.io/badge/Lifecycle_Runtime_KTX-2.11.0-blue) | `2.11.0` |
| ![Activity Compose](https://img.shields.io/badge/Activity_Compose-1.13.0-4285F4) | `1.13.0` |

### Jetpack Compose

| Library | Version |
| :--- | :--- |
| ![Compose BOM](https://img.shields.io/badge/Compose_BOM-2026.02.01-4285F4?logo=jetpackcompose&logoColor=white) | `2026.02.01` |
| ![Compose UI](https://img.shields.io/badge/Compose_UI_&_Tooling-BOM_managed-4285F4?logo=jetpackcompose&logoColor=white) | *BOM managed* |
| ![Material 3](https://img.shields.io/badge/Material_3-BOM_managed-4285F4) | *BOM managed* |
| ![Material Icons Extended](https://img.shields.io/badge/Material_Icons_Extended-BOM_managed-4285F4) | *BOM managed* |
| ![ViewModel Compose](https://img.shields.io/badge/Lifecycle_ViewModel_Compose-2.11.0-blue) | `2.11.0` |
| ![Compose Compiler](https://img.shields.io/badge/Compose_Compiler-2.2.10-4285F4) | `2.2.10` |

### Navigation

| Library | Version |
| :--- | :--- |
| ![Navigation3 Runtime](https://img.shields.io/badge/Navigation3_Runtime-1.1.3-blue) | `1.1.3` |
| ![Navigation3 UI](https://img.shields.io/badge/Navigation3_UI-1.1.3-blue) | `1.1.3` |
| ![Navigation Compose](https://img.shields.io/badge/Navigation_Compose-2.8.5-blue) | `2.8.5` |
| ![Hilt Navigation Compose](https://img.shields.io/badge/Hilt_Navigation_Compose-1.2.0-orange) | `1.2.0` |

### Dependency Injection

| Library | Version |
| :--- | :--- |
| ![Hilt](https://img.shields.io/badge/Dagger_Hilt-2.60.1-orange?logo=google&logoColor=white) | `2.60.1` |
| ![Hilt Navigation Compose](https://img.shields.io/badge/Hilt_Navigation_Compose-1.2.0-orange) | `1.2.0` |
| ![Javax Inject](https://img.shields.io/badge/Javax_Inject-1-gray) | `1` |

### Networking & Serialization

| Library | Version |
| :--- | :--- |
| ![Retrofit](https://img.shields.io/badge/Retrofit-2.11.0-green?logo=square&logoColor=white) | `2.11.0` |
| ![Retrofit Gson Converter](https://img.shields.io/badge/Retrofit_Gson_Converter-2.11.0-green) | `2.11.0` |
| ![OkHttp Logging](https://img.shields.io/badge/OkHttp_Logging-4.12.0-green) | `4.12.0` |
| ![Gson](https://img.shields.io/badge/Gson-2.10.1-green) | `2.10.1` |

### Firebase, Maps & Location

| Library | Version |
| :--- | :--- |
| ![Firebase Auth](https://img.shields.io/badge/Firebase_Auth-23.0.0-FFCA28?logo=firebase&logoColor=white) | `23.0.0` |
| ![Firebase Messaging](https://img.shields.io/badge/Firebase_Messaging-24.0.0-FFCA28?logo=firebase&logoColor=white) | `24.0.0` |
| ![Google Services Plugin](https://img.shields.io/badge/Google_Services_Plugin-4.4.2-4285F4) | `4.4.2` |
| ![Play Services Maps](https://img.shields.io/badge/Play_Services_Maps-19.0.0-4285F4?logo=googlemaps&logoColor=white) | `19.0.0` |
| ![Play Services Location](https://img.shields.io/badge/Play_Services_Location-21.3.0-4285F4) | `21.3.0` |
| ![Maps Compose](https://img.shields.io/badge/Maps_Compose-6.1.1-4285F4?logo=googlemaps&logoColor=white) | `6.1.1` |
| ![Google Places](https://img.shields.io/badge/Google_Places_SDK-4.0.0-4285F4) | `4.0.0` |
| ![Credentials](https://img.shields.io/badge/Credentials_API-1.5.0--rc01-blue) | `1.5.0-rc01` |
| ![Google ID](https://img.shields.io/badge/Google_Identity-1.1.1-4285F4?logo=google&logoColor=white) | `1.1.1` |

### Async & Coroutines

| Library | Version |
| :--- | :--- |
| ![Coroutines Core](https://img.shields.io/badge/Coroutines_Core-1.10.1-7F52FF) | `1.10.1` |
| ![Coroutines Play Services](https://img.shields.io/badge/Coroutines_Play_Services-1.10.1-7F52FF) | `1.10.1` |

### Local Storage

| Library | Version |
| :--- | :--- |
| ![DataStore Preferences](https://img.shields.io/badge/DataStore_Preferences-1.1.2-blue) | `1.1.2` |
| ![Room](https://img.shields.io/badge/Room_(Runtime,_KTX,_Compiler)-2.6.1-blue) | `2.6.1` |

### Image Loading

| Library | Version |
| :--- | :--- |
| ![Coil Compose](https://img.shields.io/badge/Coil_Compose-2.7.0-E91E63) | `2.7.0` |

### UI & Splash

| Library | Version |
| :--- | :--- |
| ![Splash Screen](https://img.shields.io/badge/Core_SplashScreen-1.0.1-blue) | `1.0.1` |

### Testing

| Library | Version |
| :--- | :--- |
| ![JUnit](https://img.shields.io/badge/JUnit-4.13.2-25A162) | `4.13.2` |
| ![AndroidX JUnit](https://img.shields.io/badge/AndroidX_JUnit-1.3.0-blue) | `1.3.0` |
| ![Espresso](https://img.shields.io/badge/Espresso_Core-3.7.0-blue) | `3.7.0` |
| ![Compose UI Test](https://img.shields.io/badge/Compose_UI_Test_JUnit4-BOM_managed-4285F4) | *BOM managed* |
| ![Compose UI Test Manifest](https://img.shields.io/badge/Compose_UI_Test_Manifest-BOM_managed-4285F4) | *BOM managed* |

---

## 🛠️ Build & Convention Plugins

Mongez Org uses a **`build-logic`** module with custom Gradle convention plugins to enforce consistent configuration across all modules:

| Plugin ID | Purpose |
| --- | --- |
| `mongez.android.application` | Android Application defaults (compileSdk 37, minSdk 26, targetSdk 37, JVM 21) |
| `mongez.android.library` | Android Library module configuration |
| `mongez.android.library.compose` | Library + Compose compiler setup |
| `mongez.compose` | Jetpack Compose compiler configuration |
| `mongez.android.hilt` | Dagger Hilt + KSP annotation processing |
| `mongez.kotlin.library` | Pure Kotlin library module (for `:domain`) |

---

## 🌍 Localization

Mongez Org supports **dual-language** UI:

* 🇺🇸 **English** — Poppins font family
* 🇸🇦 **Arabic** — IBM Plex Sans Arabic font family

Full **RTL (Right-to-Left)** support with `Start`/`End` alignment semantics throughout the design system.

---

## 🎨 Design System

The Design System is the **single source of truth** for the app's visual identity, built on **Material 3 Foundation** with a fully custom token layer.

* **Brand Color**: Purple `#5B4CF6` — representing intelligence, trust, and focus
* **8dp Grid Spacing System** for consistent layout rhythm
* **Semantic Color Scheme** with full Light/Dark theme support
* **Accessibility First**: WCAG AA contrast ratios (4.5:1), minimum 48dp touch targets, font scaling up to 2.0x
* **Component Library**: All reusable components prefixed with `App` — `AppButton`, `AppTextField`, `AppCard`, `AppDialog`, `AppBottomSheet`, `AppNavigationBar`, `AppTopAppBar`, and more

> 📄 Full specification: [`docs/DesignSystem.md`](https://www.google.com/search?q=docs/DesignSystem.md) (3,700+ lines)

---

## 🚀 Getting Started

### Prerequisites

* **Android Studio** Ladybug (2024.3+) or newer
* **JDK 21**
* **Android SDK** with compileSdk 37
* A Firebase project with `google-services.json`
* A **Google Maps API Key** enabled for Maps SDK for Android

### Setup

1. **Clone the repository**
```bash
git clone [https://github.com/Mongez-App/Mongez-Org-Android.git](https://github.com/Mongez-App/Mongez-Org-Android.git)
cd Mongez-Org-Android

```


2. **Add Firebase configuration**
Place your `google-services.json` in the `app/` directory.
3. **Configure local properties**
Create or edit `local.properties` in the project root:
```properties
MAPS_API_KEY=your_google_maps_api_key_here

```


4. **Build & Run**
```bash
./gradlew assembleDebug

```


Or open the project in Android Studio and click ▶️ Run.

---

## 📐 Development Guidelines

### Branch Naming Convention

```text
<type>/<description>       e.g. feature/org-onboarding
<type>/<ticket>-<desc>     e.g. feature/PROJ-123-org-onboarding

```

Types: `feature/` · `bugfix/` · `hotfix/` · `refactor/` · `docs/` · `test/` · `chore/`

### PR Naming Convention

```text
<type>: <short description>          e.g. feat: add 5-step org registration
<type>(<ticket>): <short desc>       e.g. feat(PROJ-123): add team progress tracking

```

### Coding Standards

* ✅ Use modern Compose APIs (e.g., `HorizontalDivider`, not `Divider`)
* ✅ Place reusable UI components in `:design_system`, not in feature modules
* ✅ Use design tokens (`Theme.spacing.*`, `Theme.colorScheme.*`, `Theme.typography.*`) — no hardcoded values
* ✅ Include `@Preview` with realistic dummy data for every screen
* ✅ Add new dependencies to `gradle/libs.versions.toml` first, then reference in `build.gradle.kts`

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`feature/amazing-feature`)
3. Commit your changes following the PR naming convention
4. Push to the branch and open a Pull Request
5. Include screenshots/recordings for any UI changes

---

## 🔗 Ecosystem

* **Student Companion App:** [Mongez-App/Mongez-android](https://github.com/Mongez-App/Mongez-android)

---

## 📄 License

This project is developed as part of the **ITI (Information Technology Institute)** program.

---
