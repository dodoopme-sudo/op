# Contributing to React Native Boilerplate

First off, thank you for considering contributing to React Native Boilerplate! Contributions are what make the open-source community such an amazing place to learn, inspire, and create.

---

## 1. Code of Conduct

By participating in this project, you agree to abide by our [Code of Conduct](./CODE_OF_CONDUCT.md). Please report any unacceptable behavior to the project maintainers.

---

## 2. How Can I Contribute?

### Reporting Bugs

If you find a bug, please open an issue in the repository. Make sure to include:

- A clear, descriptive title.
- Steps to reproduce the issue.
- Your environment details (Node version, Expo SDK version, OS, simulator vs. physical device).
- Expected vs. actual behavior.
- Relevant logs or stack traces.

### Suggesting Enhancements

We welcome feature requests and enhancement suggestions! When suggesting, please:

- Explain why the enhancement would be useful to most users.
- Provide examples or mockups of the proposed feature if applicable.
- Point out potential technical challenges or alternatives.

### Submitting Pull Requests (PRs)

1. Fork the repository and create your branch from `master`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Implement your changes. Make sure to adhere to the coding guidelines below.
4. Run tests, linting, and formatting checks:
   ```bash
   npm run lint
   ```
   ```bash
   npm run format
   ```
   ```bash
   npm run test
   ```
5. Commit your changes using descriptive commit messages.
6. Push to your branch and open a Pull Request.

---

## 3. Development Guidelines

To maintain a high level of code quality, please adhere to these standards:

### Coding Standards & Guidelines

- **Strict TypeScript**: Never bypass typing rules. Use interfaces or types for all component props and functions.
- **Component Design**:
  - Keep components modular, focused, and reusable.
  - Follow the directory design: Keep routing files in `app/` simple and delegate UI details to `scenes/`.
- **Styling**:
  - Always use colors from the centralized theme system (`theme/colors.ts`) to support light and dark theme mode variations.
  - Avoid inline styling; use `StyleSheet.create` for styling declarations.
- **State Management**:
  - Use Redux Toolkit (`slices/`) for global shared application state.
  - Keep state localized inside components only when it is not shared with other views.
- **Testing**:
  - Write test files (using Jest and React Native Testing Library) for all new UI components. Place tests alongside the component file with a `.test.tsx` extension.

---

## 4. Pull Request Requirements

Before your PR can be merged, it must meet the following criteria:

1. All automated checks (Linting, formatting, tests) must pass successfully.
2. The code must not introduce deprecation warnings.
3. If your change changes UI appearance, please include screenshots or screen recordings showing the changes in both Light and Dark modes.
4. Clean up any debugging statements (`console.log`, debugger statements) before committing.
