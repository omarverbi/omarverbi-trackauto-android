name: Build TrackAuto Android APK

on:
  workflow_dispatch:
  push:
    branches: [ main ]

jobs:
  build-apk:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup Java 17 (Temurin)
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Setup Android SDK
        uses: android-actions/setup-android@v3

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Prepare Capacitor Android project if missing
        run: |
          if [ ! -d "android" ]; then
            npm init -y
            npm install @capacitor/core @capacitor/cli @capacitor/android
            mkdir -p www
            cp trackauto.html www/index.html
            cp trackauto.html www/trackauto.html
            cp manifest.json www/manifest.json
            cp sw.js www/sw.js
            npx cap init TrackAuto com.trackauto.app --web-dir=www
            npx cap add android
          else
            mkdir -p android/app/src/main/assets/www
            cp trackauto.html android/app/src/main/assets/www/trackauto.html
            cp manifest.json android/app/src/main/assets/www/manifest.json
            cp sw.js android/app/src/main/assets/www/sw.js
          fi

      - name: Ensure Gradle wrapper is executable
        run: |
          chmod +x android/gradlew

      - name: Build Debug APK
        run: |
          cd android
          ./gradlew assembleDebug --stacktrace

      - name: Upload APK Artifact
        uses: actions/upload-artifact@v4
        with:
          name: TrackAuto-Android-APK
          path: android/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error