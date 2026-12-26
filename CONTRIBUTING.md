# Contributing to MyRecipeApp-Compose

Thank you for your interest in contributing to **MyRecipeApp-Compose**.

## Prerequisites

- JDK 11+
- Android SDK 36

## Workflow

1. Fork the repository and create a branch from `main` (e.g. `feat/your-feature` or `fix/your-bug`).
2. Never commit `local.properties`, keystores, or build artifacts.
3. Run verification checks before opening a pull request (use `.\gradlew.bat` on Windows PowerShell):

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
./gradlew lintDebug
```

## Pull Requests

- Complete the PR template and attach screenshots for UI changes.
- Keep diffs focused with LF line endings.
