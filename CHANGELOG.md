# Changelog / 更新日志

## v1.1.0-zh-hans (2027-01-01)

### 中文说明
- **全量界面汉化**：完成 Google Antigravity iOS 1.1 (`1110.4`) 共 1,111 条原生界面文案简体中文翻译，覆盖全部主要功能页面与无障碍公式朗读。
- **系统权限提示汉化**：新增 `InfoPlist.strings`，覆盖全部 6 项 `NS*UsageDescription` 系统权限弹窗。
- **质量与格式校验**：通过自动化脚本校验全部 `%@`、`%lld`、位置参数顺序与 ICU 复数规则，确认 0 缺失、0 占位符错配；修正分数/方根读法与多参数顺序（如 `%2$@ 分之 %1$@`、`%2$@ 的 %1$@ 次方根`）。
- **双格式词库产出**：同时提供 UTF-8 文本格式（便于 GitHub 审阅与协作）和 Apple 二进制 plist 格式（加载更快）。
- **流畅度配置建议**：记录并验证 `CADisableMinimumFrameDurationOnPhone = true`（解锁 iPhone Pro 120Hz ProMotion 高刷）及 `jetski_core_bundle.qbc` 哈希完整性保护策略。
- **项目展示网页**：新增中英双语单页展示网站 `docs/index.html` 与 GitHub Pages 自动部署工作流。

### English Notes
- **Full UI Localization**: Translated all 1,111 native SwiftUI/Foundation UI keys for Google Antigravity iOS 1.1 (`1110.4`) into natural Simplified Chinese.
- **Permission Prompts**: Added `InfoPlist.strings` covering all 6 `NS*UsageDescription` iOS system prompts.
- **Automated Verification**: Verified 100% key coverage, printf placeholder parity (`%@`, `%lld`, positional indices), and ICU plural syntax with zero mismatches.
- **Dual Formats**: Shipped both diff-friendly UTF-8 `.strings` and pre-compiled Apple binary plist `.strings`, plus structured `translations.json`.
- **Smoothness & Stability**: Documented `CADisableMinimumFrameDurationOnPhone = true` for 120Hz ProMotion support while preserving `jetski_core_bundle.qbc` (`AGYCoreBundleSHA256`) integrity.
- **Project Website**: Added a bilingual responsive landing page (`docs/index.html`) with GitHub Actions auto-deployment.
