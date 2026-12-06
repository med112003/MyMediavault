
name: Build My Media Vault APK

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract project
        run: |
          unzip -q MyMediaVault_Android_Project.zip -d extracted
          ls -la extracted

      - name: Build APK
        run: |
          gradle -p extracted/MyMediaVault assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: MyMediaVault-APK
          path: extracted/MyMediaVault/app/build/outputs/apk/debug/*.apk
# MyMediavault
