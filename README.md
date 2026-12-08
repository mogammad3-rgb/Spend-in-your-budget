# Daily Budget (Android)

A small native Android budget tracker using Kotlin and Jetpack Compose.

## Features
- CNY (¥) currency
- Set available amount and next payday
- Calculates a daily safe-to-spend allowance
- Add expenses in Fuel, Parking, Snacks, Groceries, Clothing, and Food
- Add optional notes
- View recent expenses and delete entries
- Saves settings and expenses locally on the phone

## Build
1. Install Android Studio.
2. Open this folder as an existing project.
3. Let Gradle sync and install the Android SDK if prompted.
4. Connect an Android phone with USB debugging enabled, or use an emulator.
5. Press Run.

To create an APK in Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).

## Payday date format
Enter the next payday as YYYY-MM-DD, for example 2026-12-31.

## Calculation
Daily allowance = max(available amount - recorded expenses, 0) / number of calendar days remaining through payday (including today).

## Notes
This is a starter app project, not a prebuilt APK. It does not connect to payment services or bank accounts. Data is stored locally in app preferences; uninstalling the app may erase it.
