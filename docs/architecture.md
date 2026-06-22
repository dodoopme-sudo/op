# Architecture & Core Design Patterns

This document details the architectural decisions, structural systems, and core design patterns of the React Native Boilerplate.

---

## 1. Technical Stack Overview

The boilerplate is built on the following foundational modern technologies:

- **Expo SDK 54**: Provides a modern, managed workflow using the **New Architecture** (Fabric/TurboModules) enabled by default for native performance.
- **React 19.1 & React Native 0.81.4**: Employs the latest rendering lifecycle engine.
- **TypeScript**: Configured with strict compiler rules (`tsconfig.json`) to enforce type safety.
- **Expo Router v6**: Implements file-based navigation, mapping directories directly to app screens.
- **Redux Toolkit**: Centralized global state management built for clean hooks usage.

---

## 2. File-Based Routing (Expo Router)

The navigation scheme maps files in the `app/` folder into route contexts.
To preserve clean separation of concerns, routing files are kept strictly structural. They delegate UI composition and view implementation to the `scenes/` folder.

```mermaid
graph TD
    AppDir[app/ Router Entry] --> Layout[app/_layout.tsx]
    Layout --> MainGroup[app/main/_layout.tsx Drawer]
    MainGroup --> TabGroup[app/main/tabs/_layout.tsx Tabs]
    TabGroup --> HomeTab[Home Screen Route]
    TabGroup --> ProfileTab[Profile Screen Route]
    HomeTab --> HomeScene[scenes/home/Home.tsx]
    ProfileTab --> ProfileScene[scenes/profile/Profile.tsx]
```

### Layout Wrapping

Global state, React context providers, and asset loaders (fonts, splash screens) are initialized in the root layout file:

- [app/\_layout.tsx](file:///d:/coding%20experiment/react-native-boilerplate-main/app/_layout.tsx): Mounts the main providers (Redux, Theme, SafeArea) and loads fonts before resolving the stack.

---

## 3. Global State (Redux Toolkit)

The boilerplate leverages `@reduxjs/toolkit` and `react-redux` for state management, following the **Slice pattern**.

### Setup Flow

1. **Redux Store**: Initialized in `utils/store.ts`. It registers all slices and applies conditional middleware (e.g., `redux-logger` is automatically included in development).
2. **Slices**: State segments are written in `slices/`.
   - `slices/app.slice.ts`: Manages global configurations (e.g., active color mode).
3. **Consumption Hooks**:
   - `useAppSlice`: Custom hook configured to dispatch slice actions and fetch selector state, keeping components clean of raw Redux details.

```text
Component --> Hook (useAppSlice) --> Dispatch Action --> Reducer updates Store --> Component Renders New State
```

---

## 4. Automatic Theme & Styling System

The project avoids hardcoded styles by utilizing a design system token mapper.

- **Centralized Colors (`theme/colors.ts`)**: Defines distinct light and dark schemes.
- **Theme Adapter (`hooks/useColorScheme.ts`)**: Resolves the user's OS preference (`Appearance.getColorScheme()`) and keeps the app scheme in sync.
- **Component styling implementation**:

  ```typescript
  import { StyleSheet } from 'react-native';
  import { colors } from '@/theme';
  import { useColorScheme } from '@/hooks';

  function ExampleComponent() {
    const { isDark } = useColorScheme();
    const activeColor = isDark ? colors.dark.text : colors.light.text;
    // ...
  }
  ```

---

## 5. Environment Variables & Configuration

This project manages environment configs securely using **dotenvx** combined with Expo's dynamic configuration file (`app.config.ts`).

### dotenxv & Security Architecture

Expo's default `EXPO_PUBLIC_` prefix puts environment variables directly in client JS bundles. To prevent accidental leakage of sensitive keys, this project handles variables securely via EAS secrets and local configurations:

- Local env variables are stored in `.env.dev` and `.env.prod`.
- The configuration loader ([app.config.ts](file:///d:/coding%20experiment/react-native-boilerplate-main/app.config.ts)) injects these values dynamically during build/development into the Expo config `extra` context.
- Components or services pull configs through a single schema mapping file ([utils/config.ts](file:///d:/coding%20experiment/react-native-boilerplate-main/utils/config.ts)).
