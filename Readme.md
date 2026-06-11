# Canara Bank Display Controller

Android application developed in Java for controlling and managing Canara Bank display boards through an ESP32-based controller over Wi-Fi.

---

## Overview

Canara Bank Display Controller provides an efficient interface for updating display content, monitoring ESP32 connectivity, configuring device settings, and transmitting data to display boards in real time.

The application is designed for banking environments where quick and reliable display management is required.

---

## Features

### Authentication

* Secure login screen
* Authorized user access

### Display Content Management

* Manage multiple display text fields
* Real-time display updates
* Instant clear functionality
* Automatic content restoration

### Device Connectivity

* ESP32 connection monitoring
* Wi-Fi network status detection
* Quick access to Android Wi-Fi settings

### Device Configuration

* Configure ESP32 settings
* Update network credentials
* Manage communication parameters

### Test Display Functionality

* Send test patterns to display
* Verify display board operation

### Data Persistence

* SharedPreferences-based storage
* Automatic data recovery after app restart

### Network Communication

* HTTP communication using OkHttp
* Fast and reliable data transfer

---

## Technology Stack

### Frontend

* Android XML Layouts
* Material Design Components

### Backend

* Java

### Networking

* OkHttp

### Local Storage

* SharedPreferences

### Device Communication

* ESP32 Wi-Fi Controller

---

## Project Structure

```text
app/
├── src/main/java
│   ├── LoginActivity.java
│   ├── MainActivity.java
│   └── SettingsActivity.java
├── src/main/res
│   ├── layout
│   ├── drawable
│   └── values
├── AndroidManifest.xml
└── build.gradle.kts
```

---

## Requirements

* Android Studio
* Android SDK 24+
* Java 8+
* ESP32 Device
* Wi-Fi Connection

---

## Installation

### Clone Repository

```bash
git clone <repository-url>
```

### Open Project

1. Open Android Studio
2. Select **Open Existing Project**
3. Choose the project folder

### Build Project

```bash
./gradlew build
```

### Run Application

1. Connect an Android device or emulator
2. Click **Run** in Android Studio

---

## Usage

### Step 1

Launch the application and log in.

### Step 2

Connect your Android device to the ESP32 Wi-Fi network.

### Step 3

Verify connectivity status.

### Step 4

Enter display content in the provided fields.

### Step 5

Click **Send** to update the display board.

### Step 6

Use **Test Pattern** to verify display operation.

### Step 7

Configure device settings if required.

### Step 8

Use **Clear** to reset display content.

---

## Permissions Used

* INTERNET
* ACCESS_NETWORK_STATE
* ACCESS_WIFI_STATE

---

## Key Functionalities

* Real-time display updates
* ESP32 communication
* Wi-Fi configuration management
* Automatic data persistence
* Test display support
* User authentication

---

## Future Enhancements

* Multi-display support
* Cloud synchronization
* Remote monitoring dashboard
* Scheduled display updates
* Display templates and presets
* User role management

---

## Author

Developed for Canara Bank Display Management System.
