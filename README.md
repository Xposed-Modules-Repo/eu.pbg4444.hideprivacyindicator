# Hide Privacy Indicator (ColorOS 17) - [Main Repo](https://github.com/Pbg4444/HidePrivacyIndicator)

An Xposed module that hides the camera, microphone and location indicators:

- the dot in the top right corner of the status bar, and the icon chip that appears before it
- the label at the top of Quick Settings

Android still records which apps use these permissions, so the privacy dashboard keeps working.

libxposed API 102 - Android SDK 37

Written for SystemUI 17.99.02 (ColorOS 17.0.1.202, OnePlus 13).

## Usage

Install the APK, enable the module for System UI in your Xposed manager, then restart System UI or reboot.
With the module on, nothing on screen tells you that an app is using the camera, microphone or location.

## Build

`gradle assembleRelease` with Android SDK 37 installed and `ANDROID_HOME` set.
