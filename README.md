FinanceFlow - Flutter Finance Dashboard UI Kit

Thank you for purchasing FinanceFlow.

FinanceFlow is a responsive Flutter finance dashboard UI kit designed for fintech apps, budgeting tools, digital wallets, business finance products, expense trackers, and analytics dashboards.

This product is a UI kit and uses local mock data only. It does not include backend services, authentication, payment processing, banking integrations, APIs, or database functionality.

REQUIREMENTS

* Flutter SDK
* Dart SDK
* Android Studio or VS Code
* Android emulator or physical device

GETTING STARTED

1. Extract the downloaded package.

2. Open the FinanceFlow project folder in Android Studio or VS Code.

3. Open a terminal inside the project folder.

4. Install dependencies:

flutter pub get

5. Run the project:

flutter run

To run on a specific connected device:

flutter devices
flutter run -d DEVICE_ID

BUILDING AN APK

To create a release APK, run:

flutter clean
flutter pub get
flutter build apk --release

The generated APK will be available here:

build/app/outputs/flutter-apk/app-release.apk

PROJECT STRUCTURE

The project follows a feature-based structure.

lib/
core/
models/
navigation/
responsive/
theme/
widgets/
features/
accounts/
analytics/
budgets/
cards/
dashboard/
goals/
invoices/
settings/
transactions/

Each feature keeps its own presentation widgets, models, and mock data where needed. This makes screens easier to customize or reuse in another project.

CUSTOMIZING THE UI

Theme

Theme colors, typography, card styling, and semantic finance colors can be adjusted from the core theme files.

Look inside:

lib/core/theme/

Navigation

Main navigation behavior and responsive navigation layouts are managed from:

lib/core/widgets/navigation_shell.dart

Mobile uses a compact bottom navigation layout with a More sheet for secondary destinations. Tablet and desktop layouts use a full sidebar navigation.

Mock Data

All visible finance data is local mock data.

You can update account values, transactions, budgets, invoices, goals, cards, and analytics values inside the related feature data folders.

Examples:

lib/features/accounts/data/
lib/features/transactions/data/
lib/features/budgets/data/
lib/features/analytics/data/

Responsive Layouts

FinanceFlow supports mobile, tablet, and desktop layouts.

Responsive helpers and shared breakpoints are located in:

lib/core/responsive/

When adding or changing UI, test your changes on multiple screen sizes to preserve the intended adaptive behavior.

ASSETS

The app icon is located at:

assets/icon/app_icon.png

If you replace the icon and use flutter_launcher_icons, run:

flutter pub get
dart run flutter_launcher_icons

IMPORTANT NOTES

* This package is intended as a UI foundation.
* All finance values and user information are sample content.
* Replace mock content with your own application logic, API layer, state management, and backend services as needed.
* Review layouts after modifying text, card content, or responsive breakpoints.

SUPPORT

For support, questions, or assistance, contact:

[buluttrk9@gmail.com](mailto:buluttrk9@gmail.com)

Thank you for choosing FinanceFlow.
