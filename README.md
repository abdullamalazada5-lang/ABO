name: Build APK v40
on: [push, workflow_dispatch]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Unzip Latest APK Project
        run: |
          ZIP_FILE=$(ls -v *.zip 2>/dev/null | tail -n 1)
          if [ -z "$ZIP_FILE" ]; then
            echo "No zip file found!"
            exit 1
          fi
          echo "Using $ZIP_FILE"
          unzip -o "$ZIP_FILE" -x ".github/*"

      - uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: Build Debug APK
        run: |
          gradle assembleDebug --no-daemon
          cp app/build/outputs/apk/debug/app-debug.apk Aqarat-Roya-v40.apk
          ls -lh Aqarat-Roya-v40.apk

      - uses: actions/upload-artifact@v4
        with:
          name: Aqarat-Roya-v40-APK
          path: Aqarat-Roya-v40.apk
          if-no-files-found: error

