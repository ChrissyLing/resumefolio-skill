# Changelog

All notable changes to **ResumeFolio Skill** (`resumefolio-skill`) will be documented in this file.

## [v1.0.0] - 2026-12-14

### Added
- **Standalone `resumefolio` Skill (`resumefolio/SKILL.md`)**：零前置依赖即可直接将旧简历（PDF/Word/纯文本）、作品链接或口述经历构建为中英双语电子简历与作品集网站，同时保留对 `experience-library` 的可选 `--audit-library` 联动支持。
- **交互式设计偏好与图片上传工作室（`resumefolio/scripts/preference_ui.py`）**：
  - 纯 Python 3.9+ 标准库本地 HTTP Studio（支持 `--daemon` / `--wait-only` / `--shutdown` 与 `--export-html` 离线导出）。
  - 实时右侧 Mini-Portfolio 预览，支持 AI 提案卡片、5 套主题预设、任意 6 色 `design_tokens`（含实时 WCAG 对比度检测）、字体 / 版式骨架 / 表面质感 / 呼吸密度 / 圆角调校。
  - 专用照片与素材拖拽上传（个人肖像 `portrait`、作品画廊 `gallery`、机构/高校 `logos`），自动校验图片格式、大小与 SVG 安全过滤，确认后由 `render_portfolio.py --preferences` 自动归档至 `images/uploaded/`。
- **多主题、自定义 Token 与 10 种零依赖互动特效（`resumefolio/scripts/render_portfolio.py`）**：
  - 5 套高辨识度内置主题（`editorial-warm`、`editorial-sage`、`studio-noir`、`swiss-bento`、`playful-zine`）与完整 6 色自定义 `design_tokens` 渲染引擎。
  - 10 种原生 CSS/JS 互动特效：`slot-machine`、`custom-cursor`、`pull-lamp`、`stamp`、`polaroid-gallery`、`scroll-progress`、`card-tilt`、`magnetic-buttons`、`typewriter-headline`、`confetti-contact`。
  - 支持多文件静态站与 `--single-file` 单文件模式、按需加载 AI 问答区（`data-demo-launch`）、公司/高校官方 Logo 搜集与 `org_short` 优雅回退、移动端底部胶囊导航及 `@media print` 黑白打印还原。
- **默认公网安全审计门禁**：默认拦截 `🔴`/`🚫`、11 位手机号（除非显式 `--allow-phone`）与 `--redact` / `preferences.json` 脱敏词，并支持 `--audit-only` 门禁供 Agent 手工精雕专属 HTML/CSS/JS。
- **100% 虚构示例包（`examples/`）**：提供 `sample-portfolio.json`、`sample-proposals.json` 与 `sample-preferences.json`（虚构人物 `林明 / Lin Ming`），开箱即可测试完整流程。
- **自动化 CI（`.github/workflows/ci.yml`）**：覆盖 `SKILL.md` 校验、Markdown 相对链接检查、`py_compile`、`render_portfolio.py` 全功能矩阵及 `preference_ui.py` 完整 HTTP 往返测试。
