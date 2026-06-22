# Deployment & CI/CD Pipeline

This guide outlines the deployment options, EAS Build system setup, web export options, and GitHub Actions automation.

---

## 1. EAS Build Configuration

The project is pre-configured with **Expo Application Services (EAS)** for building and deploying binaries. Configuration is defined in [eas.json](file:///d:/coding%20experiment/react-native-boilerplate-main/eas.json).

### Build Profiles

- **`development`**:
  - Builds a custom development client (includes the Expo development tools overlay).
  - Used for daily development and debugging on real devices or simulators.
- **`preview`**:
  - Creates a release-like build containing your updates, optimized for QA and stakeholders.
- **`production`**:
  - Creates the final release build (ready for submission to the Apple App Store or Google Play Store).

---

## 2. Managing Environment Secrets in EAS

Because we avoid the `EXPO_PUBLIC_` prefix to protect sensitive variables, you must sync environment values with the EAS build servers.

### Sync Variables with EAS

Push variables from your local `.env.dev` (or production variables) to EAS environment secrets:

```bash
npm run dev:secret:push
```

Verify that all secrets are correctly uploaded to your project dashboard:

```bash
npm run dev:secret:list
```

---

## 3. Building Binaries

### Build Mobile Binaries via EAS CLI

To trigger cloud builds for development testing:

```bash
npm run dev:build:mobile
```

This script uploads environment secrets and runs `eas build --profile development`.

---

## 4. Web Export & Deploy

This project supports running as a static website on web browsers.

### Local Web Testing

1. Build the static bundle (exported to `dist/` directory):
   ```bash
   npm run dev:build:web
   ```
2. Run a local web server to verify output:
   ```bash
   npm run dev:serve:web
   ```

### Deploying Web App to EAS Hosting

Build and deploy the web bundle directly to Expo EAS Hosting:

```bash
npm run dev:deploy:web
```

---

## 5. Automated Previews (GitHub Actions CI/CD)

The project includes GitHub workflows that automate preview builds when pull requests are created or updated.

### Preview Workflow (`.github/workflows/preview.yml`)

- Triggered automatically on open Pull Requests.
- Uses `expo-github-action` to create an interactive QR code/link in the pull request comments.
- Allows QA engineers to immediately scan and test features on physical devices without downloading or installing manual builds.

### Setting Up GitHub Action Authentication

To enable this workflow:

1. Log in to your [Expo Account](https://expo.dev) and generate an access token.
2. In your GitHub repository, navigate to **Settings** -> **Secrets and variables** -> **Actions**.
3. Create a new repository secret:
   - Name: `EXPO_TOKEN`
   - Value: (Paste your generated Expo Access Token)
4. Ensure `projectId`, `slug`, and `owner` in your [app.json](file:///d:/coding%20experiment/react-native-boilerplate-main/app.json) are updated with your credentials.
5. Push changes to GitHub. The workflow will run automatically.
