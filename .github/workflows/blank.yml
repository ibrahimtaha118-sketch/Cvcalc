
name: Build Android APK

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    env:
      ANDROID_HOME: /usr/local/lib/android/sdk
      ANDROID_SDK_ROOT: /usr/local/lib/android/sdk

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Extract project
        run: |
          unzip -o BiomedicalCVCalculator-Android-Project.zip -d source

      - name: Locate and build project
        run: |
          PROJECT_FILE=$(find source -name settings.gradle -o -name settings.gradle.kts | head -1)

          if [ -z "$PROJECT_FILE" ]; then
            echo "Android project folder not found"
            find source -maxdepth 4 -type f
            exit 1
          fi

          PROJECT_DIR=$(dirname "$PROJECT_FILE")
          cd "$PROJECT_DIR"

          if [ -f gradlew ]; then
            chmod +x gradlew
            ./gradlew assembleDebug
          else
            gradle assembleDebug
          fi

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Biomedical-CV-Calculator-APK
          path: source/**/build/outputs/apk/debug/*.apk
          if-no-files-found: error
