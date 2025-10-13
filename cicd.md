# CI/CD for a New Flutter Project: A Step-by-Step Guide

This document explains how to set up a basic CI/CD pipeline for a brand-new Flutter project using GitHub Actions.

## What is CI/CD and Why Use It?

**CI/CD** stands for:
- **Continuous Integration (CI):** The practice of frequently merging all developers' code changes into a central repository. After each merge, an automated build and automated tests are run.
- **Continuous Delivery (CD):** The practice of automatically releasing the application to a testing or production environment after it passes the CI stage.

**For a beginner, think of it like this:**

- **Why (The Problem):** Imagine you and a friend are working on the same project. You make a change that works on your computer, but when your friend pulls your code, it breaks the app for them. Or worse, you accidentally introduce a bug right before you need to release the app.
- **When (The Solution):** CI/CD acts as an automated, impartial robot that steps in *every time* you push new code. It takes the code, tries to build it, and runs all the tests you've written.
- **The Benefit:**
    1.  **Catch Errors Early:** The robot immediately tells you if your change broke something.
    2.  **Consistency:** It runs the same checks every single time, so nothing is forgotten.
    3.  **Confidence:** You can be more confident that the code in your main branch actually works.
    4.  **Automation:** It saves you from manually running tests and builds every time.

We will use **GitHub Actions** because it's integrated directly into GitHub and is very popular for Flutter projects.

---

## Step-by-Step Setup

This section covers basic **Continuous Integration (CI)** to automatically test your code.

### Prerequisites

1.  You have created a new Flutter project on your local machine.
2.  You have created a new repository on GitHub.
3.  You have pushed your new Flutter project to that GitHub repository.

---

### Step 1: Create the Workflow Directory and File

GitHub Actions are defined by special files called "workflow files". GitHub automatically looks for these files in a specific directory within your project.

1.  In the root of your project, create a new directory named `.github`.
2.  Inside `.github`, create another directory named `workflows`.
3.  Inside `.github/workflows`, create a new file. You can name it anything, but `build.yml` or `main.yml` are common choices.

Your project structure should now look like this:

```
your_flutter_project/
├── .github/
│   └── workflows/
│       └── main.yml
├── lib/
├── test/
└── pubspec.yaml
... and other flutter files
```

### Step 2: Define the Basic Workflow

Open the `main.yml` file you just created and add the following code. We will explain what each part does below.

```yaml
# The name of your workflow. This is what will be displayed on GitHub's "Actions" tab.
name: Build and Test

# This section defines WHEN the workflow should run.
on:
  # Run on every push to the "main" branch
  push:
    branches: [ main ]
  # Also run on every pull request that targets the "main" branch
  pull_request:
    branches: [ main ]

# This section defines the actual work to be done.
jobs:
  # We are defining a single job called "build".
  build:
    # This specifies the type of virtual machine to run the job on. 
    # "ubuntu-latest" is a standard and reliable choice.
    runs-on: ubuntu-latest

    # These are the individual steps the job will execute in order.
    steps:
      # Step 1: Check out your code
      # This action downloads your repository's code onto the virtual machine.
      - name: Checkout code
        uses: actions/checkout@v4

      # Step 2: Set up the Flutter environment
      # This action installs the Flutter SDK on the virtual machine.
      - name: Setup Flutter
        uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.22.0' # Specify the Flutter version you use
          channel: 'stable'

      # Step 3: Get dependencies
      # This runs the `flutter pub get` command to download all the packages
      # your project needs (defined in pubspec.yaml).
      - name: Get dependencies
        run: flutter pub get

      # Step 4: Analyze the code
      # This runs `flutter analyze` to check for any static analysis issues,
      # like programming errors or style violations. It's a great first line of defense.
      - name: Analyze project
        run: flutter analyze

      # Step 5: Run tests
      # This runs all the automated tests you have written in your "test" folder.
      # This is the most critical step to ensure your changes didn't break anything.
      - name: Run tests
        run: flutter test
```

### Step 3: Commit and Push Your Workflow File

The `main.yml` file is just like any other piece of code in your project. You need to save it, commit it, and push it to your GitHub repository.

```bash
# Add the new file to git
git add .github/workflows/main.yml

# Commit the file
git commit -m "feat: Add initial CI workflow"

# Push it to GitHub
git push
```

### Step 4: See It in Action!

1.  Go to your project's repository on GitHub.
2.  Click on the **"Actions"** tab near the top.
3.  You will see your "Build and Test" workflow listed. Since you just pushed a commit, it should be running or have just finished.

-   A **green checkmark** ✅ means all the steps (dependencies, analysis, tests) passed successfully!
-   A **red X** ❌ means one of the steps failed. You can click on the workflow run, then click on the failed job (e.g., "build") to see the logs and find out exactly which command failed and why.

---

## Advanced: Automated Releases with `semantic-release`

This section explains the **Continuous Delivery (CD)** part of the process, which is used to create automated releases.

### The Big Picture: The Rulebook and the Worker

Think of it this way:
-   **`.releaserc.json`** is the **Rulebook**. It defines *how* a release should be created.
-   **`.github/workflows/build_and_release.yml`** is the **Automated Worker**. It's the process that runs, picks up the rulebook, and does the actual work.

### 1. `.releaserc.json` (The Rulebook)

This is the configuration file for a tool called **`semantic-release`**. Its purpose is to automate the entire release process based on your commit messages.

#### Detailed Code Explanation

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
        "prepareCmd": "flutter build apk --release && cp build/app/outputs/flutter-apk/app-release.apk build/app/outputs/flutter-apk/namma-wallet-${nextRelease.version}.apk"
      }
    ],
    [
      "@semantic-release/github",
      {
        "assets": [
          {
            "path": "build/app/outputs/flutter-apk/namma-wallet-*.apk",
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

- **`"branches": ["main"]`**: This tells `semantic-release` to ONLY create releases from the `main` branch. It will ignore commits on all other branches.

- **`"plugins": [...]`**: This is an array of plugins that `semantic-release` will execute in order.

    - **`"@semantic-release/commit-analyzer"`**: **(Step 1)** This plugin analyzes all the new commit messages since the last release. It looks for keywords like `feat:`, `fix:`, `perf:`, or `BREAKING CHANGE:` to automatically decide if the next version should be a major, minor, or patch update.

    - **`"@semantic-release/release-notes-generator"`**: **(Step 2)** This plugin takes the same commit messages and uses them to generate nicely formatted release notes (a changelog) for the new version.

    - **`["@semantic-release/exec", { ... }]`**: **(Step 3)** This plugin executes any shell command you give it.
        - **`"prepareCmd": "..."`**: This command runs *before* the release is officially published. In this project, it does two things:
            1.  `flutter build apk --release`: Builds the release version of the Android APK.
            2.  `&& cp ...`: After the build succeeds, it copies and renames the generic `app-release.apk` to a new file that includes the version number, like `namma-wallet-1.2.3.apk`. The `${nextRelease.version}` is a special variable provided by `semantic-release`.

    - **`["@semantic-release/github", { ... }]`**: **(Step 4)** This plugin handles all the communication with GitHub.
        - **`"assets": [...]`**: This tells the plugin to find the versioned APK file from the previous step and upload it as a downloadable file to the GitHub Release page.
        - **`"label": "Android APK"`**: This gives the uploaded file a clean, readable name on the release page.

### 2. `.github/workflows/build_and_release.yml` (The Worker)

This GitHub Actions workflow file defines the job that executes the release process.

#### Detailed Code Explanation

```yaml
# A friendly name for the workflow, which you see on the Actions tab.
name: Release

# Defines the trigger for the workflow.
on:
  workflow_dispatch:
# This special trigger means the workflow only runs when someone manually
# clicks the "Run workflow" button on GitHub. It is not automatic.

jobs:
  release:
    name: Release
    # Grants special permissions to this job so it can create releases.
    permissions:
      contents: write
      id-token: write
      attestations: write
    # Specifies the job will run on a virtual machine using Ubuntu Linux.
    runs-on: ubuntu-latest
    # A sequence of commands to be executed in order.
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        # Downloads your project code into the virtual machine.

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
        # Installs Java, which is required by Gradle for building the Android app.

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "lts/*"
          cache: 'npm'
        # Installs Node.js, which is required to run the semantic-release tool.

      - name: Set up Flutter
        uses: subosito/flutter-action@v2
        with:
          channel: stable
          flutter-version: 3.35.2
          cache: true
        # Installs the specific version of the Flutter SDK needed for this project.

      - name: Cache Gradle
        uses: burrunan/gradle-cache-action@v3
        with:
          build-root-directory: ${{ github.workspace }}/android
        # Speeds up future builds by saving (caching) Android build system files.

      - name: Install dependencies
        run: npm i
        # Installs semantic-release and all its plugins from the package.json file.

      - name: Get dependencies
        run: flutter pub get
        # Installs the app's Dart packages from the pubspec.yaml file.

      - name: Generate code files
        run: dart run build_runner build --delete-conflicting-outputs
        # Runs Dart's build_runner for any code generation tasks.

      - name: Semantic Release
        uses: cycjimmy/semantic-release-action@v4
        id: semantic
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        # This is the main step. It runs the semantic-release tool, which then
        # reads the .releaserc.json "rulebook" and performs the automated release.

      - name: Attest
        if: steps.semantic.outputs.new_release_published == 'true'
        uses: actions/attest-build-provenance@v2
        with:
          subject-path: build/app/outputs/flutter-apk/namma-wallet-*.apk
        # This is a security step. The `if` condition ensures it only runs if the
        # previous step actually created a new release. It then generates a secure
        # "attestation" that proves exactly how and where the APK was built.
```

### How They Work Together: The Full Story

1.  Developers push code to the `main` branch using conventional commit messages (`feat:`, `fix:`, etc.).
2.  When ready to release, a developer goes to the GitHub "Actions" tab and runs the "Release" workflow.
3.  The workflow starts the `semantic-release` tool.
4.  The tool analyzes the commits since the last release, determines the new version, builds the app, and publishes a complete, new release to GitHub—all without any further human intervention.
