Unrealized P&L Android App

Overview

This is an Android application that displays a list of stock holdings and calculates unrealized profit and loss (P&L).

The app is built using Kotlin + Jetpack Compose and follows a clean MVVM architecture.

---

Features

- View list of stock holdings
- Calculate and display unrealized P&L
- Pull-to-refresh with simulated market changes
- Detail screen for each holding
- Handles:
    - Loading state
    - Empty state ("No holdings found")
    - Error state ("Something went wrong")

---

Tech Stack

- Kotlin
- Jetpack Compose (UI)
- MVVM Architecture
- Hilt (Dependency Injection)
- Gson (JSON parsing)

---

Project Structure

- "data" → Repository and data source
- "domain" → Model classes (Holding)
- "ui" → Screens and UI components
- "viewmodel" → State management

---

Data Source

The app uses a local JSON file (assets/holdings.json) as the data source.

This was chosen to:

- Keep the app simple and self-contained
- Avoid dependency on external APIs
- Align with assignment constraints

---

How to Run

1. Clone the repository
2. Open in Android Studio
3. Build and run the app on emulator or device

---

Testing

Basic unit tests are included for:

- ViewModel logic
- P&L calculation

---

What I would improve with more time

- Replace simulated refresh with real API integration
- Add Room database for offline persistence
- Improve UI with animations and better theming
- Add more comprehensive unit and UI tests

---

Notes

- No API keys or sensitive data are included
- Error handling is implemented to prevent crashes
- The app is designed to be simple, clean, and maintainable
