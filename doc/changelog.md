# Changelog

## 2026-12-09

- 计划更新并实施：Scientific Program Committee 加入 Sean Simpson（Wake Forest，用户告知确认参加）。经用户确认后发布。
- 计划更新并实施：Bingxin Zhao 的头像缩小，让整个头放进圆里；Shitao Fan 前加 Dr.（用户要求）。经用户确认后发布。
- 计划更新并实施：Scientific Program Committee 加入 Jun Young Park（Toronto，用户告知确认参加）。经用户确认后发布。

## 2026-12-08

- 计划更新并实施：Scientific Program Committee 去掉 Tim Johnson（用户告知可能来不了）。Sean Simpson 和 Jun Young Park 待定，暂不列出。经用户确认后发布。
- 计划更新并实施：Organizing Committee 和 Scientific Program Committee 改为每行 6 个（窄屏 4/3/2 列），Keynote 不变（用户要求）。经用户确认后发布。
- 计划更新并实施：Scientific Program Committee 加入 15 位已接受邀请的成员（用户告知），全部按姓氏字母排序。经用户确认后发布。

## 2026-12-06

- 计划更新并实施：Scientific Advisory Panel 改名为 Scientific Program Committee，加入已接受邀请的 Benjamin Risk（Emory）。只列已接受的人。经用户确认后发布。

## 2026-12-04

- 计划更新并实施：Organizing Committee 加入 Joshua Lukemire、Jeremy Rubin、Shitao Fan（用户给出主页）。经用户确认后发布。
- 计划更新并实施：Where to stay 加 Cambria Hotel College Park 团体价（$149/晚另加 13% 税）和团体预订链接（用户转来的酒店确认邮件）。经用户确认后发布。

## 2026-12-01

- 计划更新并实施：页眉右侧的 UMB 校级 logo 换成 School of Medicine 官方白色 logo（UMSOM 品牌页的 SVG）。经用户确认后发布。
- 计划更新并实施：页眉在 SPH logo 右边加 UMB 横版 logo。用户告知已得到 School of Medicine 的使用许可，经用户确认后发布。
- 计划更新并实施：去掉 logo 的白色底板，换成两个官方反白版 logo 直接放在照片上（用户看过效果后决定保留），经用户确认后发布。

## 2026-11-23

- 计划更新并实施：关闭草稿模式（`draft: false`，用户决定），去掉页面顶部的草稿提示和 `noindex`。经用户确认后发布。
- 计划更新并实施：页眉的 UMD 文字标换成 SPH Communications 提供的 SPH 彩色 logo。经用户确认后发布。

## 2026-11-17

- 计划更新并实施：联系人邮箱改为 shitao.fan@som.umaryland.edu，地点改为 MPRC（Maryland Psychiatric Research Center, University of Maryland School of Medicine, Catonsville, MD）（用户要求）。经用户确认后发布（2026-11-17）。
- 计划更新并实施：Organizing Committee 加入 Co-Chairs Shuo Chen 和 Tianzhou Ma；人员卡片支持可选的 `role`。经用户确认后发布（2026-11-17）。

## 2026-11-16

- 计划更新并实施：样式和脚本链接加上按文件内容生成的版本号，避免更新后浏览器继续用旧缓存。经用户确认后发布（2026-11-17）。
- 计划更新并实施：压缩图片。Keynote 照片改为本地 240 px 文件，页眉背景图缩到 1600 px 宽并改为 WebP（图片总量约 1.48 MB 降到约 380 KB）。经用户确认后发布。
- 计划更新并实施：Keynote 加入 Ying Guo（Emory University，用户告知）。经用户确认后发布。

## 2026-11-12

- 计划更新并实施：Keynote 加入 Paul Taylor（NIMH Scientific and Statistical Computing Core 主任，用户告知）。经用户确认后发布（2026-11-13）。

## 2026-11-06

- 计划更新并实施：Keynote 和委员会名单的人名改为黑色，不用 UMD 红。经用户确认后发布。
- 计划更新并实施：页眉背景换成用户提供的两张樱花图并交替显示，去掉大脑图；删除 Student Support 版块和 3 个页眉按钮（Travel Award Application、Travel Info、ASA/SDSI special issue）；参考历届 SMI 重写页面文字，不再沿用 2026 原文。经用户确认后发布。
- 计划更新：Hongtu Zhu 已确认担任 Keynote（用户告知）。
- 计划更新并实施：Important Dates 按 2026 日期加一年填写；网站上线日期（加一年后为 2026 年 9 月，已过）改为 November 2026。短课程截止日期按 2026 日期表的 March 01（2026 版块里的 March 20 是未同步的旧值）。
- 计划更新：改为严格沿用 SMI 2026 的单页版式和 tab；写入会议日期、会场、酒店、Keynote、页眉图片和联系人要求。
- 按 2026 结构重建为单页：7 个导航项、4 个日程 tab、相同版块顺序，配色改为 UMD。移除上一版的多页和 Past Meetings。构建前自动清空 `_site`；外部链接检查把 401/403/429 列为需人工核对。经用户确认后发布。

## 2026-11-04

- 新建 `doc/plan.md` 草案：分析 SMI 2026 参考站，提出托管、技术栈、页面结构、里程碑、验收标准和待确认决策。尚未开始写网站代码，也未创建仓库。
- 计划更新：确认 Eleventy + YAML 和页面结构；开始本地实现 M1。主办方确认前保持草稿模式（提示条 + `noindex`）。仓库归属未定，暂不部署。
- 完成 M1 本地版：5 个页面、YAML 内容文件、数据校验、链接检查、部署 workflow、README。smoke 和外部链接检查通过。部署 workflow 尚未实际运行。
- Past Meetings：2023 和 2019 的原链接分别返回 404 和 410，已去掉链接，只保留文字。
- 计划更新：仓库先放个人账号 `waterism211/smi-2027`（公开仓库），用 GitHub Actions 部署草稿版。
- 已创建公开仓库并部署草稿版到 https://waterism211.github.io/smi-2027/ ，部署 workflow 运行成功。
