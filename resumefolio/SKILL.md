---
name: resumefolio
description: 100% 独立零前置、纯 Python 标准库驱动的个性化双语电子简历与作品集建站 Skill：先启动交互式设计偏好与图片上传工作室（preference_ui.py）完成实时预览、6 色自定义 design_tokens、10 种互动特效、个人照片/画廊/Logo 上传与隐私边界确认，自动搜集官方公司与高校 Logo，内置公网隐私安全审计（默认拦截手机号、🔴/🚫 与敏感词），并支持 --audit-only 门禁供 Agent 手工精雕专属 HTML/CSS/JS；亦可选通过 --audit-library 联动 experience-library 素材库。Standalone bilingual resume-to-portfolio website generator (interactive Preference & Photo Upload Studio preference_ui.py, 5 themes + custom 6-color design_tokens, 10 zero-dependency interactive effects, native org/school logo auto-sourcing, built-in public-safety audit, and --audit-only bespoke route).
---

# ResumeFolio：个性化双语电子简历与作品集网站

`resumefolio` 是一个**零前置、零外部依赖（纯 Python 3.9+ 标准库）**的个人主页生成 Skill，可将旧简历（PDF / Word / 纯文本）、作品链接与口述经历转化为**拒绝千篇一律模板感**的中英双语电子简历与作品集网站（支持多文件静态站 `index.html + styles.css + app.js` 与 `--single-file` 单文件自包含输出）。同时保留对 `qingyangalan16-arch/resume-skills` 中 `experience-library` 的可选联动支持（`--audit-library`）。

核心原则：**先探索审美与隐私边界，再写第一行网页代码**。动笔前优先通过交互式 **Design Preference Studio（`scripts/preference_ui.py`）** 让候选人在浏览器中实时调校风格、上传真实照片与确认脱敏红线，再选择由 `scripts/render_portfolio.py --preferences preferences.json` 确定性渲染出站，或走 `Agent 手工精雕 + --audit-only` 硬门禁路线。

---

## Step 0（动笔前必做）：交互式 Design Preference Studio（`preference_ui.py`）

在编写 `portfolio.json` 或任何 HTML/CSS/JS 之前，**默认优先启动本地交互式设计偏好与素材上传工作室（`scripts/preference_ui.py`）**，让候选人一边看右侧实时 Mini-Portfolio 预览、一边在浏览器中完成提案挑选、6 色调色板（含实时 WCAG 对比度检测）、字体/骨架/表面/圆角调校、10 种特效试玩、个人写真/画廊/Logo 拖拽上传与脱敏词设置。

### 首选流程：本地 Preference Studio 网页往返

1. **草拟 `<work_dir>/proposals.json`（3 个量身定制方向）**：
   - 快速阅读候选人提供的旧简历或口述材料，提炼脱敏后的姓名、角色定位、代表公开数字与机构名称（**仅作本地预览，严禁写入真实手机号或未脱敏敏感信息**；结构可参考仓库示例 [`examples/sample-proposals.json`](../examples/sample-proposals.json)）。
   - 结合候选人经历气质，生成 3 套差异化的设计提案（包含 `theme_base`、6 色 `design_tokens`、`effects` 与 `rationale`）、`detected_assets` 与 `suggested_redact_terms`。
2. **后台启动 Preference Studio**：
   ```bash
   python3 scripts/preference_ui.py <work_dir> --daemon
   ```
   脚本会自动寻找空闲端口（默认从 `5150` 起）、等待 `/api/health` 就绪并输出 `URL: http://127.0.0.1:<port>`。向用户展示该本地 URL 与 3 套提案的简明对比，邀请用户在浏览器内完成调校与图片上传。
3. **阻塞等待用户确认并读取 `<work_dir>/preferences.json`**：
   ```bash
   python3 scripts/preference_ui.py <work_dir> --wait-only
   ```
   用户点击「确认偏好并回传给 AI」后，工作台会原子写入 `<work_dir>/preferences.json`，同时将网页端拖拽上传的个人照片、画廊作品照与补充 Logo 保存至 `<work_dir>/uploads/` 并登记在 `assets.uploaded`。
4. **收尾关闭后台服务**：
   ```bash
   python3 scripts/preference_ui.py <work_dir> --shutdown
   ```
5. **按 `build_mode` 分流建站**：
   - `build_mode == "renderer"`：进入 Step 1–3，最终运行 `render_portfolio.py portfolio.json -o ./dist --preferences <work_dir>/preferences.json`。
   - `build_mode == "bespoke"`（或用户填写了 `custom_effects_note` / `reference_urls` / 定制版式）：完成 Step 1–2 后，先运行 `render_portfolio.py portfolio.json --audit-only --preferences <work_dir>/preferences.json` 通过隐私与数字硬门禁，再由 Agent 手工精雕专属 HTML/CSS/JS。

### 离线与纯对话降级方案

- **离线 HTML 导出（无本地端口访问环境）**：
  ```bash
  python3 scripts/preference_ui.py <work_dir> --export-html <work_dir>/preferences-studio.html
  ```
  生成单文件离线工作室网页，用户调好后点击「下载 preferences.json」或「复制 JSON」发回。
- **纯对话 4 维访谈（仅当用户明确要求纯文本交流时使用）**：依次确认（1）视觉方向（5 套内置主题或自定义 6 色 + 字体/骨架/表面/圆角）、（2）素材与语言板块（双语/单语、7 大板块开关、肖像与 Logo）、（3）1–3 个互动特效（从 10 种特效中选择或自创）、（4）公网隐私红线（脱敏词与手机号默认不公开）。

---

## Step 1：事实提取与公网保密分级

对照 [`references/conventions.md`](references/conventions.md) 的三把尺子（证据等级 A/B/C/P、保密分级 🟢/🟡/🔴、动词力度 L1/L2/L3）盘点候选人材料：

1. **严禁越界泄密**：网站只保留可公开事实（官网/新闻/开源项目/公开成果）、纯方法论描述与本人独立作品数据。雇主内部经营业绩（🔴）、未公开方案、客户/同事姓名、C/P 级待核或估算指标一律剔除或降级。
2. **雇主实习只讲公开版与方法**：只描述“本人做了什么、用了什么方法、角色边界是什么”，不暴露内部营收、毛利、达成率或未公开项目代号；将内部代号列入 `--redact` 或 `preferences.json` 的 `privacy.redact_terms`。
3. **手机号默认不上公网**：公开网页默认只放邮箱、个人主页、GitHub/LinkedIn 等公开链接。仅当用户明确授权公开工作电话时，才启用 `--allow-phone`。
4. **动词与真实边界对齐**：不把 L2 协同参与写成 L3 独立主导，不把小范围试点写成全量上线。
5. **可选联动 `experience-library`**：若用户已有 [`qingyangalan16-arch/resume-skills`](https://github.com/qingyangalan16-arch/resume-skills) 的经历素材库，可先用其 `export_public_kb.py --mode public` 导出公开白名单，并在 Step 3 传入 `--audit-library <素材库目录>` 叠加全量禁用数字与词条红线核验；**未安装素材库时无需任何前置，完全独立运行**。

---

## Step 2：编写 `portfolio.json` 与自动搜集官方 Logo

对照 [`references/portfolio-schema.md`](references/portfolio-schema.md) 将已脱敏的结构化内容写入 `portfolio.json`（双语字段使用 `{"zh": "...", "en": "..."}`，支持 `**加粗**` 与标题 `*强调*`）。

### 公司 / 高校官方 Logo 自动搜集指引

- **优先使用用户在 Studio 上传的 Logo**：`render_portfolio.py --preferences` 会自动把 `uploads/logos/` 中的图片复制到输出目录 `images/uploaded/logos/` 并匹配挂载。
- **自动搜集缺失的官方 Logo**：当 `assets.auto_fetch_logos` 开启且经历/教育条目未提供 `logo` 时，可从机构官网、高校官方校徽/VI 页面或 Simple Icons 下载官方 SVG/PNG Logo（或高清站点图标），统一保存至站点输出目录的 `images/logos/<slug>.<ext>`（在 `portfolio.json` 中填写相对路径 `"images/logos/<slug>.<ext>"`），并生成 `images/logos/SOURCES.md` 记录来源 URL 与归属说明，**切勿直接引用易失效或防盗链的第三方热链**。
- **底色与优雅回退**：透明底深色 Logo 建议设置 `"logo_bg": "#ffffff"`（或按反白 Logo 设置品牌底色），确保在 `studio-noir`、`pull-lamp` 暗夜模式、`featured` 反白卡片及黑白打印模式下清晰可见；无法稳定获取官方 Logo 时留空 `"logo": ""` 并保留 `org_short`，渲染器会自动优雅回退为文字徽标而绝不破图。

---

## Step 3：运行安全审计门禁并生成网站（或手工精雕 + `--audit-only`）

`scripts/render_portfolio.py` **默认必跑基础公网安全审计**（拦截 `🔴`/`🚫`、未传 `--allow-phone` 时的 11 位手机号，以及 `--redact` / `preferences.json` 指定的脱敏词），任一阻断项命中即以退出码 `1` 中止。

### 5 套内置主题与 10 种零依赖互动特效

- **5 套主题底座**：`editorial-warm`（暖纸杂志）、`editorial-sage`（鼠尾草极简）、`studio-noir`（暗房美术馆）、`swiss-bento`（瑞士网格 Bento）、`playful-zine`（独立 Zine 拼贴）——均可叠加自定义 6 色 `palette`、`typography`、`layout`、`surface_style`、`density` 与 `radius`。
- **10 种可组合特效（建议精选 1–3 个）**：`slot-machine`、`custom-cursor`、`pull-lamp`、`stamp`、`polaroid-gallery`、`scroll-progress`、`card-tilt`、`magnetic-buttons`、`typewriter-headline`、`confetti-contact`。全部原生 CSS/JS 实现，自动适配 `prefers-reduced-motion: reduce`、触屏设备与 `@media print` 黑白打印样式。

### 常用命令

```bash
# 1. 结合 Preference Studio 确认单渲染（自动套用自定义 design_tokens、板块开关与上传图片）
python3 scripts/render_portfolio.py portfolio.json \
  -o ./dist \
  --preferences ./preferences.json

# 2. 纯 CLI 指定主题、特效与脱敏词
python3 scripts/render_portfolio.py portfolio.json \
  -o ./dist \
  --theme swiss-bento \
  --effects slot-machine,scroll-progress,confetti-contact \
  --redact 内部代号北极星

# 3. 单文件自包含模式（CSS/JS 内联到单个 HTML，适合快速发给面试官预览）
python3 scripts/render_portfolio.py portfolio.json \
  -o ./dist/portfolio.html \
  --preferences ./preferences.json \
  --single-file

# 4. 仅运行安全审计门禁（不写文件，适合 Agent 手工精雕专属 HTML/CSS/JS 前做硬校验）
python3 scripts/render_portfolio.py portfolio.json \
  --audit-only \
  --preferences ./preferences.json

# 5. 可选联动 experience-library 素材库做全量禁用数字与敏感词复核
python3 scripts/render_portfolio.py portfolio.json \
  -o ./dist \
  --preferences ./preferences.json \
  --audit-library /path/to/experience-library
```

---

## Step 4：部署上线

- **Vercel / Netlify**：直接将多文件输出目录 `./dist` 作为静态站点根目录部署（无需构建命令，零外部依赖）。
- **GitHub Pages**：将 `./dist` 推送至 `gh-pages` 分支或仓库 `docs/` 目录开启 Pages；记得确保 `images/`（含 `images/uploaded/` 与 `images/logos/`）随页面一同提交。
- **单文件分享**：使用 `--single-file` 生成独立 `.html` 文件直接分享或本地浏览器打开（注意若有本地图片上传，多文件目录部署更为稳妥）。

---

## 常见避坑清单

- **跳过 Step 0 直接套默认模板**：容易产出千篇一律的简历页；务必先通过 `preference_ui.py` 确认个人风格、素材与互动记忆点。
- **同时开启过多互动特效**：建议精选 **1–3 个**契合个人气质的特效，避免页面视觉过载。
- **未经过按需加载就自动嵌入第三方 AI iframe**：会拖慢首屏并触发多余外部请求；`projects.ai_assistant.iframe_url` 默认通过 `data-demo-launch` 仅在访客点击后才注入 `iframe.src`。
- **忘记传递 `--redact` 或检查 `🔴` 标记**：在独立模式下务必把前雇主内部项目代号和未公开指标列入 `privacy.redact_terms` 或 `--redact` 做最后一道硬拦截。
