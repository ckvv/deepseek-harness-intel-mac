# DeepSeek Harness · Intel macOS (x64) nightly

每天从 [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) 上游 `master` 自动构建的 **Intel Mac (x64)** 桌面版安装包。非官方项目，仅供 Intel Mac 用户临时使用。

## 下载

- 最新构建：[Releases · macos-x64-nightly](https://github.com/ckvv/deepseek-harness-intel-mac/releases/tag/macos-x64-nightly)
- 安装包直链：[deepseek-harness-macos-x64-unsigned.dmg](https://github.com/ckvv/deepseek-harness-intel-mac/releases/download/macos-x64-nightly/deepseek-harness-macos-x64-unsigned.dmg)
- 校验文件：同目录下的 `deepseek-harness-macos-x64-unsigned.dmg.sha256`

## 安装

1. 下载 DMG 并打开，把 **DeepSeek Harness** 拖入「应用程序」。
2. 首次打开时应用未签名、未公证，macOS 会拦截：
   - 在「应用程序」中右键点击应用 → **打开**；或
   - 终端执行：
     ```sh
     xattr -cr "/Applications/DeepSeek Harness.app"
     ```

## 说明

- 构建对象是上游 `master` 的最新提交；仓库只保存 workflow，不需要同步 fork。
- 每天 UTC 19:20（北京时间 03:20）自动检查上游；上游提交未变化时跳过构建。
- 使用 `macos-15-intel` 原生 x64 runner 打包，构建为无签名版本，**不包含自动更新**，如需升级请重新下载安装包。
- GitHub Actions 使用 pnpm store 与 desktop 下载缓存加速构建。
- 产物版权归 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 项目所有（MIT License），本仓库只提供自动化打包脚本。
