# CI/CD Setup for Flutter Projects

This document provides a step-by-step guide to setting up the CI/CD (Continuous Integration/Continuous Deployment) pipeline for this Flutter project. This pipeline automates testing, building, and releasing the application.

## 1. Project Initialization

The project starts as a standard Flutter project created with `flutter create`.

```bash
flutter create your_project_name
```

This command scaffolds a standard Flutter project structure with `android`, `ios`, `lib`, `test`, and other directories.

## 2. Setting up for Automated Releases (semantic-release)

To automate the release process, we use `semantic-release`, a powerful Node.js tool. This is why you see Node.js-related files in this Flutter project.

### `package.json`

This file is the heart of any Node.js project. It lists the project's metadata and the dependencies required for our CI/CD process.

```json
{
    "devDependencies": {
        "@droidsolutions-oss/semantic-release-update-file": "^1.4.0",
        "@saithodev/semantic-release-backmerge": "^4.0.1",
        "@semantic-release/changelog": "^6.0.3",
        "@semantic-release/exec": "^6.0.3",
        "@semantic-release/git": "^10.0.1",
        "semantic-release": "^24.2.1",
        "semantic-release-pub": "^0.10.1"
    }
}
```

**`devDependencies`**: These are packages needed for development and build processes, but not for running the final application.

-   `@droidsolutions-oss/semantic-release-update-file`: A plugin to update files with the new version number.
-   `@saithodev/semantic-release-backmerge`: A plugin to automatically merge the release back into development branches.
-   `@semantic-release/changelog`: A plugin to generate a `CHANGELOG.md` file.
-   `@semantic-release/exec`: A plugin to execute shell commands.
-   `@semantic-release/git`: A plugin to commit release assets to the git repository.
-   `semantic-release`: The core `semantic-release` library.
-   `semantic-release-pub`: A plugin for publishing to a pub repository (though not fully configured here, it's available).

### `npm install`

After creating `package.json`, you need to run `npm install`. This command reads the `package.json` file and downloads all the listed `devDependencies` into the `node_modules` directory. It also creates a `package-lock.json` file, which ensures that the same versions of the dependencies are used every time, which is crucial for a stable CI/CD process.

### `.gitignore`

The `node_modules` directory can be very large and contains hundreds or thousands of files. It should **never** be committed to your git repository. The following line was added to the `.gitignore` file to prevent this:

```
node_modules/
```

## 3. Flutter Code Generation (`build_runner`)

### `pubspec.yaml`

This is the Flutter project's equivalent of `package.json`. It manages the project's Dart and Flutter dependencies.

```yaml
dev_dependencies:
  flutter_test:
    sdk: flutter
  flutter_lints: ^5.0.0
  build_runner: ^2.9.0
```

-   **`build_runner`**: This is a package that allows you to generate files. It's often used for tasks like code generation for JSON serialization, dependency injection, and more. In our workflow, we have a step to run `build_runner` to ensure any auto-generated files are up-to-date before building.

### `flutter pub get`

This command reads the `pubspec.yaml` file and downloads all the listed dependencies into a central cache on your system. It also creates a `pubspec.lock` file to lock down the versions of the dependencies.

## 4. Configuring Automated Releases (`.releaserc.json`)

This file configures the behavior of `semantic-release`.

```json
{
  "branches": [
    "main"
  ],
  "plugins": [
    "@semantic-release/commit-analyzer",
    "@semantic-release/release-notes-generator",
    [
      "@semantic-release/exec",
      {
        "prepareCmd": "flutter build apk --release && cp build/app/outputs/flutter-apk/app-release.apk build/app/outputs/flutter-apk/cicd-demo-${nextRelease.version}.apk"
      }
    ],
    [
      "@semantic-release/github",
      {
        "assets": [
          {
            "path": "build/app/outputs/flutter-apk/cicd-demo-*.apk",
            "label": "Android APK"
          }
        ],
        "successComment": false,
        "failComment": false,
        "releasedLabels": false
      }
    ]
  ]
}
```

-   **`branches`**: This specifies which branch to watch for releases. Here, it's `main`.
-   **`plugins`**: This is an array of plugins that `semantic-release` will use.
    -   `@semantic-release/commit-analyzer`: This plugin analyzes your commit messages to determine the next version number (major, minor, or patch).
    -   `@semantic-release/release-notes-generator`: This plugin generates release notes based on the commit messages.
    -   `@semantic-release/exec`: This plugin allows you to run shell commands.
        -   `prepareCmd`: This command is run before a release is published. Here, it builds the Android APK and renames it to include the version number.
    -   `@semantic-release/github`: This plugin integrates with GitHub to create a GitHub Release and upload assets.
        -   `assets`: This specifies which files to upload as release assets. Here, it's the generated APK.

## 5. The CI/CD Workflow (`.github/workflows/dart.yml`)

This file defines the GitHub Actions workflow.

```yaml
name: Flutter CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable

      - name: Flutter pub get
        run: flutter pub get

      - name: Analyze
        run: flutter analyze

      - name: Run tests
        run: flutter test

      - name: Build APK
        run: flutter build apk --release

  release:
    name: Release
    permissions:
      contents: write
      id-token: write
      attestations: write
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "lts/*"
          cache: 'npm'

      - name: Set up Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable
          flutter-version: 3.35.2
          cache: true

      - name: Cache Gradle
        uses: burrunan/gradle-cache-action@v3
        with:
          build-root-directory: ${{ github.workspace }}/android

      - name: Install dependencies
        run: npm i

      - name: Get dependencies
        run: flutter pub get

      - name: Generate code files
        run: dart run build_runner build --delete-conflicting-outputs

      - name: Semantic Release
        uses: cycjimmy/semantic-release-action@v4
        id: semantic
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}

      - name: Attest
        if: steps.semantic.outputs.new_release_published == 'true'
        uses: actions/attest-build-provenance@v2
        with:
          subject-path: build/app/outputs/flutter-apk/cicd-demo-*.apk
```

-   **`name`**: The name of the workflow.
-   **`on`**: Specifies the events that trigger the workflow. Here, it's a `push` or `pull_request` to the `main` branch.
-   **`jobs`**: The workflow is divided into jobs.
    -   **`build` job**: This job runs on every push and pull request to ensure the code is healthy. It checks out the code, sets up Flutter, runs `flutter analyze` and `flutter test`, and builds an APK.
    -   **`release` job**: This job is responsible for creating a new release.
        -   **`permissions`**: Grants necessary permissions for creating releases and attestations.
        -   **`steps`**:
            -   `Setup Java`, `Setup Node.js`, `Set up Flutter`: These steps set up the necessary environments.
            -   `Cache Gradle`, `cache: 'npm'`, `cache: true`: These options speed up the workflow by caching dependencies.
            -   `Install dependencies`: Runs `npm install`.
            -   `Get dependencies`: Runs `flutter pub get`.
            -   `Generate code files`: Runs `build_runner`.
            -   `Semantic Release`: This is the core step that runs `semantic-release` to automate the release.
            -   `Attest`: This step generates a provenance attestation for the build, which is a security best practice.

## 6. The CI/CD Process in Action

### Triggering the Workflow

Every time you push a commit to the `main` branch, the GitHub Actions workflow is triggered.

### Conventional Commits

For `semantic-release` to work its magic, your commit messages **must** follow the [Conventional Commits specification](https://www.conventionalcommits.org/).

-   **`feat:`**: for a new feature. This will trigger a **minor** version bump (e.g., 1.2.0 to 1.3.0).
-   **`fix:`**: for a bug fix. This will trigger a **patch** version bump (e.g., 1.2.0 to 1.2.1).
-   **`BREAKING CHANGE:`**: in the commit body for a breaking change. This will trigger a **major** version bump (e.g., 1.2.0 to 2.0.0).
-   Other types like `chore:`, `docs:`, `style:`, `refactor:`, `test:` are also used, but they do not trigger a release.

**Example Commits:**

```bash
git commit -m "feat: add user profile page"
git commit -m "fix: correct spelling on login button"
git commit -m "chore: update documentation"
```

### Automated Release

If your push to `main` contains `feat` or `fix` commits, the `release` job will:
1.  Determine the new version number.
2.  Generate release notes from your commit messages.
3.  Build the Android APK.
4.  Create a new GitHub Release with the version number, release notes, and the APK attached as a downloadable file.

This entire process is automated, ensuring consistent and reliable releases.
