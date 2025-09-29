# Expenses Tracker App

A daily expenses tracker built with Flutter, Riverpod, and Hive. The app helps you record expenses, view charts, and manage spending in a clear and simple way. This project does **not** use Firebase; data is stored locally with Hive.

## Features

* Clean, attention-to-detail UI design.
* State management using Riverpod for predictable and testable logic.
* Local persistence with Hive for fast, offline-capable storage.
* Interactive charts for spending insights.
* Color customization and formatted dates/currency.

## Technology Stack

* **Flutter** — cross-platform UI framework.
* **Riverpod** — state management for predictable state flows.
* **Hive** — lightweight local database for persistent storage (no Firebase).

### Recommended versions

* Flutter >= 3.0.0
* Dart >= 2.18.0

## Packages Used

* `fontawesome_flutter` — icons
* `fl_chart` — charts and graphs
* `intl` — date and number formatting
* `flutter_colorpicker` — color picker widgets
* `hive` and `hive_flutter` — local persistence
* `riverpod` / `flutter_riverpod` — state management
* `equatable` — value equality helpers (optional)
* `uuid` — unique id generation
* `expense_repository` — app-specific data layer (custom)
* `redacted` — loading/widget scaffolding helper

## Roadmap

1. Design completed
2. Local persistence with Hive completed
3. Testing and optimization completed
4. Deployment — pending

## Screenshots / Design Reference


![App Screenshot](https://github.com/azix-khan/Expense-Tracker/assets/138978130/701e2a57-a6af-4a75-889e-5a594e86f357)

Design inspiration: [https://dribbble.com/shots/15560984-Daily-Expense-Tracker/attachments/7344374?mode=media](https://dribbble.com/shots/15560984-Daily-Expense-Tracker/attachments/7344374?mode=media)

## Getting Started

Follow these steps to run the app locally.

1. Clone the repository:

```bash
git clone https://github.com/mridul249/expense_tracker.git
```

2. Go to the project folder:

```bash
cd Expense-Tracker
```

3. Install dependencies:

```bash
flutter pub get
```

4. Run the app:

```bash
flutter run
```

## Development notes

* Hive boxes are initialized in the app entry point. Register adapters for your models before opening boxes.
* Riverpod providers handle business logic and expose state to UI. Keep providers small and testable.
* For migration or backup, export Hive data to JSON/CSV as needed.
