name: Build Rootless DEB
on:
  workflow_dispatch:
  push:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: Set up Theos
        uses: Beerpsi/setup-theos@v2
        with:
          sdks: iPhoneOS16.5.sdk

      - name: Build Rootless Package
        run: |
          make clean package THEOS_PACKAGE_SCHEME=rootless FINALPACKAGE=1

      - name: Upload DEB Artifact
        uses: actions/upload-artifact@v4
        with:
          name: MaterialYou-Rootless-DEB
          path: packages/*.deb
