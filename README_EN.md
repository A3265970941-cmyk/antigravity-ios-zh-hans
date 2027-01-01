# Antigravity iOS Simplified Chinese Localization & Optimization

<p align="center">
  <a href="./README.md">简体中文</a> | <strong>English</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Target-Google%20Antigravity%20iOS%201.1-4285F4?style=flat-square" alt="Target">
  <img src="https://img.shields.io/badge/Locale-zh--Hans%20%2F%20zh__CN-34A853?style=flat-square" alt="Locale">
  <img src="https://img.shields.io/badge/Strings-1%2C111%20UI%20%2B%206%20Permissions-FBBC05?style=flat-square" alt="Strings">
  <img src="https://img.shields.io/badge/ProMotion-120Hz%20Enabled-EA4335?style=flat-square" alt="ProMotion">
  <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License">
</p>

This repository provides a complete native **Simplified Chinese (`zh-Hans` / `zh_CN`) localization pack**, technical improvement notes, and a bilingual GitHub Pages landing page for **Google Antigravity iOS 1.1 (`1110.4`)**. Every string has been verified against native localization keys with automated placeholder and ICU syntax checks.

> **Disclaimer**: This repository contains **only** community-authored localization resources, documentation, and static web assets. It **does not** host or distribute any original or modified `.ipa` packages or proprietary binaries.

---

## Key Improvements

### 1. Full Native Simplified Chinese Localization (1,111 UI Strings + 6 System Prompts)
- **Native Apple Localization Coverage**: The app uses standard SwiftUI and Foundation localization APIs (`LocalizedStringKey`, `NSLocalizedString`, `String(localized:)`) targeting the default `Localizable.strings` table, while shipping without a Chinese `Localizable.strings` file. This pack covers all 1,111 extracted UI keys, including:
  - Onboarding, account eligibility, organization policies, and plan quotas
  - Conversations, thought steps, agent approvals, review comments, and diffs
  - Remote Control, QR pairing, authorized devices, and connected machines
  - Cloud workspaces, environment variables, Network Secrets, and setup scripts
  - GitHub repository cloning, branch switching, worktrees, and file browsers
  - Plugins, Skills, Live Browser, voice dictation, and math accessibility labels
- **iOS Permission Prompts**: Includes `InfoPlist.strings` translating all 6 `NS*UsageDescription` prompts (Camera, Face ID, Local Network, Microphone, Photo Library Read & Save).
- **Dual Locale Compatibility**: Structured for both `zh-Hans.lproj` and `zh_CN.lproj` so Simplified Chinese iOS devices match reliably without falling back to English.
- **Automated Placeholder & ICU Validation**: All format specifiers (`%@`, `%lld`, positional `%2$@` / `%1$lld`) and ICU plural rules (`{count, plural, ...}`) are programmatically validated for 100% parity.

### 2. Zero-Regression Smoothness & Load Optimizations
- **120Hz ProMotion Support**: Setting `CADisableMinimumFrameDurationOnPhone = true` in `Info.plist` unlocks native 120Hz ProMotion frame pacing on supported iPhone Pro models without altering app logic.
- **Binary Plist `.strings`**: Pre-compiled Apple binary plist `.strings` files are provided alongside UTF-8 text `.strings` for faster runtime loading and immunity to text escaping issues.
- **Core Runtime Integrity Preserved**: Auditing the bundle showed that bundled Lottie and tier animations are lightweight (10–70 KB, 60fps) and not a bottleneck. The embedded QuickJS runtime bytecode (`jetski_core_bundle.qbc`) is integrity-checked via `AGYCoreBundleSHA256` in `Info.plist` and is intentionally left untouched to guarantee zero crashes.

### 3. Self-Signing Compatibility Notes
- Official App Store builds of Google iOS apps declare Google-owned Keychain Access Groups (e.g., `com.google.common.SSO`) and App Groups (`group.com.google.common`).
- When re-signed with a non-Google certificate lacking those entitlements, post-OAuth Keychain access can fail with `code=14 (The account's details could not be loaded.)`. This repository documents the technical root cause to help developers diagnose self-signing environment issues.

---

## Repository Structure

```text
antigravity-ios-zh-hans/
├── README.md                                  # Simplified Chinese README
├── README_EN.md                               # English README
├── CHANGELOG.md                               # Bilingual changelog
├── LICENSE                                    # MIT License
├── docs/
│   └── index.html                             # Bilingual GitHub Pages site
├── localization/
│   ├── translations.json                      # Structured JSON dictionary (1,111 keys)
│   └── zh-Hans.lproj/
│       ├── Localizable.strings                # UTF-8 text format (diff & PR friendly)
│       ├── InfoPlist.strings                  # 6 iOS permission descriptions (UTF-8)
│       └── binary/
│           ├── Localizable.strings            # Compiled Apple binary plist
│           └── InfoPlist.strings              # Compiled Apple binary plist
└── .github/
    ├── ISSUE_TEMPLATE/translation_issue.md    # Translation feedback template
    └── workflows/pages.yml                    # GitHub Pages auto-deploy workflow
```

---

## Deploying the GitHub Pages Site

This repository ships with a zero-dependency responsive landing page (`docs/index.html`) and a GitHub Actions workflow (`.github/workflows/pages.yml`):
1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions** (or `Deploy from a branch` -> `main` -> `/docs`).
4. Once deployed, your bilingual project page will be live at `https://<username>.github.io/<repo>/`.

---

## Copyright & Disclaimer

- **Google**, **Antigravity**, and all associated trademarks and software copyrights belong to **Google LLC**.
- This project is an independent community localization effort and is not affiliated with or endorsed by Google.
- The MIT License applies strictly to the original translation strings, documentation, and web assets in this repository.
