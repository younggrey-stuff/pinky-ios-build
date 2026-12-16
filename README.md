# pinky-ios-build

[English](README.md) | [简体中文](README.zh-CN.md)

Build the iPhone app of [Pinky](https://github.com/DIYgod/pinky) on a macOS cloud machine with GitHub Actions, producing an unsigned IPA to sign and install with your own certificate (p12 + provisioning profile).

## Why this repo exists

Pinky is DIYgod's open-source phone agent tool that lets an AI agent operate a real iPhone or Android phone over MCP. Its iPhone app (Pinky on the iPhone) is only published as a source kit, with no ready-made IPA. The normal flow is to build and install it from a Mac with Xcode.

Without a Mac, this repo borrows GitHub's macOS machines to build it in the cloud, and you sign it with your own certificate.

## What it does

When you trigger the workflow manually, it:

1. Downloads the iPhone source kit (`pinky-iphone-<version>.tar.gz`) from Pinky's official release
2. Builds the full app unsigned with Xcode, including the packet-tunnel network extension and the Live Activity extension
3. Packages it as `Pinky-unsigned.ipa` and uploads it as an artifact together with the two entitlements files

## How to use

1. Open the repo's **Actions** page, choose **Build Pinky iPhone IPA (unsigned)**, and click **Run workflow**
2. Inputs:
   - `version`: Pinky version without the `v`, default `2026.1216.4`
   - `bundle_id`: the Bundle ID matching your provisioning profile. Keep the default `cc.diygod.pinky.standalone` for a wildcard profile, or change it to yours
3. When the run succeeds, download `Pinky-unsigned-ipa` from **Artifacts** at the bottom of the run page
4. Unzip it, sign the IPA with your p12 certificate and provisioning profile, and install it on your iPhone

## Before you sign

- The full app carries a packet-tunnel network extension. Your provisioning profile must include the `com.apple.developer.networking.networkextension` entitlement, and the App ID must have the NetworkExtension capability. A free personal team cannot sign this capability; you need a paid developer account or an enterprise certificate.
- The app has three bundles: the main app, the Tunnel extension (Bundle ID plus `.tunnel`), and the Live Activity extension (plus `.activity`). Your profile must cover all three IDs; a wildcard profile is easiest.
- If your signing tool supports custom entitlements, use `Pinky.entitlements` from the artifact for the app and `PinkyTunnel.entitlements` for the Tunnel extension.
- On iOS 27 and later you do not need this app on the phone; desktop Pinky controls it directly. On iOS 17.4 to 26 it is required for taps and typing.

## Notes

- This repo contains only a build workflow, not Pinky's source. The source is downloaded from the official release at build time.
- Pinky is Apache-2.0 licensed, copyright DIYgod. This repo is not affiliated with Pinky.
- Build artifacts are for signing and installing on your own device. Do not redistribute signed IPAs.
