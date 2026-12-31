# 🚀 Web Compiler

<p align="center">
  <strong>A mobile IDE for writing, editing, and previewing HTML, CSS & JavaScript.</strong>
</p>


<p align="center">
  Build and experiment with web code directly from your Android device.
</p>


<p align="center">
  <a href="https://github.com/Madhukar2006/WebCompiler">
    <img src="https://img.shields.io/badge/💻_Source_Code-GitHub-181717?style=for-the-badge&logo=github" alt="Source Code">
  </a>
</p>


<p align="center">
  <img src="https://img.shields.io/github/stars/Madhukar2006/WebCompiler?style=flat-square" alt="GitHub Stars">
  <img src="https://img.shields.io/github/forks/Madhukar2006/WebCompiler?style=flat-square" alt="GitHub Forks">
  <img src="https://img.shields.io/github/last-commit/Madhukar2006/WebCompiler?style=flat-square" alt="Last Commit">
  <img src="https://img.shields.io/github/repo-size/Madhukar2006/WebCompiler?style=flat-square" alt="Repository Size">
</p>
  

---


## 📱 About

**Web Compiler** is an Android application that brings a lightweight web-development environment to mobile devices.

The app allows users to write HTML, CSS, and JavaScript, then preview their code directly inside the application.

It is designed for developers, students, and learners who want to experiment with web development without needing a desktop computer.

### 💡 The idea

> **A small web-development environment that fits in your pocket.**

Write code → Run it → Preview the result.

All from Android.

---

## ✨ Features

### 💻 Web Code Editor

Write and edit:

- 🌐 HTML
- 🎨 CSS
- ⚡ JavaScript

### 👀 Live Preview

Run your web code and instantly view the resulting webpage inside the application.

### 📱 Mobile-First Experience

The interface is designed specifically for Android screens, making coding and previewing possible on mobile devices.

### 🧩 Multi-Language Workflow

Work with HTML, CSS, and JavaScript in a single application.

### ⚡ Quick Run

Execute your code directly from the editor and switch between coding and previewing without leaving the app.

### 🎨 Developer-Friendly UI

The application provides a simple interface focused on:

- Code editing
- Previewing
- Navigation
- Quick actions

### 🌐 Offline-Friendly Development

Basic HTML, CSS, and JavaScript experimentation can be performed locally without requiring a remote development environment.

---

## 📸 Screenshots

### 💻 HTML Editor

<p align="center">
  <img src="./screenshots/html-editor.png" width="300" alt="HTML Editor">
</p>

### 🌐 Live Preview

<p align="center">
  <img src="./screenshots/live-preview.png" width="300" alt="Live Preview">
</p>

### 👤 Example Webpage

<p align="center">
  <img src="./screenshots/example-page.png" width="300" alt="Example Webpage">
</p>

> Place your screenshots inside a `screenshots` folder using the filenames above.
 
---

## 🎬 How It Works

```text
             ┌────────────────────┐
             │    Open WebCompiler│
             └──────────┬─────────┘
                        │
                        ▼
              ┌─────────────────┐
              │   Write HTML    │
              │      Code       │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   Add CSS &     │
              │   JavaScript    │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │    Run Code     │
              └────────┬────────┘
                       │
                       ▼
              ┌─────────────────┐
              │   Live Preview  │
              └─────────────────┘

## Build from source

1. Open the project root in Android Studio and let Gradle sync finish.
2. Connect an Android device with USB debugging enabled, or start an emulator.
3. Run the `app` configuration, or build a debug APK from the terminal:

```bash
./gradlew assembleDebug
```

On Windows use `gradlew.bat assembleDebug`. The debug APK is generated under `app/build/outputs/apk/debug/`.
