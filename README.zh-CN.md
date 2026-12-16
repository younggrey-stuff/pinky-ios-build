# pinky-ios-build

[English](README.md) | [简体中文](README.zh-CN.md)

用 GitHub Actions 在 macOS 云机器上编译 [Pinky](https://github.com/DIYgod/pinky) 的 iPhone 端 App，产出未签名 IPA，供自有证书（p12 + 描述文件）签名安装。

## 为什么需要这个仓库

Pinky 是 DIYgod 开源的手机 Agent 工具，让 AI Agent 通过 MCP 操作真实的 iPhone 或安卓手机。它的 iPhone 端 App（Pinky on the iPhone）官方只提供源码包，不发布现成 IPA，正常流程是在 Mac 上用 Xcode 编译安装。

没有 Mac 时，可以用这个仓库借 GitHub 的 macOS 机器云端编译，再用自己的证书签名。

## 它做什么

手动触发工作流后，它会：

1. 从 Pinky 官方 Release 下载对应版本的 iPhone 源码包（`pinky-iphone-<版本>.tar.gz`）
2. 用 Xcode 未签名编译完整版 App（含 packet-tunnel 网络扩展和灵动岛扩展）
3. 打包成 `Pinky-unsigned.ipa`，连同两个 entitlements 文件一起作为 Artifact 上传

## 怎么用

1. 打开仓库的 **Actions** 页，选择 **Build Pinky iPhone IPA (unsigned)**，点 **Run workflow**
2. 参数：
   - `version`：Pinky 版本号，不带 `v`，默认 `2026.1216.4`
   - `bundle_id`：与你的描述文件匹配的 Bundle ID。描述文件是通配的就保持默认 `cc.diygod.pinky.standalone`，写死的就改成你的
3. 运行成功后，在该次运行页面底部的 **Artifacts** 下载 `Pinky-unsigned-ipa`
4. 解压后用自己的 p12 证书 + 描述文件签名 IPA 并安装到 iPhone

## 签名前须知

- 完整版 App 带 packet-tunnel 网络扩展，描述文件必须包含 `com.apple.developer.networking.networkextension` 权限，且 App ID 开了 NetworkExtension 能力。个人免费团队签不了这个能力，需要付费开发者账号或企业证书。
- App 有三个包：主 App、Tunnel 扩展（Bundle ID 加 `.tunnel`）、灵动岛扩展（加 `.activity`），描述文件要能覆盖这三个 ID，通配描述文件最省事。
- 签名工具如果支持自定义 entitlements，选 Artifact 里的 `Pinky.entitlements`；Tunnel 扩展用 `PinkyTunnel.entitlements`。
- iOS 27 及以上不需要在手机上装这个 App，桌面端 Pinky 可直接控制。iOS 17.4–26 需要它才能点击和打字。

## 说明

- 本仓库只包含一个编译工作流，不包含 Pinky 源码。源码在构建时从官方 Release 下载。
- Pinky 采用 Apache-2.0 协议，版权归原作者 DIYgod 所有。本仓库与 Pinky 官方无关。
- 编译产物仅供个人设备自签使用，请勿分发签名后的 IPA。
