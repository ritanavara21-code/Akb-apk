# Akb-apkname: APK
on:
  push:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'
      - run: |
          unzip -o app.zip -d project
          cd project
          gradle assembleDebug
          cp app/build/outputs/apk/debug/app-debug.apk ../akb.apk
      - run: gh release create "v${{ github.run_number }}" akb.apk --title "APK ${{ github.run_number }}" --notes ""
        env:
          GH_TOKEN: ${{ github.token }}
