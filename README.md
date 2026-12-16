# Budget App

[![Build APK](https://github.com/ferdi-kanat/budget-app/actions/workflows/build-apk.yml/badge.svg)](https://github.com/ferdi-kanat/budget-app/actions/workflows/build-apk.yml)
[![CI](https://github.com/ferdi-kanat/budget-app/actions/workflows/ci.yml/badge.svg)](https://github.com/ferdi-kanat/budget-app/actions/workflows/ci.yml)

## Download APK

You can download the latest APK files without building locally:

1. Go to the [Build APK](https://github.com/ferdi-kanat/budget-app/actions/workflows/build-apk.yml) workflow
2. Open the latest successful run
3. Download an artifact:
   - **app-debug** — debug APK
   - **app-release** — release APK (unsigned; this project has no signing config)

To start a new build, open that workflow, choose **Run workflow**, wait for it to finish, and download the artifacts.

## Overview

**Budget App** is a Kotlin Android app for personal finance tracking. It was developed as a final-year capstone project. The UI is XML layouts with View Binding and a Material 3 theme. Local data is stored in Room. The app can import VakıfBank PDF statements and Ziraat Bankkart Excel statements, categorize transactions, and show spending charts.

Data stays on the device. The manifest has no `INTERNET` permission, and the code does not call a network API.

## Features

* **Statement import**
  * **PDF:** iText extracts text. Regex patterns parse VakıfBank transaction lines, and period total plus due date for VakıfBank and Ziraat Bankkart credit-card statements. Parsed rows open in an edit screen before they are saved.
  * **Excel (.xlsx):** Apache POI reads a Ziraat Bankkart sheet (date, receipt number, description, amount, balance). Those rows use the same edit-before-save screen.

* **Transactions**
  * Add a transaction with date, income or expense, description, amount, and category.
  * Categories are Yemek, Alışveriş, Faturalar, Ulaşım, Sağlık, Eğitim, Eğlence, Maaş, Banka, and Diğer. Imported descriptions are categorized with keyword matching.
  * Search the list and filter it by date.

* **Accounts**
  * Add, edit, and delete accounts (Vadesiz, Vadeli, Kredi Kartı, Yatırım).
  * A VakıfBank or Ziraat account can be created from an imported statement when one does not already exist.

* **Analytics**
  * MPAndroidChart pie chart for categories, line chart for monthly totals, and bar chart for banks.

* **Budget goals**
  * Monthly spending target per category, with a progress bar of amount spent against that target.

* **Automatic transactions**
  * Repeating or one-time entries (daily, weekly, monthly, yearly, or once).
  * A parsed credit-card period total can be saved as an automatic payment.

* **Backup and export**
  * Manual JSON backup and restore of transactions.
  * Optional automatic JSON backup every 7 days (WorkManager), stored in the app directory. It is off until enabled from settings.
  * Export transactions to Excel or PDF, for one bank or for all banks.

* **Appearance**
  * Material 3 day/night theme, with a light/dark toggle in settings.
  * An alternate main layout for screens at least 600dp wide.
  * Content descriptions on several primary controls.

## Screenshots

<img width="335" height="706" alt="Budget app screenshot" src="https://github.com/user-attachments/assets/7746eedb-ccbd-42b1-ad4b-eb1ebfc150b6" />

<img width="249" height="526" alt="Budget app screenshot" src="https://github.com/user-attachments/assets/4a395926-9d50-4493-98db-1da43ba45944" />

<img width="272" height="573" alt="Budget app screenshot" src="https://github.com/user-attachments/assets/a37fec83-f171-4ec3-a186-168276a59e9f" />

<img width="236" height="499" alt="Budget app screenshot" src="https://github.com/user-attachments/assets/b94705c4-946b-49fc-b57a-8eff662f4fcf" />

<img width="321" height="678" alt="Budget app screenshot" src="https://github.com/user-attachments/assets/1303361f-3b71-4504-8a46-772a4e16a153" />

<img width="345" height="727" alt="Budget app screenshot" src="https://github.com/user-attachments/assets/c8ba47d7-8d27-422e-9a13-67b552eba274" />

<img width="289" height="609" alt="Budget app screenshot" src="https://github.com/user-attachments/assets/a364574e-a515-4bd0-b114-4a11b76adb2c" />

## Project structure

```
app/src/main/java/com/example/budget/
├── MainActivity.kt                 # Home screen, import, export, backup
├── EditTransactionsActivity.kt     # Review imported rows before saving
├── AppDatabase.kt                  # Room database
├── DatabaseProvider.kt             # Database singleton and migrations
├── TransactionEntity.kt            # Transaction table and categories
├── adapter/                        # Account and budget-goal lists
├── adapters/                       # Automatic-transaction list
├── analytics/                      # Charts and spending breakdown
├── data/                           # Room entities and DAOs
├── parsers/                        # PDF text extraction and Excel parsing
├── ui/                             # Accounts, budget goals, automatic transactions
├── utils/                          # Regex, export, backup, currency input
├── viewmodel/                      # Budget-goal ViewModel and factory
└── views/                          # Custom view classes
app/src/main/res/                   # XML layouts, drawables, themes
app/src/test/                       # Local unit test
app/src/androidTest/                # Instrumented test (needs a device)
```

Navigation is a bottom bar: Anasayfa, İşlem Analizi, Bütçe Hedefleri, Hesaplar, and Ayarlar. Transaction details and the budget-goal editor are bottom sheets.

## Getting started

### Option 1: Download a pre-built APK

See [Download APK](#download-apk).

### Option 2: Android Studio

1. Clone the repository:

   ```bash
   git clone https://github.com/ferdi-kanat/budget-app.git
   cd budget-app
   ```

2. Open the project in Android Studio Giraffe (2022.3.1) or newer.
3. Use **JDK 17** as the Gradle JDK. The project uses the Gradle wrapper (Gradle 8.2), Android Gradle Plugin 8.1.4, and Kotlin 1.9.0.
4. Let Android Studio write `local.properties` (it is gitignored) and install Android SDK Platform 34 if prompted.
5. Run the `app` configuration on a device or emulator with API 26 or higher.

### Option 3: Command line

JDK 17 and an Android SDK with platform 34 must be installed. Point `ANDROID_HOME` at the SDK, or let Android Studio create `local.properties`.

```bash
git clone https://github.com/ferdi-kanat/budget-app.git
cd budget-app
chmod +x gradlew

./gradlew assembleDebug
./gradlew assembleRelease
```

Outputs:

* Debug: `app/build/outputs/apk/debug/app-debug.apk`
* Release: `app/build/outputs/apk/release/app-release-unsigned.apk`

Checks used in CI:

```bash
./gradlew lintDebug testDebugUnitTest assembleDebug
```

`testDebugUnitTest` runs the local unit test. The instrumented test (`connectedDebugAndroidTest`) needs a device or emulator and is not part of CI.

## Requirements

* JDK 17
* Android Studio Giraffe (2022.3.1) or newer
* Android Gradle Plugin 8.1.4 and Kotlin 1.9.0 (set in the Gradle build)
* Gradle 8.2, via `gradlew`
* `compileSdk` and `targetSdk` 34
* `minSdk` 26 (Android 8.0)
* Android SDK Platform 34

## Architecture

* XML layouts and View Binding. The theme parent is `Theme.Material3.DayNight`.
* Room stores transactions, accounts, automatic transactions, and budget goals. `DatabaseProvider` opens the database and registers migrations from version 1 through 7.
* DAOs return `Flow`. Work that reads or writes the database uses coroutines.
* Budget goals use a `ViewModel`, `LiveData`, and a `ViewModelFactory`. Other screens call DAOs from activities through `DatabaseProvider`.

## Research contribution

This application is a deliverable of a final year thesis project submitted to Yalova University (2025), titled:

> "Kişisel Bütçe Uygulaması – Personal Budget Management Application"

The goal is to bridge the gap in the Turkish market for mobile apps that natively support local banking formats.

## Future improvements

* Add AI-driven spending prediction based on past transactions.
* Extend statement parsing to additional banks.
* Integrate cloud synchronization for cross-device support.
* Implement multi-currency and language support.

## Contributing

Contributions are welcome. Fork the repo, submit a pull request, or open an issue for a bug or feature request.

## License

This project is licensed under the [MIT License](LICENSE).
