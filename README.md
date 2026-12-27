# Obtainium Thor

An unofficial ARM64 test build of [Obtainium 1.7.6](https://github.com/ImranR98/Obtainium/tree/v1.7.6) for the AYN Thor. The patch disables Android’s default focus highlight around the full Flutter view. It keeps controller navigation and the app’s own selection indicators available. The intended effect is to remove the yellow frame when you move the joystick. Testing on Thor hardware is still needed.

## Install alongside Obtainium

In the original Obtainium, choose **Add app** and paste this into **App source URL**.

    https://github.com/BlakeDoggo777/obtainium-thor

Choose **Add**, then **Install**. You can also download the ARM64 APK from the [latest release](https://github.com/BlakeDoggo777/obtainium-thor/releases/latest).

Open **Obtainium Thor**. Move the joystick through the app, tap the screen, and move the joystick again. Check whether the selected control changes without a frame appearing around the screen. You can test this before importing any data.

## Copy your tracked apps if you want them

Keep the official app installed. The test app has its own settings, permissions, and list of tracked apps. In Obtainium 1.7.6, open **Settings → Import/export → Obtainium export**. Save the file locally. In Obtainium Thor, open **Settings → Import/export → Obtainium import** and select that file. The export can contain credentials in plain text. Keep it private.

The Android package is **dev.imranr.obtainium.thor**. This build skips the first-run step that automatically adds the official Obtainium release to the tracked list. It uses a one-time signing key. Export any changes you want to keep before reinstalling a later build signed with a different key.

## Source and license

Distributed under the [GNU GPL v3](https://github.com/ImranR98/Obtainium/blob/9f0bb2c82a4d91361f5c2f709a3f730cd9d39629/LICENSE.txt), without warranty. Credit goes to ImranR98 and the Obtainium contributors. The [workflow](.github/workflows/build.yml) checks out the pinned upstream revision, applies the patch, compiles the normal flavor with Java 21 and Flutter, and verifies the signed APK before publishing.

For the modified app source, download **Obtainium-Thor-1.7.6-source.tar.gz** from the release. GitHub’s automatic source archives contain this build repository. The release also includes the patch, Flutter version, license, and SHA-256 checksums.
