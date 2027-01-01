# Antigravity iOS 简体中文汉化与体验优化项目

<p align="center">
  <strong>简体中文</strong> | <a href="./README_EN.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Target-Google%20Antigravity%20iOS%201.1-4285F4?style=flat-square" alt="Target">
  <img src="https://img.shields.io/badge/Locale-zh--Hans%20%2F%20zh__CN-34A853?style=flat-square" alt="Locale">
  <img src="https://img.shields.io/badge/Strings-1%2C111%20UI%20%2B%206%20Permissions-FBBC05?style=flat-square" alt="Strings">
  <img src="https://img.shields.io/badge/ProMotion-120Hz%20Enabled-EA4335?style=flat-square" alt="ProMotion">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License">
</p>

本项目为 **Google Antigravity iOS 1.1 (`1110.4`)** 提供完整的原生简体中文（`zh-Hans` / `zh_CN`）本地化词库、体验优化说明与配套展示网页，所有翻译均基于应用原生本地化键名逐条校对，严格保证占位符与格式语法一致。

> **重要声明**：本仓库**仅包含**开源的简体中文翻译资源、文档说明与静态展示网页，**不包含也不分发**任何原版或修改后的 `.ipa` 安装包与专有二进制文件。

---

## 核心改进一览

### 1. 全量原生简体中文汉化（1,111 条界面文案 + 6 条系统权限）
- **原生本地化机制**：原版应用通过 Apple 原生 SwiftUI / Foundation 本地化接口（`LocalizedStringKey`、`NSLocalizedString`、`String(localized:)` 等）读取默认 `Localizable.strings`，但未附带主程序中文资源文件。本项目补齐全部 1,111 条原生界面键名，涵盖：
  - 登录引导、账号状态、组织策略与订阅配额提示
  - 对话流、思考过程、代理审批（允许/拒绝/规则保存）、评论与审阅
  - 远程控制（Remote Control）、二维码配对、已连接电脑与设备管理
  - 云端环境、环境变量、网络密钥（Network Secrets）、初始化脚本
  - GitHub 仓库克隆、分支切换、Worktree 与本地文件/目录浏览
  - 插件（Plugins）、技能（Skills）、实时浏览器（Live Browser）与语音听写
  - 数学公式无障碍朗读及全部错误/状态提示
- **系统权限弹窗汉化**：通过 `InfoPlist.strings` 完整覆盖相机、面容 ID、局域网、麦克风、相册读取与相册保存共 6 项 `NS*UsageDescription` 权限说明。
- **双语言目录兼容**：同时提供 `zh-Hans.lproj` 与 `zh_CN.lproj` 目录结构，确保在不同区域设置的简体中文 iOS 设备上均能准确命中，不回退英文。
- **占位符与语法零误差校验**：所有 `%@`、`%lld`、位置参数重排（如 `%2$@` / `%1$lld`）及 ICU 复数语法（`{count, plural, ...}`）均经过自动化校验脚本检查。

### 2. 无副作用流畅度与加载优化
- **解锁 ProMotion 120Hz 高刷渲染**：在 `Info.plist` 中配置 `CADisableMinimumFrameDurationOnPhone = true`，在支持 ProMotion 的 iPhone Pro 机型上启用原生 120Hz 动画与滚动帧率，不修改业务逻辑代码。
- **二进制 Plist 词库格式**：同步提供 Apple 二进制 plist 格式的 `.strings` 文件（位于 `localization/zh-Hans.lproj/binary/`），相比纯文本 `.strings` 解析更快、冷启动开销更低，且避免转义解析异常。
- **核心引擎完整性保护**：经审计，包内 Lottie 与等级动画资源本身极轻量（10–70 KB，60fps），并非卡顿瓶颈；内置 QuickJS 引擎字节码（`jetski_core_bundle.qbc`）受 `Info.plist` 中 `AGYCoreBundleSHA256` 强哈希校验保护，因此刻意保持原样不破坏校验，以换取最高稳定性。

### 3. 自签环境兼容性说明
- Google 系 iOS 应用在原生 App Store 版本中使用了 Google 团队专属的 Keychain Access Group（如 `com.google.common.SSO`）与 App Group（`group.com.google.common`）。
- 在非官方证书自签环境下，由于缺少上述团队专属 Entitlements，登录回调写入钥匙串时可能触发 `code=14 (The account's details could not be loaded.)`。本项目文档记录了该现象的成因分析与常见兼容思路，供开发者排查参考。

---

## 仓库目录结构

```text
antigravity-ios-zh-hans/
├── README.md                                  # 简体中文说明文档
├── README_EN.md                               # 英文说明文档
├── CHANGELOG.md                               # 中英双语更新日志
├── LICENSE                                    # MIT 开源协议
├── docs/
│   └── index.html                             # GitHub Pages 展示网页（支持中/英切换）
├── localization/
│   ├── translations.json                      # 1,111 条完整英中对照 JSON 词库
│   └── zh-Hans.lproj/
│       ├── Localizable.strings                # UTF-8 文本格式（便于审阅与 PR）
│       ├── InfoPlist.strings                  # 6 条系统权限中文文案（UTF-8）
│       └── binary/
│           ├── Localizable.strings            # Apple 二进制 plist 格式
│           └── InfoPlist.strings              # Apple 二进制 plist 格式
└── .github/
    ├── ISSUE_TEMPLATE/translation_issue.md    # 漏翻/错翻反馈模板
    └── workflows/pages.yml                    # GitHub Pages 自动部署工作流
```

---

## 启用 GitHub Pages 展示网页

本仓库已内置响应式单页官网 `docs/index.html` 与自动部署配置 `.github/workflows/pages.yml`：
1. 将本仓库推送至 GitHub；
2. 进入仓库 **Settings → Pages**；
3. 在 **Build and deployment → Source** 中选择 **GitHub Actions**（或直接选择 `Deploy from a branch` -> `main` -> `/docs`）；
4. 等待部署完成后即可通过 `https://<你的用户名>.github.io/<仓库名>/` 访问中英双语项目主页。

---

## 常见问题（FAQ）

**Q：为什么极少数后端状态提示仍可能是英文？**  
A：极少量运行期状态句由内嵌 QuickJS 核心字节码（`jetski_core_bundle.qbc`）动态生成，且受 `AGYCoreBundleSHA256` 完整性校验保护。为确保零崩溃与高稳定性，未改动该字节码文件。

**Q：如何反馈漏翻或翻译不自然的地方？**  
A：欢迎直接通过 GitHub Issues 提交原英文句子与建议译文，或直接编辑 `localization/zh-Hans.lproj/Localizable.strings` 提交 Pull Request。

---

## 版权与免责声明

- **Google**、**Antigravity** 及其相关商标、图标和原始软件版权均归 **Google LLC** 所有。
- 本项目与 Google 官方无任何隶属、赞助或授权关系。
- 本仓库仅提供社区翻译资源、技术记录与静态网页，遵循 MIT License；使用者应遵守当地法律法规及原软件服务条款。
