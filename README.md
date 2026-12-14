# ResumeFolio Skill (`resumefolio-skill`)

[![CI](https://github.com/ChrissyLing/resumefolio-skill/actions/workflows/ci.yml/badge.svg)](https://github.com/ChrissyLing/resumefolio-skill/actions/workflows/ci.yml)
![Python 3.9+ Zero Dependencies](https://img.shields.io/badge/Python-3.9%2B%20Zero%20Deps-1d4ed8)
[![License: MIT](https://img.shields.io/badge/License-MIT-059669.svg)](LICENSE)
![Release v1.0.0](https://img.shields.io/badge/Release-v1.0.0-b7432b)

**把旧简历、作品链接与口述经历，变成真正属于你的中英双语电子简历与作品集网站。**  
*Turn raw resumes and project notes into a bespoke, privacy-audited bilingual portfolio website — powered by an interactive Design Preference & Photo Studio with zero external dependencies.*

---

## 视觉预览（Showcase）

> 以下演示画面均基于 100% 虚构示例人物 **林明 / Lin Ming**（[`examples/`](examples/)）实机渲染，不含任何真实个人隐私数据。

### 1. 交互式设计偏好与照片上传工作室（`preference_ui.py`）

![ResumeFolio 交互式设计偏好与照片上传工作室](docs/images/studio-showcase.png)

*左侧实时调校 AI 提案、6 色 `design_tokens`（含 WCAG 对比度检测）、字体/骨架/圆角、10 种互动特效、个人写真与 Logo 上传、隐私脱敏词；右侧 Mini-Portfolio 同步渲染预览。*

### 2. 生成的中英双语个人作品集网站（`render_portfolio.py`）

![ResumeFolio 生成的中英双语电子简历网站](docs/images/portfolio-showcase.png)

*支持右上角中/英即时切换、10 种零依赖微交互、经历时间轴品牌节点、按需加载 AI 问答与 `@media print` 黑白打印简历还原。*

---

## 为什么做 ResumeFolio？

市面上的个人主页工具常常陷入两个极端：**要么千篇一律的模板复制**（换个名字和头像，所有人长得一模一样），**要么手写代码前没有确认审美与隐私红线**（把前雇主内部数字和个人手机号直接晒上公网）。

ResumeFolio 用三步解决这两个痛点：
1. **先探索，后建站（Discovery-First）**：动笔前先启动本地 **Preference Studio** 网页，看实时预览选提案、改配色、拖拽上传照片和作品图、圈定不想公开的内部代号，再把 `preferences.json` 回传给 AI。
2. **千人千面而不止 5 套模板**：既提供 5 套高辨识度内置主题底座，也支持任意 6 色 `design_tokens`（自动推导明暗边框与按钮反色）和 4 种版式骨架；如果想要更天马行空的原创布局，还能走 **Agent 手工精雕 + `--audit-only` 硬门禁**。
3. **默认自带公网安全底线**：内置公开事实审计器，**默认拦截手机号、`🔴`/`🚫` 保密标记和自定义脱敏词**，命中即以退出码 `1` 中止渲染，把隐私泄露挡在发布之前。

---

## 核心亮点一目了然

### 1. 交互式 Preference & Photo Studio（`preference_ui.py`）
- **纯 Python 3.9+ 标准库本地 HTTP 服务**：无需 Node.js、无需 `pip install`，一条 `--daemon` 启动、`--wait-only` 阻塞等用户点击确认、`--shutdown` 干净退出；无本地端口环境还支持 `--export-html` 导出单文件离线 Studio。
- **专有照片与视觉资产上传**：支持拖拽或选择个人形象照（`portrait`）、多张作品/活动照（`gallery`，自动带双语图注与开启画廊板块）及机构/高校 Logo（`logos`），服务端自动校验图片格式、大小并过滤含 `<script>` 或 `on*=` 事件的不安全 SVG；确认后自动归档至站点 `images/uploaded/`。

### 2. 5 套视觉主题 + 无限自定义 6 色 `design_tokens`
- **5 套主题底座**：
  - `editorial-warm`（暖纸杂志：米白暖纸 + 朱砂红 + 衬线标题 + 拱门人像框）
  - `editorial-sage`（鼠尾草极简：暖石白 + 森林墨绿 + 柔和圆角卡片）
  - `studio-noir`（暗房美术馆：深炭黑 + 暖象牙 + 琥珀金细框）
  - `swiss-bento`（瑞士网格 Bento：纯净画布 + 国际蓝 + 模块化卡片网格）
  - `playful-zine`（独立 Zine 拼贴：点阵底纹 + 撞色贴纸 + 硬核粗框阴影）
- **自定义 Token 引擎**：自由覆盖 6 色 `palette`（`background` / `surface` / `text` / `accent` / `accent_secondary` / `muted`）、4 类字体栈（`editorial-serif` / `swiss-sans` / `mono-tech` / `zine-display`）、4 种骨架（`editorial` / `bento` / `zine` / `minimal`）、4 种表面质感、3 档密度与 `0–28px` 圆角。

### 3. 10 种零依赖交互特效（原生 CSS/JS，建议精选 1–3 个）

| 特效 ID | 名称 | 交互体验 |
|---|---|---|
| `slot-machine` | 🎰 老虎机滚轮 | 首屏核心能力/亮点标签支持「摇一摇 / Spin」翻牌抽换 |
| `pull-lamp` | 🏮 物理拉绳拉灯 | 右上角拉绳一键切换昼夜工作室模式，伴随暖色光晕 |
| `custom-cursor` | ✨ 定制光标 | 桌面端平滑跟随圆环光标（悬停作品提示 `VIEW`，触屏自动隐藏） |
| `stamp` | 💮 专属印章 | 右下角印章按钮，点击页面任意空白处盖下微倾红印签章 |
| `polaroid-gallery` | 🎞️ 拍立得画廊 | 将 `gallery` 升级为带白边相纸、微倾角与手写风编号的作品墙 |
| `scroll-progress` | 📊 阅读进度光带 | 顶部渐变进度条 + 左下角实时滚动百分比胶囊 |
| `card-tilt` | 🧊 3D 磁吸微倾卡片 | 桌面端悬停经历/作品卡与相框时的 3D 视差微倾 |
| `magnetic-buttons` | 🧲 磁吸按钮微动效 | 主/次按钮与语言切换器悬停时轻吸附指针并弹性回弹 |
| `typewriter-headline` | ⌨️ 打字机动态标语 | 首屏定位短语循环打字与光标闪烁动画 |
| `confetti-contact` | 🎉 联系彩蛋礼花 | 联系方式一键复制 Toast 提示 + 品牌色粒子礼花迸发 |

> 所有特效均自动尊重 `prefers-reduced-motion: reduce` 并在 `@media print` 打印黑白简历时自动隐藏。

### 4. 公司/高校 Logo 自动搜集 + 按需 AI 问答
- **官方 Logo 搜集与无破图回退**：配合 Agent 自动从官网/Simple Icons 抓取本地 SVG/PNG 保存至 `images/logos/`（附 `SOURCES.md`），支持 `logo_bg` 底色适配暗黑主题；未配置 Logo 时自动优雅回退为 `org_short` 徽标。
- **按需加载 AI 问答（`data-demo-launch`）**：支持接入 Dify / Coze / 自建 Web Chat 的 `iframe_url`，访客点击按钮前绝不提前加载第三方 iframe。

### 5. 内置公网安全审计 & `--audit-only` 门禁
- **默认必跑基础审计**：自动拦截未清理的 `🔴` / `🚫` 保密标记、中国大陆 11 位手机号（仅显式传 `--allow-phone` 时放行）以及 `--redact` / `preferences.json` 指定的内部代号。
- **`--audit-only` 手工精雕门禁**：如果你希望 Agent 手工编写独一无二的 HTML/CSS/JS，可先让 `render_portfolio.py --audit-only` 对 `portfolio.json` 做硬性隐私拦截，通过后再动笔手写页面。
- **可选联动 `experience-library`**：支持传入 `--audit-library <素材库目录>`，叠加全量禁用数字与导出配置审计；**未安装素材库时零前置独立运行**。

---

## 5 分钟快速安装与使用

### 方式一：安装为你的 AI Coding Agent Skill（推荐）

克隆本仓库后，只需将 `resumefolio/` 目录软链接（symlink）到对应 Agent 的全局 Skills 目录即可生效：

```bash
git clone https://github.com/ChrissyLing/resumefolio-skill.git
```

<details open>
<summary>点击查看各主流 Agent 的安装命令（Claude Code / Antigravity · Gemini / Codex · Cursor）</summary>

```bash
# Claude Code
mkdir -p ~/.claude/skills
ln -s "$(pwd)/resumefolio-skill/resumefolio" ~/.claude/skills/resumefolio

# Antigravity (全局生效)
mkdir -p ~/.gemini/config/skills
ln -s "$(pwd)/resumefolio-skill/resumefolio" ~/.gemini/config/skills/resumefolio

# Codex / Cursor
mkdir -p ~/.agents/skills
ln -s "$(pwd)/resumefolio-skill/resumefolio" ~/.agents/skills/resumefolio
```

</details>

### 方式二：3 条可复制使用的对话 Prompt

安装好 Skill 后，直接把你的旧简历文件（PDF / Word / Markdown）或一段自我介绍丢给 Agent，复制以下任意一条提示词即可开始：

1. **完整交互式建站（推荐）**：
   > 「用 `resumefolio` 帮我把这份简历做成一个中英双语个人作品集网站。先启动 Preference Studio 让我挑选视觉风格、上传个人照片和勾选互动特效，并帮我把前雇主的内部业绩数字全部脱敏。」
2. **极简工程风 + 特定特效直出**：
   > 「用 `resumefolio` 为我构建个人主页，先在 Preference Studio 里给我推荐 3 套偏瑞士网格或暗黑极客风的方案，开启 `slot-machine`、`scroll-progress` 和 `confetti-contact` 三个特效，默认隐藏手机号。」
3. **手工精雕独特版式 + 隐私门禁**：
   > 「使用 `resumefolio` 先做 Step 0 偏好确认，并在构建模式选择 Bespoke 手工定制。请先跑通 `render_portfolio.py --audit-only` 确保没有任何涉密信息，再帮我手写一套杂志画报风格的专属单页作品集。」

### 方式三：5 分钟本地 CLI 开箱体验（无需任何外部依赖）

使用仓库自带的 100% 虚构示例 [`examples/`](examples/) 立即体验渲染器与交互式工作室：

```bash
# 1. 直接用示例偏好配置渲染一个定制配色的双语作品集站点
python3 resumefolio/scripts/render_portfolio.py \
  examples/sample-portfolio.json \
  -o /tmp/resumefolio-demo \
  --preferences examples/sample-preferences.json

# 2. 或生成单个自包含 HTML 文件，双击即可在浏览器打开
python3 resumefolio/scripts/render_portfolio.py \
  examples/sample-portfolio.json \
  -o /tmp/resumefolio-demo.html \
  --preferences examples/sample-preferences.json \
  --single-file

# 3. 也可以启动交互式 Preference Studio 亲自调色、上传测试图片与体验 10 种特效
mkdir -p /tmp/studio-demo
cp examples/sample-proposals.json /tmp/studio-demo/proposals.json
python3 resumefolio/scripts/preference_ui.py /tmp/studio-demo
```

---

## 仓库目录结构

```text
resumefolio-skill/
├── resumefolio/                      # 核心独立 Skill 目录（可直接 symlink 到任意 Agent）
│   ├── SKILL.md                      # Skill 元信息与 Step 0–4 完整执行工作流
│   ├── references/
│   │   ├── conventions.md            # 三把尺子：证据等级 / 保密分级 / 动词力度
│   │   └── portfolio-schema.md       # portfolio.json 完整字段与特效配置规范
│   └── scripts/
│       ├── preference_ui.py          # 交互式设计偏好与照片上传工作室（纯 stdlib）
│       └── render_portfolio.py       # 主题渲染器 + 10 种特效 + 公网隐私审计门禁（纯 stdlib）
├── examples/                         # 100% 虚构示例数据（林明 / Lin Ming）
│   ├── sample-portfolio.json         # 结构化双语简历作品集示例
│   ├── sample-proposals.json         # 3 套 AI 设计提案示例（开箱即用于 Studio）
│   └── sample-preferences.json       # 已确认自定义 6 色偏好单示例
├── docs/images/                      # README 展示截图目录
├── .github/workflows/ci.yml          # GitHub Actions 自动化验证流水线
├── CHANGELOG.md                      # 版本更新日志
├── LICENSE                           # MIT License
└── README.md
```

---

## 安全与隐私承诺

- **零网络上报与纯本地运行**：`preference_ui.py` 仅监听 `127.0.0.1`，严格校验 `Host` 与 `Origin`，所有上传图片均保存在本地工作区并过滤危险 SVG 脚本；`render_portfolio.py` 不向任何外部服务器发送个人简历数据。
- **公网防泄密默认开启**：默认拦截个人 11 位手机号、`🔴`/`🚫` 标记与自定义脱敏词，且默认 `.gitignore` 已屏蔽本地个人简历（`*.pdf`/`*.docx`）、个人照片与 `preferences.json`/`portfolio.json`。
- **100% 虚构示例**：本仓库所有示例文案、机构名称与展示截图均基于虚构角色 **林明 / Lin Ming** 构建。

---

## 致谢与协作渊源（Acknowledgements）

`resumefolio-skill` 由 **[@ChrissyLing](https://github.com/ChrissyLing)** 创建与持续维护，旨在让更多求职者与创作者能够**零前置门槛**地拥有一个真正个性化、双语自适应且经过隐私审计的个人主页。

本项目的双语网站工作流最初共创并孵化于 **[@qingyangalan16-arch/resume-skills](https://github.com/qingyangalan16-arch/resume-skills)** 生态（其中的 `portfolio-site` 模块）。如果你同时需要系统化的多版本简历素材沉淀、事实溯源与 JD 定向投递流水线，推荐搭配使用 `resume-skills` 的 `experience-library`（`render_portfolio.py` 原生兼容其 `--audit-library` 红线核验）。

---

<p align="center">MIT License · Copyright (c) 2026 ChrissyLing</p>
