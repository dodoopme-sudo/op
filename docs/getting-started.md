# Getting Started

This guide walks you through setting up, running, and developing with the React Native Boilerplate locally.

---

## 1. Prerequisites

Before starting, make sure you have the following installed on your system:

- **Node.js**: `v20.x` or higher.
- **npm** or **Yarn**: For dependency management.
- **Expo CLI**: Installs automatically as a dependency of the project.
- **EAS CLI** (Optional, for EAS builds): `npm install -g eas-cli`.

### iOS Development Requirements

- A macOS machine.
- **Xcode** (installed from App Store).
- CocoaPods (`sudo gem install cocoapods`).

### Android Development Requirements

- **Android Studio** (for Android Emulator and SDK platforms).
- Android SDK configurations (ensure `ANDROID_HOME` is set in your environment variables).
- JDK 17 (required for Expo Gradle builds).

---

## 2. Local Setup

### Step 1: Install Dependencies

Clone the repository and run:

```bash
npm install
```

### Step 2: Configure Environment Variables

Copy the development template environment file:

```bash
cp .env.dev.example .env.dev
```

Open `.env.dev` and update the placeholders:

- Set `EXPO_SLUG` and `EXPO_PROJECT_ID` with your personal Expo project credentials.
- Set `API_URL` to point to your development backend server.

---

## 3. Development Commands

Use the following scripts in `package.json` to spin up the local development environment:

### Run Development Servers

- **Start All Platforms**:
  ```bash
  npm run dev
  ```
  Starts the Expo Metro bundler, clearing cache. Press `a` for Android, `i` for iOS, or `w` for Web.
- **Start iOS Only**:
  ```bash
  npm run dev:ios
  ```
- **Start Android Only**:
  ```bash
  npm run dev:android
  ```
- **Start Web Only**:
  ```bash
  npm run dev:web
  ```

### Configuration Debugging

- **Check Configuration**: Verify environment variables and configuration properties that will be loaded into the bundle:
  ```bash
  npm run dev:config:public
  ```
- **Expo Doctor**: Perform health checks on installed package dependencies and general configuration status:
  ```bash
  npm run dev:doctor
  ```

---

## 4. Code Quality & Testing

This project runs pre-commit hooks to keep code formatting, linting, and testing clean.

### Run Code Checkers Manually

- **ESLint Linting**: Scan code for styling issues and code standard violations:
  ```bash
  npm run lint
  ```
- **Prettier Code Formatting**: Format all files:
  ```bash
  npm run format
  ```
- **Unit Testing (Jest)**: Run unit tests:
  ```bash
  npm run test
  ```
- **Test Watch Mode**: Run tests continuously during code changes:
  ```bash
  npm run test:watch
  ```
