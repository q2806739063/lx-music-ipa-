# lx-music-ipa

用 GitHub Actions 从**社区 iOS 适配版源码**构建 **LX Music 未签名 IPA**。

## 为什么要换源码

官方 `lyswhut/lx-music-mobile` v1.9.4 的源码**不支持 iOS**：

- 依赖的 `react-native-file-system` 只有 Android 原生实现，iOS 端 `FileSystemModule` 未注册，App 一启动就崩溃（报错 `The package 'react-native-file-system' doesn't seem to be linked`）
- 项目还依赖多个 Android 专用原生功能，官方明确表示没有 iOS 支持计划
- `AppIcon.appiconset` 只有清单文件、没有实际 PNG，导致装上后无图标

因此改用社区已完成 iOS 适配的分支：

| 项目 | 值 |
| --- | --- |
| 源码 | `Q-1515/lx-music-mobile` @ `ios-adaptation` |
| Commit | `547ccfe63ea5b8f734e6842c3b4c3b1225bbf39a` |
| 版本 | 1.8.2（versionCode 74） |
| 适配内容 | 补齐 iOS 原生模块、修复原生库调用、自带完整 AppIcon（含 1024x1024） |
| 验证 | 该分支的 `Build iOS IPA` 工作流多次构建成功 |

## 构建流程

工作流只使用 ZIP 源码包，不使用任何已解压好的文件夹。

1. 下载上述 commit 的源码 ZIP（可通过仓库 `sources/lx-music-ios-adaptation.zip` 覆盖）
2. `npm ci`（自动执行 `postinstall` 打 iOS 适配补丁）
3. `bundle install` + `pod install --repo-update`
4. `xcodebuild clean build`（未签名，Xcode 16.4 / `macos-15-intel`）
5. 打包 IPA → 上传 Artifact + 发布 Release

## 如何构建

1. 打开仓库 **Actions** 页面
2. 选择 **Build LX Music unsigned IPA (iOS adaptation)**
3. 点击 **Run workflow**

推送到 `main` 或 `v*` 标签也会自动触发。

## 产物

- Actions Artifacts：`LxMusic-1.8.2-ios-unsigned`
- Release 附件：`v1.8.2-ios-unsigned`，可直接下载 IPA

## 安装说明

这是**未签名 IPA**，需要用 AltStore / Sideloadly / TrollStore / 爱思助手等自签或巨魔方式安装到真机。

安装后需要自行导入音源（设置 → 自定义源管理 → 导入）。

## 说明

- 源码版权归原作者所有，本仓库仅用于自动化构建流程
- 从官方 v1.9.4 切换到社区 iOS 适配 v1.8.2，功能与版本会有差异，但这是目前唯一能正常运行在 iOS 上的方案
