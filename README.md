# malu-dalal
Malu Dalal Offline Expense Tracke
name: Build Android APK
on:
  workflow_dispatch:
  push:
    branches: [main]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.24.5'
          channel: stable
      - run: unzip -q "malu_dalal_source (2).zip"
      - name: Build APK
        working-directory: malu_dalal
        shell: bash
        run: |
          flutter create --platforms=android --org com.maludalal --project-name app .
          sed -i 's/android:label="[^"]*"/android:label="মালু দালাল"/' android/app/src/main/AndroidManifest.xml
          flutter pub get
          flutter build apk --release 2>&1 | tee log.txt
      - name: Show error
        if: failure()
        run: |
          msg=$(grep -E -A6 'lib/.*Error|^e:|What went wrong' malu_dalal/log.txt | head -c 3500 | sed 's/%/%25/g' | awk '{printf "%s%%0A", $0}')
          echo "::error::$msg"
      - uses: actions/upload-artifact@v4
        with:
          name: malu-dalal-apk
          path: malu_dalal/build/app/outputs/flutter-apk/app-release.apk
