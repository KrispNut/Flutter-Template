# Flutter App Template

A clean, **Feature-First** architecture starter using Provider and Dio.

## 🛠 Tech Stack

- **State**: Provider
- **Network**: Dio with Exception Handling
- **Storage**: SQLite & SharedPreferences
- **UI**: Google Nav Bar, SVG support, Custom Themes

## 📂 Project Structure

```
lib/
├── core/                    # Core utilities and shared code
│   ├── alerts/             # Custom dialogs and loading indicators
│   ├── constants/          # App constants and utilities
│   ├── db/                 # SQLite database helper
│   ├── local_db/           # SharedPreferences wrapper
│   ├── shared/widgets/     # Reusable UI components
│   └── theme/              # App theming (colors, fonts, styles)
├── features/                # Feature modules
│   ├── authentication/     # Login/sign-up functionality
│   │   └── signin/        # Sign-in feature
│   │       ├── controller.dart
│   │       ├── model/
│   │       ├── repository.dart
│   │       └── view.dart
│   ├── base/               # Main app shell with navigation
│   ├── home/               # Home screen feature
│   ├── profile/            # User profile feature
│   └── splash/             # Splash screen
├── generated/              # Auto-generated asset references
├── services/               # API and business services
│   ├── api_end_points.dart # API endpoint constants
│   ├── api_service.dart    # Dio HTTP client wrapper
│   └── exception_handler.dart
└── main.dart               # App entry point
```

## 🚀 Quick Start

```bash
git clone https://github.com/KrispNut/Flutter-Template.git
```

Define your Base URL in `lib/core/constants/app_constants.dart`.

## 🏗 Architecture

Follows **Clean Architecture** with a feature-based structure. Each feature contains:

| File | Purpose |
|------|---------|
| `controller.dart` | Logic/State (ChangeNotifier) |
| `repository.dart` | Data fetching |
| `view.dart` | UI |
| `model/` | Data classes |

## ⚙️ Configuration

**API**: Update endpoints in `lib/services/api_end_points.dart` and base URL in `lib/core/constants/app_constants.dart`.

**Theme**: Customize in `lib/core/theme/`:
- `app_colors.dart` - Colors
- `app_texts.dart` - Text styles
- `fonts_manager.dart` - Font management

**Database**: Pre-configured in `lib/core/db/db_helper.dart`. Extend schema as needed.

## 📦 Dependencies

```yaml
dependencies:
  flutter:
    sdk: flutter
  dio: ^5.9.0
  sqflite: ^2.4.2
  provider: ^6.1.5+1
  flutter_svg: ^2.2.1
  fluttertoast: ^9.0.0
  google_nav_bar: ^5.0.7
  cupertino_icons: ^1.0.8
  shared_preferences: ^2.5.3
```