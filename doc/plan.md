# SMI 2027 网站计划

状态：**已按 SMI 2026 版式重建并发布（2026-11-06，用户确认发布）**；仍为草稿模式：https://waterism211.github.io/smi-2027/ （公开仓库 `waterism211/smi-2027`；保持草稿模式，Section 确认前不对外推广；之后可转移到 ASA-SII 组织）
最后更新：2026-11-04

## 1. 目标

为在 University of Maryland, College Park 举办的 ASA Statistical Methods in Imaging (SMI) 2027 建一个 GitHub Pages 托管的会议网站，内容框架参考 SMI 2026，并让组委会在会议筹备期内能方便地更新。

## 2. 参考站 SMI 2026 的情况

来源：`ASA-SII/website` 仓库的 `ASA-SII-2026/`，线上地址 https://asa-sii.github.io/website/ASA-SII-2026/

| 项目 | 现状 | 对 2027 的含义 |
|---|---|---|
| 结构 | 单个 `index.html`，2673 行、272 KB，CSS 和 JS 全部内联 | 沿用内容框架，不沿用单文件维护方式 |
| 日程 | 约 1170 行手写 HTML，总览和分日 tab 各写一份 | 改为数据文件生成，避免两处不一致 |
| 投稿 | 9 个 Google Forms 链接 | 继续用表单，网站不收集数据 |
| 注册 | 跳转 ASA 的 MemberSuite 活动页 | 网站不处理支付，只放链接 |
| 图片 | 人物照片大多外链到各校网站 | 经本人同意后存入本仓库，避免失效 |
| 托管 | 仓库根目录 legacy Pages，无 license | 代码不直接复制，需要复用时先征得同意 |

内容版块：About、Important Dates、Schedule、Call for Student Papers、Call for Posters、Call for Short Courses、Keynotes、Organizing Committee、Scientific Advisory Panel、Institutional Support、Student Support、Proceedings（SDSI 特刊）、Travel & Accommodation、Group Photos、Contact。

## 2a. 版式决定（2026-11-06，用户确认）

导航、版块顺序、日程 tab 和页面样式严格沿用 SMI 2026：单页长站，导航为 About、Important Dates、Schedule、Call for Papers、Committee、Sponsors、Contact；日程为 All Days、Day 1–3 共 4 个 tab。此决定取代第 3 节的多页结构和自定义视觉，Eleventy + YAML 不变。

- 只替换配色为 UMD 红和金。Important Dates 单独成段（2026 本来如此）。
- 会议：June 2-4, 2027；会场 Adele H. Stamp Student Union；酒店 The Hotel at the University of Maryland；Keynote：Hongtu Zhu（用户告知本人已确认，2026-11-06）；Paul Taylor（NIMH，用户告知，2026-11-12）；Ying Guo（Emory，用户告知，2026-11-16）。
- 页眉背景放 DC 风景图、Maryland 标志和大脑图片。Contact 放用户本人信息，邮箱 shitao.fan@som.umaryland.edu，地点 Maryland Psychiatric Research Center (MPRC), University of Maryland School of Medicine, Catonsville, MD（2026-11-17 用户更新）。
- 日期规则（2026-11-06，用户确认）：Important Dates 取 2026 的日期加一年；会议日期不变；加一年后已过去的放当月（November 2026）。
- 2026 中未确认的内容（表单、资助金额、特刊、赞助）不照抄，写待公布。
- 与 2026 的差异：页眉加 DC 背景和 Maryland 标志；顶部保留草稿提示；没有内容的部分（获奖名单、合影、PDF、社交图标、电话）暂不显示；修复 2026 的错别字和页脚链接不可见问题。
- 内容调整（2026-11-06，用户确认）：
  - 页眉背景换成用户提供的两张樱花图（杰斐逊纪念堂、华盛顿纪念碑），两张交替淡入淡出；去掉大脑图。图片来源和授权待用户确认，正式对外前需解决。
  - 删除 Student Support 版块（其中的 Proceedings 一并删除）。
  - 页眉按钮删除倒数第 1、2、4 个：Travel Award Application、Travel Info、ASA/SDSI special issue。导航栏和 Travel & Accommodation 版块不变。
  - 人名（Keynote 和委员会名单）用黑色，不用 UMD 红（用户要求）。
  - 图片加载慢（2026-11-16，用户要求压缩）：Keynote 照片不再外链，下载各自官方主页上的照片，缩到 240 px（头像显示 120 px 的 2 倍）后存入 `src/assets/img/keynotes/`；页眉两张背景图缩到 1600 px 宽并重新压缩。照片仍来自本人所在机构的官方主页，正式对外前请本人确认可用。
  - Organizing Committee（2026-11-17，用户告知）：Shuo Chen（University of Maryland School of Medicine）和 Tianzhou Ma（University of Maryland, College Park）任 Co-Chairs。人员卡片加一个可选的 `role` 字段，显示在单位上方。照片取自两人官方主页，裁成 240 px 方形存入 `src/assets/img/committee/`。
  - 页眉 logo（2026-11-23）：SPH Communications（Amy）建议用 SPH logo，并提供了文件（彩色、反白 PNG 和 SVG）。页眉的 Wikimedia UMD 文字标换成 SPH 彩色 logo，仍放在白色底板上（UMD 规定不放在杂乱的照片背景上）。只裁掉文件四周的透明空白并缩小到网页尺寸，logo 本身不改。SVG 里嵌的是位图，不比 PNG 清晰，不使用。
  - 第二个 logo（2026-12-01，用户要求）：用户下载的 UMB-logos-ALL.zip 只有 University of Maryland, Baltimore 校级 logo，没有 School of Medicine 专用 logo。按用户“选一个合适的和 UMD 的并排放在右边”，选彩色横版 `UMB-logo_horizontal.png`，与 SPH logo 并排放在同一块白色底板上（窄屏自动上下排）。只裁透明边距、缩小尺寸，不改 logo。UMB 规定使用前须经 OCPA（branding@umaryland.edu）批准，且原则上一份材料只放一个 logo，所以先只在本地做，截图送审，批准后再发布。用户告知已得到 School of Medicine 的使用许可（2026-12-01），据此发布。
  - 换成 School of Medicine logo（2026-12-01，用户指出发布的是 UMB 校级标，不是 SOM 标）：改用 UMSOM 官网品牌页上的官方白色 SVG（`UM_School_Medicine_white.svg`，矢量、无脚本），文件不做改动。UMB 校级 logo 撤下。
  - Organizing Committee 加 3 人（2026-12-04，用户给出主页链接）：Joshua Lukemire（Emory Biostatistics and Bioinformatics, Assistant Research Professor）、Jeremy Rubin（UMD Epidemiology and Biostatistics, Assistant Professor）、Shitao Fan（MPRC, University of Maryland School of Medicine，与 Contact 一致）。不设 role，排在两位 Co-Chair 之后。Rubin 和 Fan 的照片取自各自主页，裁成 240 px 方形存入 `src/assets/img/committee/`；Emory 网站拒绝脚本下载，Lukemire 的照片直接引用 Emory 主页上的图片地址。
  - Scientific Program Committee（2026-12-06，用户转来 Shuo Chen 发出的 14 份邀请和回复）：版块标题 Scientific Advisory Panel 改为 Scientific Program Committee，与邀请信一致（用户决定）；数据键 `advisory` 改名 `program_committee`。只列已接受的人，其他人回复接受后再逐个加（用户决定）。目前接受：Benjamin Risk（Emory Biostatistics and Bioinformatics, Associate Professor），照片同 Lukemire 一样直接引用 Emory 主页图片地址。Liza Levina 已婉拒；其余 12 人（Lindquist、Ombao、Guindani、Yuping Wang、Shinohara、Bingxin Zhao、Srivastava、Krafty、Jian Kang、Tim Johnson、Vandekar、Panpan Zhang）回复截止 2026-12-11，尚未回复。
  - Sean Simpson 确认参加（2026-12-09，用户告知）：加入 Program Committee，单位 Biostatistics and Data Science, Wake Forest University School of Medicine，照片取自其 Wake Forest 主页，裁成 240 px 方形。至此待定名单已清空。
  - 照片和称呼（2026-12-09，用户要求）：Bingxin Zhao 原照片头顶贴着上边，圆形头像里头不全，改为缩小后放进圆里，头顶上方用原图背景色模糊补边。Organizing Committee 的 Shitao Fan 前加 Dr.。
  - Jun Young Park 确认参加（2026-12-09，用户告知）：加入 Program Committee，单位 Statistical Sciences and Psychology, University of Toronto。多伦多大学网站拒绝脚本下载照片，改用他本人网站（junjypark.github.io）上的同一张照片，裁成 240 px 方形。Sean Simpson 仍待定。
  - Program Committee 名单调整（2026-12-08，用户告知）：Tim Johnson 可能因家事来不了，从名单去掉，照片文件一并删除。Sean Simpson（Wake Forest，Sean.Simpson@wfusm.edu）和 Jun Young Park（Toronto，junjy.park@utoronto.ca）待定，接受后再加。
  - 人员卡片排版（2026-12-08，用户要求）：除 Keynote 外，Organizing Committee 和 Scientific Program Committee 每行 6 个。这两个网格加 `compact` 样式：卡片内边距、头像（96 px）和字号缩小，以便 6 列放得下；屏幕变窄时依次改为 4、3、2 列。Keynote 保持原样。
  - Program Committee 新增 15 人（2026-12-08，用户告知已接受）：Yi Zhao（Indiana）、Yize Zhao（Yale）、Zhengwu Zhang（UNC）、Tingting Zhang（Pitt）、Russell T. Shinohara（Penn）、Brian Caffo（JHU）、Hernando Ombao（KAUST）、Panpan Zhang 和 Simon Vandekar（Vanderbilt）、Jian Kang 和 Timothy Johnson（Michigan）、Michele Guindani（UCLA）、Bingxin Zhao（Penn）、Anuj Srivastava（JHU）、Seonjoo Lee（Columbia），共 15 人。整个 Program Committee 按姓氏字母排序。照片取自各自机构主页（Zhengwu Zhang、Anuj Srivastava 取自本人网站），裁成 240 px 方形存入 `src/assets/img/committee/`；Penn DBEI 和 JHU Malone Center 拒绝脚本下载，Shinohara 和 Caffo 的照片直接引用原图地址。JHSPH 的 Caffo 主页返回 404，链接改用 Malone Center 页面。还未回复：Martin Lindquist、Yuping Wang、Rob Krafty。
  - 酒店团体价（2026-12-04，用户转来 Cambria 酒店与 UMD Travel Services 已签好的团体协议邮件）：Where to stay 加 Cambria Hotel College Park，团体价 $149/晚（另加 13% 住宿税），5 间单床、5 间双床，链接是酒店给的团体预订页 https://www.choicehotels.com/reservations/groups/IS10Q9 。房费、税和停车费由参会者自付。The Hotel at the University of Maryland 保留不变。
  - 去掉白色底板试看（2026-12-01，用户要求“白色背景都扣掉看一眼”）：两个 logo 都换成官方反白版（SPH `SPH Logo Reversed.png`、UMB `UMB-logo_horizontal_whiteWcolor.png`），直接放在照片上。注意 UMD 规定不要放在杂乱或低对比度背景上，用户看过效果后决定保留（2026-12-01），已知 SPH 反白版的红色 “SCHOOL OF PUBLIC HEALTH” 在照片上对比度偏低。
  - 样式和脚本链接加版本号（2026-11-16，用户同意）：GitHub Pages 允许浏览器缓存 10 分钟，更新后旧样式可能指向已删除的图片。版本号取 `site.css`、`site.js` 内容的哈希，内容变了链接就变。
  - 页面文字不再沿用 2026 原文，参考历届 SMI（2018、2022、2024、2025 官网和 Section 页面）重写。只陈述历届已发生的事实；2027 未确认的规则（奖金、资格、投稿要求）写“随表单公布”。导航、版块顺序和样式不变。
- CSS 和 JS 取自 2026 原文件（该仓库无 license，同属 ASA-SII 会议系列，建议向 Section 确认）。

## 3. 建议方案（待确认）

### 托管

新建独立仓库，用 GitHub Actions 部署到 Pages，再请 ASA SI Section 在 `statsinimaging.org/events_smi/` 和 `ASA-SII/website` 的 README 加入口。

当前账号 `waterism211` 对 `ASA-SII/website` 只有 pull 权限，无法直接推送。仓库放在哪个账号或组织下见第 6 节。

### 技术栈

Eleventy 静态站点 + YAML/Markdown 内容文件，构建产物是纯 HTML/CSS，只有移动端菜单和日程 tab 用少量原生 JS。

```text
src/
  _data/      # dates, schedule, speakers, committee, sponsors, calls, travel 的 YAML
  pages/      # 各页面模板和 Markdown 正文
  assets/     # CSS、图片、PDF
scripts/      # 数据校验
.github/workflows/deploy.yml
doc/          # plan.md, changelog.md
```

组委会成员日常只改 YAML，可以直接在 GitHub 网页上编辑。

### 页面

| 页面 | 内容 | 上线阶段 |
|---|---|---|
| Home | 会议名称、日期地点、公告、关键日期、主要按钮 | M1 |
| Calls | 特邀专题、海报、短课程、学生论文奖 | M1 |
| Venue & Travel | 会场、交通、酒店 | M1 框架，M2 补全 |
| Committee | 组委会、顾问委员会 | M1 |
| Speakers | Keynote、特邀报告人 | M2 |
| Registration | 费用、截止日期、注册链接 | M2 |
| Student Support | 旅费资助、奖项、特刊 | M2 |
| Sponsors | 资助方及致谢 | M2 |
| Program | 分日日程、PDF 下载 | M3 |
| Past Meetings | 历届链接 | M1 |

### 视觉

使用 UMD 配色（红、金、黑、白，具体色值以 UMD 官方品牌指南为准）。UMD 校徽的使用需先按学校规定确认；未确认前只用文字标题。

## 4. 里程碑

会议日期未定，下面的时间按“与 2026 一样在 6 月初举办”估算，日期确定后调整。

| 里程碑 | 内容 | 目标时间 |
|---|---|---|
| M0 | 确认本计划和第 6 节的决策 | 2026-11 |
| M1 | 首发：日期地点、Calls、Committee 可上线 | 2026-11 至 12 月 |
| M2 | Keynote、注册、酒店、学生资助 | 2027-01 至 03 月 |
| M3 | 完整日程、PDF、海报列表 | 2027-04 至 05 月 |
| M4 | 会后：合影、获奖名单、归档 | 会后 1 个月内 |

SMI 2026 的网站在 2025 年 9 月上线，约为会前 9 个月。按同样的会期，2027 已经晚于这个节奏，所以 M1 应尽快发布，内容不全也可以先上线。

## 5. 验收标准

本项目是静态网站，AGENTS.md 中训练、GPU、experiment 目录的规定不适用；先计划、先 smoke、失败显式暴露的原则照常执行。

**Smoke（每次构建）**
- Eleventy 构建成功。
- YAML 数据校验：缺少必填字段、日程引用了不存在的报告人时，构建直接失败。
- 内部链接和锚点全部有效。

**上线前（每个里程碑）**
- 外部链接检查（表单、注册、酒店），失败项必须人工处理。
- 375 px 和 1280 px 宽度下无横向滚动，导航可用。
- 浅色背景上文字对比度达到 WCAG AA，图片有 alt 文本。
- 仍未确定的信息明确标为 TBA，不留占位假内容。

## 6. 待确认的决策

1. 会议日期、会场，以及 SMI 2027 由 UMD 主办是否已获 ASA SI Section 确认（公开渠道未查到 2027 的地点）。
2. ~~仓库归属：个人账号、新组织，还是 ASA-SII 组织。~~ 已确认（2026-11-04）：先放个人账号 `waterism211/smi-2027`，日后视 Section 意见转移。
3. 网址：`github.io` 地址、`statsinimaging.org/SMI-2027`，还是自有域名。
4. 谁负责更新内容，是否有不熟悉 Git 的组委会成员。
5. ~~技术栈：Eleventy + YAML，或沿用 2026 的单文件 HTML。~~ 已确认（2026-11-04）：Eleventy + YAML，页面结构按第 3 节。
6. 网站语言：建议只做英文。M1 先按英文实现。

决策 1 确认前，站点保持草稿模式：`site.yml` 中 `draft: true`，页面显示草稿提示并带 `noindex`；未确定的信息一律写 TBA。

更新（2026-11-23，用户决定）：关闭草稿模式（`draft: false`），去掉草稿提示和 `noindex`。此时 Section 尚未书面确认主办，正在通过 Panpan Zhang 联系；网址之后可能迁到 `www.statsinimaging.org/SMI-2027/`。

## 7. 风险

| 风险 | 应对 |
|---|---|
| 主办信息未正式公布就上线 | 决策 1 确认前，站点不公开或不向外推广 |
| 只有一人会维护 | 内容与模板分离，并写一页维护说明 |
| 外链（酒店、表单）失效 | 上线前检查，会前再查一次 |
| 使用人物照片和校徽未获同意 | 上线前逐项确认，未确认的不放 |
| 联系邮箱或投稿数据泄露 | 仓库不存放投稿内容和个人信息 |

## 8. 下一步

1. ~~本地完成 M1（Home、Calls、Venue & Travel、Committee、Past Meetings）并通过 smoke。~~ 已完成（2026-11-04）。
2. ~~确定仓库归属后建仓库并部署。~~ 已完成（2026-11-04），部署 workflow 运行成功。
3. ~~正式对外前把 `draft` 改为 `false`。~~ 用户决定于 2026-11-23 关闭草稿模式。仍待：Section 确认主办和网址、表单与注册链接、委员会名单、页眉照片授权。
4. M2 页面和日程数据校验（报告人引用）随对应内容一起加入，M1 没有日程数据。
