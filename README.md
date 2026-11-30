# lx-music-ipa

用 GitHub Actions 从源码包构建 **LX Music Mobile 1.9.4 未签名 IPA**。

## 源码来源

构建流程只使用 ZIP 源码包，不使用任何已解压好的文件夹。

| 压缩包 | 对应上游 commit | 用途 |
| --- | --- | --- |
| `lx-music-mobile-1.9.4.zip` | `c7ea485b7c4009fb708c043b4003269ddbe1b54f` | 构建 iOS IPA |
| `lx-music-desktop-2.12.7.zip` | `84b463818107c13933505d937519f3554225f537` | 来源核对，不参与 IPA 构建 |

工作流会优先使用仓库 `sources/` 目录下同名 ZIP；若不存在，则从上游按相同 commit 下载源码包，并通过 ZIP 注释中的 commit SHA 做校验。

需要完全使用本地压缩包时，把这两个 ZIP 放进 `sources/` 后提交即可：

```
sources/lx-music-mobile-1.9.4.zip
sources/lx-music-desktop-2.12.7.zip
```

## 如何构建

1. 打开仓库的 **Actions** 页面。
2. 选择 **Build LX Music unsigned IPA**。
3. 点击 **Run workflow**。

推送到 `main` 或推送 `v*` 标签也会自动触发。

## 产物

- Actions 运行页的 Artifacts：`LxMusicMobile-1.9.4-unsigned`
- Release 附件：`v1.9.4-unsigned`，可直接下载 IPA

## 说明

- 产物为**未签名 IPA**，无法直接安装到未越狱 iPhone，需要用 AltStore、Sideloadly、爱思助手等工具自签后安装。
- 需要可安装版本时，可后续在 GitHub Actions Secrets 中配置 `.p12` 证书和描述文件，再增加签名导出步骤。
- 源码版权归原作者所有，本仓库仅用于自动化构建流程。
