# CS-360 Portfolio

**Student:** Nikita Simon  
**Institution:** Southern New Hampshire University  
**Course:** CS-360 – Mobile Architecture and Programming

## About This Portfolio

This repository documents my coursework and development experience in mobile application programming as part of Southern New Hampshire University's Computer Science programme. It showcases my application design, Java programming, Android development, database integration, and implementation of user-centred mobile interfaces.

## Project Three: Daily Weight Tracker

**Application Version:** 1.0  
**Programming Language:** Java  
**Development Environment:** Android Studio  
**Database:** SQLite  
**Minimum Android Version:** Android 8.0 (API 26)  
**Target SDK:** Android 14 (API 34)

### Application Overview

Daily Weight Tracker is an Android application developed to help users record, organise, and monitor their weight measurements. It provides account registration, login authentication, personal weight-history management, and optional SMS notifications when users reach their configured weight goals.

The application uses SQLite for persistent storage of user accounts and weight entries. Users can create, view, update, and delete their measurements, while notification preferences are stored separately using SharedPreferences.

### Project Artefacts

The following files are included as supplementary portfolio materials:

- **Project Three App Code Design ZIP:** Complete Android Studio project, including the application source code, XML layouts, resources, and Gradle configuration.
- **Debug APK:** Installable debug build for demonstration purposes.
- **Application Launch Plan:** Project launch and distribution proposal.

---

## Development Reflection

### 1. Application Requirements and Goals

The primary goal of Daily Weight Tracker was to provide users with a straightforward way to record and monitor their weight measurements. The application was designed around the need for accessible personal record management, allowing users to maintain their own measurement histories without depending on a complicated tracking platform.

The principal requirements included account registration and authentication, persistent database storage, weight-entry management, and optional SMS notifications when a user reached their target weight. The application also needed to remain functional when users declined SMS permissions, ensuring that an optional feature would not restrict access to the main tracking functionality.

### 2. User Interface Design and User Needs

The application includes three principal screens: the login and account-registration screen, the weight-history screen, and the notification-settings screen. Each screen supports a distinct user requirement while keeping the application's navigation straightforward.

The login screen provides access to existing accounts and account creation. The weight-history screen allows users to record measurements and manage existing entries through editing and deletion controls. The notification-settings screen provides fields for configuring a recipient phone number and target weight, alongside information about SMS permissions.

The interface was designed with simplicity and readability in mind. Input fields, buttons, and measurement records were organised according to their respective functions. The notification feature was kept separate from the primary tracking interface so that users who did not require SMS functionality could continue using the application without unnecessary steps.

### 3. Coding Process and Development Strategies

I approached development by implementing the application's functionality in separate components. Java classes were used to manage authentication, database operations, weight-history functionality, and notification settings. XML resources defined the application's layouts, text content, and visual styling.

SQLite was used to maintain persistent records, while SharedPreferences stored notification settings associated with individual users. I also used Android's runtime permission mechanism to request SMS access when the user enabled notifications.

Developing and testing individual components before moving on to the next helped identify errors without having to troubleshoot the entire application simultaneously. This approach can be applied to future software projects by separating responsibilities, maintaining consistent naming conventions, documenting implementation decisions, and testing functionality throughout development.

### 4. Testing and Functionality

I tested the application on a physical Android device rather than relying exclusively on the Android Studio emulator. Testing covered account registration, login authentication, adding weight measurements, displaying records, editing entries, and deleting them.

I also verified that recorded measurements remained available after closing and restarting the application, demonstrating persistent database storage. SMS functionality was tested by configuring a recipient and target weight, granting SMS permission, and triggering goal-reached notifications. I subsequently denied SMS permission and verified that the application's primary features remained accessible.

Testing was important because a successful build alone does not establish that an application behaves as intended. Functional testing revealed whether individual operations worked correctly, whether information persisted between sessions, and whether optional permissions affected other features.

### 5. Challenges and Innovation

One of the challenges I encountered was testing the application on my computer. The Android emulator placed considerable demands on my available system resources and became unstable during use. I addressed this by connecting my physical Android device and using Android Debug Bridge (ADB) to install and launch the application directly.

I also encountered an Android SDK compatibility issue when the application initially required a newer Android version than the device supported. Adjusting the minimum SDK while retaining the existing compile and target SDK configuration allowed the application to run on the physical device. During final testing, I also corrected text-colour settings in the application theme to improve readability against light backgrounds.

These experiences reinforced the importance of considering hardware limitations, platform compatibility, and interface readability throughout mobile application development.

### 6. Most Successful Demonstration of Knowledge and Skills

I was particularly successful in implementing the application's database functionality and integrating it with the weight-history interface. The SQLite database supports account-specific records and the complete set of create, read, update, and delete operations.

Connecting these operations to the Android interface allowed users to manage their measurements directly while maintaining persistent records across application sessions. I also implemented optional SMS notifications with runtime permission handling, ensuring that the application continued to function when permission was denied.

This component demonstrated my ability to combine Java programming, database management, Android application architecture, and practical user requirements into a functional mobile application.

---

## Project Status

**Version 1.0 – Initial implementation completed.**

Developed as an educational project for SNHU CS-360. The application demonstrates mobile application development, database integration, user-centred interface design, and Android permission management.
