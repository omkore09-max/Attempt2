# MedAce — Flutter Android app

This repository is arranged as a standard Flutter project. The app entry point is `lib/main.dart`; dependencies are declared in `pubspec.yaml`.

## Create a new GitHub repository

1. On GitHub, create a **new empty repository** named `MedAce` (or another name). Do not add a README, license, or `.gitignore` during creation.
2. Download and unzip this package on a computer, or use GitHub's **Add file → Upload files** option.
3. Upload the **contents** of this folder, preserving the directory structure. In particular, upload `lib/main.dart`, `pubspec.yaml`, and `.github/workflows/android.yml`.
4. Commit the files to the `main` branch.
5. Open the repository's **Actions** tab. The Android workflow should run automatically.
6. When it succeeds, open that workflow run, find **Artifacts**, and download `medace-release-apk`.

## Project layout

```text
MedAce/
├── .github/
│   └── workflows/
│       └── android.yml
├── lib/
│   └── main.dart
├── pubspec.yaml
└── README.md
```

The workflow generates the Android platform scaffolding in the GitHub runner with `flutter create . --platforms=android`, installs dependencies, builds a release APK, and uploads it as a workflow artifact. You do not need to put `main.dart` in the repository root.

## Build locally

With Flutter installed:

```bash
flutter pub get
flutter run
```

## Scope

This is an offline educational starter app with the bundled notes, MCQs, flashcards and learning tools in `lib/main.dart`. It is not a complete medical textbook or a validated clinical decision-support system. The bundled question bank and drug reference are limited starter content. Clinical decisions must use current authoritative references and local protocols.

The workflow has been authored but not executed in this environment. Check the GitHub Actions log for any build error after the first push.
