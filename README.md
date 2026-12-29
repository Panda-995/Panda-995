<div align="center">

<img src="https://avatars.githubusercontent.com/u/101494981?v=4" alt="Panda-995" width="88" height="88" style="border-radius:50%;border:3px solid #6366f1;">

# 🐼 熊猫不是猫QAQ

**玩 NAS 十年 · 写教程 1000+ 篇 · 自托管爱好者**

[![Followers](https://img.shields.io/github/followers/Panda-995?style=flat-square&label=Followers&logo=github&color=6366f1)](https://github.com/Panda-995/followers)
[![Stars](https://img.shields.io/github/stars/Panda-995?style=flat-square&label=Total%20Stars&color=0ea5e9)](https://github.com/Panda-995?tab=repositories)
[![Repos](https://img.shields.io/github/repos/Panda-995?style=flat-square&label=Projects&color=10b981)](https://github.com/Panda-995?tab=repositories)
[![Since](https://img.shields.io/badge/since-2022.03-6366f1?style=flat-square)](https://github.com/Panda-995)
[![值得买百大](https://img.shields.io/badge/%E5%80%BC%E5%BE%97%E4%B9%B0-%E8%BF%9E%E7%BB%AD%E4%B8%A4%E5%B9%B4%E7%99%BE%E5%A4%A7-ff6b35?style=flat-square)](https://zhiyou.smzdm.com/member/9256201282/)

[🛒 值得买主页](https://zhiyou.smzdm.com/member/9256201282/) · [🪞 镜像仓库 ghcr.io](https://github.com/Panda-995?tab=packages) · 📱 微信公众号 **Panda不是猫**

</div>

---

## ⭐ 精选项目

### 🍊 小橘记账 · 个人与家庭记账

<div align="center">
<img src="https://raw.githubusercontent.com/Panda-995/xiaoju-ledger/main/docs/screens/web.png" alt="小橘记账" width="100%">
</div>

> 早上用手机记一杯咖啡，晚上在电脑上对照账单，月底再看看钱都花在了哪里。账本可以只留在手机里，也可以和家人共用 NAS 上的一本。

- **三种用法** —— 手机本机记账（离线可用）、多台安卓设备走 WebDAV 同步、部署网页端后和家人共用同一本账
- **看账与记账** —— 总览把月结余、收支和净资产放在一起，点每日支出图直接核对当天流水；支持转账、分账、借贷、报销和多币种，可导入微信、支付宝账单
- **自托管** —— Docker Compose 一键部署（`ghcr.io/panda-995/homeledger`，AMD64 / ARM64），安卓端为原生界面，支持 Android 9 及以上

<div align="center">

**[📖 源码](https://github.com/Panda-995/xiaoju-ledger)** · [⬇️ 安卓 APK](https://github.com/Panda-995/xiaoju-ledger/releases/download/android-v0.2.2-test/HomeLedger-0.2.2-test.apk) · [🐳 部署说明](https://github.com/Panda-995/xiaoju-ledger#快速部署)

</div>

---

### 📦 KOLFlow · 达人商单管理系统

<div align="center">
<img src="https://raw.githubusercontent.com/Panda-995/KOLFlow/main/public/github.png" alt="KOLFlow" width="100%">
</div>

> 商单详情是主数据，往下自动同步待办、账单和资产；账单资产也能单独存在，删它不会反向动商单。

- **一条主线** —— 建单、跟进、结算都挂在商单详情上，不用在三个页面之间对账
- **数据不连坐** —— 账单和资产可以脱离商单独立存在，删账单不会动商单本身
- **模块齐全** —— 仪表盘 · 商单模板 · 待办日历 · 账单 · 品牌 · 资产库 · 数据统计 · 操作日志，另有 Android 客户端

<div align="center">

**[🌐 官网](https://kolflow.hicp.fun/)** · [📖 源码](https://github.com/Panda-995/KOLFlow) · [📝 使用教程](https://post.smzdm.com/p/a6zg63m0/)

</div>

---

### 🍃 Soundleaf · 声页（小说有声化工作室）

<div align="center">
<img src="https://raw.githubusercontent.com/Panda-995/Soundleaf/main/output/ui/01-library.png" alt="Soundleaf" width="100%">
</div>

> 丢一本 TXT/EPUB 进去，出来一本带章节导航的 M4B 有声书。全程自托管，不用 GPU，不用特权容器。

- **读音词典** —— 在正文里划选一个词，直接改多音字、人名、地名的读音，原文一个字都不动
- **片段级重生成** —— 改完某一句只重合成那几秒再拼回章节，其余片段原地不动
- **角色音色与响度** —— 引号内对白走角色音色、引号外回旁白，21 种情绪风格，导出前统一响度并封装 M4B 章节导航

<div align="center">

**[🌐 官网](https://soundleaf.kicp.fun/)** · [📖 源码](https://github.com/Panda-995/Soundleaf) · [🐳 部署文档](https://github.com/Panda-995/Soundleaf#docker-%E9%83%A8%E7%BD%B2)

</div>

---

## 🧰 全部项目

### 💡 主力自研

| 项目 | 说明 | 技术 | ⭐ |
| :--- | :--- | :--- | ---: |
| [obsidian-dashboard](https://github.com/Panda-995/obsidian-dashboard) | Obsidian 零配置仪表盘，自动扫库统计写作数据并出可视化 | CSS | 60 |
| [ai-writing-assistant](https://github.com/Panda-995/ai-writing-assistant) | 妙笔生花 · AI 写作助手，从纠错到逻辑重构的全方位建议 | TypeScript | 33 |
| [StarKids](https://github.com/Panda-995/StarKids) | 给女儿写的家庭任务积分系统，游戏化养好习惯 | TypeScript | 23 |
| [github-search-mirror](https://github.com/Panda-995/github-search-mirror) | GitHub 搜索镜像站，带 AI 摘要、翻译、收藏夹和评论 | TypeScript | 21 |
| [wechat-editor](https://github.com/Panda-995/wechat-editor) | 公众号像素风 Markdown 编辑器，内置 Gemini 助手 | TypeScript | 9 |
| [xiaoju-ledger](https://github.com/Panda-995/xiaoju-ledger) | 小橘记账 · 个人与家庭记账，Docker 自部署 + 安卓本机记账 | JavaScript | 0 |

### 🐳 Docker 化与自托管

| 项目 | 说明 | 技术 | ⭐ |
| :--- | :--- | :--- | ---: |
| [animal-world-cup](https://github.com/Panda-995/animal-world-cup) | 动物世界杯 Docker 化版，GHCR latest 多架构镜像 | HTML | 9 |
| [ZenTools](https://github.com/Panda-995/ZenTools) | 279 款在线工具箱 · [🌐 zentools.xyz](https://zentools.xyz) | HTML | 4 |
| [LikeGirlSite](https://github.com/Panda-995/LikeGirlSite) | LikeGirlSite 的 Docker + SQLite 轻量部署版 | JavaScript | 3 |
| [Treasure-Docker](https://github.com/Panda-995/Treasure-Docker) | Treasure 的 Docker 打包版，游戏逻辑原样不动 · [在线游玩](https://zewei94yomi.github.io/Treasure/) | JavaScript | 2 |
| [perler-beads](https://github.com/Panda-995/perler-beads) | 拼豆图纸生成器 · [🌐 桌面端](https://perlerbeads.zippland.com) | TypeScript | 1 |
| [balatro-nas](https://github.com/Panda-995/balatro-nas) | Balatro 网页版 NAS 部署封装，存档自动同步到 NAS | Python | 7 |
| [tianming](https://github.com/Panda-995/tianming) | 天命 的 Docker 部署版 · [在线游玩](https://misfit-user.github.io/tianming/) | JavaScript | 0 |

### 🔧 小实验与硬核玩具

| 项目 | 说明 | 技术 | ⭐ |
| :--- | :--- | :--- | ---: |
| [DP104-Studio](https://github.com/Panda-995/DP104-Studio) | TICKTYPE DP-104 的 Windows 托盘控制台 | Python | 11 |
| [RoomDeck](https://github.com/Panda-995/RoomDeck) | 聚会共享房间：文件、投票、屏幕共享、游戏和共绘画板 | Go | 5 |
| [NASflow](https://github.com/Panda-995/NASflow) | NAS 监控屏，Docker Agent 采只读信息喂给 ESP32-S3 | C | 3 |
| [Sunday98](https://github.com/Panda-995/Sunday98) | FOXORA Sunday98 键盘配置工具 · [⬇️ 安装包](https://github.com/Panda-995/Sunday98/releases/latest) | JavaScript | 0 |
| [Wiki-Flow](https://github.com/Panda-995/Wiki-Flow) | 现代化 Markdown WIKI，支持知识图谱和多级访问控制 | TypeScript | 0 |
| [synesthesia-canvas](https://github.com/Panda-995/synesthesia-canvas) | 把图形实时翻译成电子音乐的浏览器乐器 | TypeScript | 0 |

> Docker 化那一栏都是给不支持 Docker 的项目做的部署封装，原作者已在各自仓库标注。

---

## 🛠 技术栈

<div align="center">

| | | |
| :---: | :---: | :---: |
| ![TypeScript](https://img.shields.io/badge/TypeScript-8%20repos-3178C6?style=flat-square&logo=typescript&logoColor=white) | ![JavaScript](https://img.shields.io/badge/JavaScript-5%20repos-F7DF1E?style=flat-square&logo=javascript&logoColor=black) | ![Python](https://img.shields.io/badge/Python-3%20repos-3776AB?style=flat-square&logo=python&logoColor=white) |
| ![HTML](https://img.shields.io/badge/HTML-2%20repos-E34F26?style=flat-square&logo=html5&logoColor=white) | ![Go](https://img.shields.io/badge/Go-1%20repo-00ADD8?style=flat-square&logo=go&logoColor=white) | ![CSS](https://img.shields.io/badge/CSS-1%20repo-663399?style=flat-square&logo=css3&logoColor=white) |
| ![C](https://img.shields.io/badge/C-1%20repo-A8B9CC?style=flat-square&logo=c&logoColor=black) | ![Docker](https://img.shields.io/badge/Docker-ghcr.io-2496ED?style=flat-square&logo=docker&logoColor=white) | ![GHCR](https://img.shields.io/badge/Images-ghcr.io%2Fpanda--995-6366f1?style=flat-square&logo=github) |

React 19 · Next.js · FastAPI · Electron · PostgreSQL · Redis · Tailwind CSS · ESP32
极空间 / 绿联 / 群晖 / 威联通 / 铁威马

</div>

---

## 📝 关于我

主业电商运营，副业写点东西。在[什么值得买](https://zhiyou.smzdm.com/member/9256201282/)拿了**连续两年百大**，微信公众号 Panda不是猫，微信粉丝群 3000+ 人，长期混【docker聚集地】。

我这人比较实在：

- 自研项目基本都发 Docker 镜像到 `ghcr.io/panda-995`，也顺手帮一堆不支持 Docker 的项目做打包
- 写教程不为凑数，NAS 折腾了十年，踩过的坑才写
- 接广告，但不收烂钱，「我的生活所迫让我接广告，我的良知让我该骂就骂」
- 观点可能不够客气，但只针对事，不针对人

> 技能不压身，干货不掺水。

---

<div align="center">

**© Panda-995 · 保持好奇，持续折腾**

[GitHub](https://github.com/Panda-995) · [镜像仓库](https://github.com/Panda-995?tab=packages) · [值得买](https://zhiyou.smzdm.com/member/9256201282/) · 公众号 **Panda不是猫**

</div>
