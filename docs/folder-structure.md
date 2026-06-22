# Folder Structure

This document describes the directory layout and folder architecture of the React Native Boilerplate. The project is organized to promote modularity, clear separation of concerns, and ease of scaling.

## Directory Tree

Below is an overview of the key directories and files:

```text
react-native-boilerplate/
├── .github/                 # GitHub CI/CD workflows (e.g., EAS preview channels)
├── app/                     # Expo Router file-based pages (minimal logic)
│   ├── (main)/              # Main application screens group
│   │   └── (tabs)/          # Tab navigation directory
│   ├── +not-found.tsx       # Fallback 404 screen
│   ├── _layout.tsx          # Root layout and global providers configuration
│   └── index.tsx            # Initial entry router page
├── assets/                  # Static assets
│   ├── fonts/               # Custom Fonts (e.g. Open Sans)
│   └── images/              # App images and logos
├── components/              # Shared UI components
│   ├── elements/            # Atomic/Primitive UI components (Buttons, Image, etc.)
│   └── layouts/             # Compound layout structures (Drawer, BottomSheet contents)
├── docs/                    # Package documentation and media assets
│   └── assets/              # Banners and demo animations
├── hooks/                   # Custom application hooks (theme, persistence, keyboard)
├── providers/               # Global React Context providers (Redux, SafeArea, etc.)
├── scenes/                  # Screen-level visual layouts and primary logic
│   ├── details/             # Details screen implementation
│   ├── home/                # Home screen implementation
│   └── profile/             # Profile screen implementation
├── services/                # API and external integrations
├── slices/                  # Redux Toolkit state slices
├── theme/                   # Aesthetic design tokens (colors, font styles, images configuration)
├── types/                   # TypeScript interfaces and declarations
└── utils/                   # Shared utility tools (device info, store configuration, environment config)
```

---

## Directory Roles and Responsibilities

### `app/`

This folder is the entry point for **Expo Router v6**. It defines the routing paths. To keep the project clean, file-based routing files in `app/` are kept minimal. They import and render screen components from the `scenes/` folder rather than implementing visual structures directly.

### `components/`

Contains reusable components divided into:

- **`elements/`**: Low-level UI primitives (e.g., `Button`, `GradientButton`, custom `Image`, `BottomSheet`). These are highly customizable and form the design system.
- **`layouts/`**: Compound layout structures like header titles, navigation left elements, and side drawer/bottom sheet contents.

### `scenes/`

Contains screen-level components (sometimes called "pages"). Each screen directory (e.g., `home/`, `profile/`) has its core React components and styles. This separation prevents the `app/` folder from growing too complex and localizes screen-specific logic.

### `hooks/`

Contains custom React hooks reused across the project:

- `useColorScheme.ts`: Automatically handles dark/light theme colors for mobile/web.
- `useDataPersist.ts`: Standard interface to persist data locally (via AsyncStorage).
- `useKeyboard.ts`: Tracks key dimensions and visibility of the software keyboard.

### `slices/`

Houses Redux Toolkit state slices. For example, `app.slice.ts` manages core application states (like theme mode or drawer toggle). Redux Toolkit is the centralized store manager.

### `services/`

Handles API calls, external API integrations, and transformations. For example, `user.service.ts` queries user endpoints. Components must never invoke HTTP requests directly; they must delegate to services.

### `theme/`

Manages the visual design tokens:

- `colors.ts`: Defines light/dark color mappings.
- `fonts.ts`: Handles custom font registrations.
- `images.ts`: Centralizes references to local images.
- `index.ts`: Exports styling system properties.

### `types/`

Declares TypeScript typings and model interfaces for consistent type check compilation.

### `utils/`

Standard utility helpers:

- `config.ts`: Safe retrieval of environment configuration values.
- `deviceInfo.ts`: Helper constants (like OS checking, screen height/width).
- `store.ts`: Redux Store initialization.
