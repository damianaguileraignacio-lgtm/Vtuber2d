name: Crear APK
on:
  workflow_dispatch:
  push:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: unzip -q ./*.zip
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: android-actions/setup-android@v3
      - uses: gradle/actions/setup-gradle@v3
        with: { gradle-version: 8.7 }
      - run: cd vtuber2d && gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: vtuber2d-apk
          path: vtuber2d/app/build/outputs/apk/debug/app-debug.apk
