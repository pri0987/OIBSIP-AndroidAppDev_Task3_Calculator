# MyCalculator

A modern and user-friendly Android calculator application built using **Android Studio** and **Java**. The app provides a clean calculator interface with rounded buttons, operator buttons, an orange equal button, and a calculation history feature.

## 📱 Project Overview

**MyCalculator** is a simple Android calculator designed to perform basic arithmetic operations through an easy-to-use keypad interface.

The project was developed as an Android application using Java and XML layouts.

## ✨ Features

- ➕ Addition
- ➖ Subtraction
- ✖️ Multiplication
- ➗ Division
- 🔢 Number input from 0–9
- 🔘 Decimal point support
- 🧹 Clear (`C`) button
- ⌫ Backspace button
- 🟠 Equal (`=`) button
- 🕘 Calculation history
- 🎨 Modern rounded keypad design
- 📱 Responsive Android UI
- 🌙 Day/Night mode compatibility
- 🎨 Custom button colors and backgrounds

## 🖥️ User Interface

The calculator contains:

- A large display area at the top
- Four buttons in each keypad row
- Rounded calculator buttons
- Black number text
- Orange operator text
- Orange equal button
- History button
- Clean and minimal layout

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Application logic |
| XML | User interface design |
| Android Studio | Development environment |
| Android SDK | Android application development |
| Gradle | Project build system |

## 📂 Project Structure

```text
MyCalculator/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com.example.mycalculator/
│           │       ├── MainActivity.java
│           │       └── HistoryActivity.java
│           │
│           ├── res/
│           │   ├── drawable/
│           │   │   ├── button_bg.xml
│           │   │   ├── operator_bg.xml
│           │   │   └── equal_bg.xml
│           │   │
│           │   ├── layout/
│           │   │   ├── activity_main.xml
│           │   │   └── activity_history.xml
│           │   │
│           │   ├── mipmap/
│           │   └── values/
│           │       ├── colors.xml
│           │       ├── strings.xml
│           │       └── themes.xml
│           │
│           └── AndroidManifest.xml
│
└── README.md
```

## ➗ Calculator Operations

The application supports the following basic operations:

```text
Addition       +
Subtraction    -
Multiplication ×
Division       ÷
Decimal        .
```

Example:

```text
25 + 15 = 40
50 - 20 = 30
8 × 5 = 40
100 ÷ 4 = 25
```

## 🕘 Calculation History

The application includes a history section where previous calculations can be viewed.

The history functionality is handled using a separate:

```text
HistoryActivity.java
```

and:

```text
activity_history.xml
```

## 🎨 Custom UI

Custom drawable XML files are used to create the calculator's appearance.

### Button Background

`button_bg.xml` controls the appearance of the number buttons.

### Operator Background

`operator_bg.xml` controls the appearance of the calculator operator buttons.

### Equal Background

`equal_bg.xml` provides the special orange appearance of the equal button.

## 🌙 Day/Night Mode

The application is designed to work with Android's Day/Night theme system.

Theme resources are maintained separately for:

```text
res/values/themes.xml
res/values-night/themes.xml
```

Custom button drawables and explicit button colors are used to maintain the desired calculator appearance across device themes.

## 🚀 How to Run the Project

### 1. Clone or Download the Project

Open the project in Android Studio.

### 2. Sync Gradle

Allow Android Studio to complete the Gradle synchronization.

### 3. Connect an Android Device

Enable:

```text
Developer Options
USB Debugging
```

on your Android phone.

Alternatively, use an Android Emulator.

### 4. Run the Application

Click the **Run ▶** button in Android Studio.

Select your connected Android device.

The calculator application will then be installed and launched.

## 📦 Generate APK

To generate an APK:

1. Open the project in Android Studio.
2. Go to **Build**.
3. Select **Generate Signed App Bundle / APK**.
4. Select **APK**.
5. Create or select a keystore.
6. Enter the required keystore information.
7. Select the release build.
8. Click **Create**.

The generated APK can then be installed on an Android device.

## 🔐 Signing

For a release APK, Android requires the application to be signed with a keystore.

Keep your:

```text
.keystore / .jks
```

file and its passwords safe.

Do **not** upload private keystore passwords to GitHub.

## 📋 Requirements

- Android Studio
- Android SDK
- Java
- Gradle
- Android device or emulator

## 🎯 Learning Objectives

This project demonstrates:

- Android Studio project creation
- Java Android development
- XML UI design
- Android Button handling
- Activity navigation
- Custom drawable resources
- Calculator logic
- History management
- Android theme handling
- APK generation
- Basic Android application deployment

## 🔮 Future Improvements

Possible future improvements include:

- Scientific calculator functions
- Percentage calculations
- Dark-mode-specific calculator design
- Calculation history deletion
- Copy result functionality
- More advanced mathematical operations
- Improved animations
- Landscape layout
- Memory functions such as `M+`, `M-`, and `MR`

## 👨‍💻 Developer

**Prince Kumar**

Student / Computer Science & Engineering

## 📄 License

This project is created for educational and project-development purposes.

You are free to modify and improve the project for learning and personal use.