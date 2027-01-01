<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1120,50:0284C7,100:38BDF8&height=155&section=header&text=RYU%20(ISA)&fontSize=42&fontColor=F8FAFC&fontAlignY=38&desc=Local-First%20AGI%20%C2%B7%20Zero-Dep%20Engines%20%C2%B7%20Privacy-First%20Apps&descAlignY=63&descSize=15&animation=fadeIn" width="100%" alt="Ryu (ISA)" />

<p>
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=680&height=30&lines=Brain%20%C3%97%20Aria%20%E2%80%94%20%E6%9C%AC%E5%9C%B0%E5%84%AA%E5%85%88%20AI%20%E4%BB%A3%E7%90%86%E6%A1%86%E6%9E%B6;Google%20Play%20%C2%B7%20PWA%204%20%E6%AC%BE%E7%B7%9A%E4%B8%8A%E6%87%89%E7%94%A8%E9%96%8B%E7%99%BC%E7%87%9F%E9%81%8B;Asharyu%20%E8%A8%AD%E8%A8%88%E7%B3%BB%E7%B5%B1%20%C2%B7%20TypeScript%20%E5%87%BD%E5%BC%8F%E5%BA%AB" alt="Typing SVG" />
</p>

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/English-Switch-1E293B?style=flat-square" alt="English" /></a>
  <a href="README.ko.md"><img src="https://img.shields.io/badge/한국어-Switch-1E293B?style=flat-square" alt="한국어" /></a>
  <a href="README.ja.md"><img src="https://img.shields.io/badge/日本語-Switch-1E293B?style=flat-square" alt="日本語" /></a>
  <a href="README.zh-TW.md"><img src="https://img.shields.io/badge/繁體中文-Active-0EA5E9?style=flat-square" alt="繁體中文" /></a>
</p>

<p>
  <a href="https://archive.ryuislabs.com/"><img src="https://img.shields.io/badge/作品集-ISA_Archive-0F172A?style=flat-square&logo=vercel" alt="作品集" /></a>
  <a href="https://archive.ryuislabs.com/resume"><img src="https://img.shields.io/badge/履歷-CV-10B981?style=flat-square" alt="履歷" /></a>
  <a href="https://ryuislabs.com/"><img src="https://img.shields.io/badge/工作室-RyuisLabs-6366F1?style=flat-square" alt="RyuisLabs" /></a>
  <a href="mailto:yunjonglyu@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EF4444?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/sponsors/yoonjonglyu"><img src="https://img.shields.io/badge/Sponsor-GitHub-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white" alt="Sponsor" /></a>
  <img src="https://komarev.com/ghpvc/?username=yoonjonglyu&color=0EA5E9&style=flat-square&label=VIEWS" alt="Profile Views" />
</p>

</div>

> **[RyuisLabs](https://ryuislabs.com/) 創辦人 & 獨立系統架構師** — 專注於設計與發佈**本地優先 AI 執行環境**、**零相依 TypeScript 引擎**以及**隱私保護跨平台產品**。

**📜 家族根源 & 數位典藏 — [全州柳氏數位典藏庫 (`jjryuarchive`)](https://yoonjonglyu.github.io/jjryuarchive/)** · [GitHub](https://github.com/yoonjonglyu/jjryuarchive)  
*「不忘其本，以現代之語彙銘刻傳承。」* 為永久保存因 1974 年安東水壩淹沒而中斷的自身宗族（**全州柳氏 水谷派**）21 代 71 位世系系譜、歷史記憶與聯合國世界記憶遺產文獻，親自建置並維運的開源數位典藏計畫。

---

## 🧠 旗艦 AI 專案 · Brain × Aria

**[Brain v2.2.1](https://github.com/yoonjonglyu/brain)** — 整合終端 CLI、Mission Control 網頁控制台、24/7 即時通訊（Telegram · Slack · Discord）與 OpenAI 相容閘道器的本地優先個人 AGI 框架，可選掛載單一自主人格 **Dolls (`Aria · 青龍`)**。

[![npm](https://img.shields.io/npm/v/ryuis-brain?style=flat-square&color=0EA5E9&logo=npm)](https://www.npmjs.com/package/ryuis-brain)
[![GitHub](https://img.shields.io/badge/GitHub-brain-181717?style=flat-square&logo=github)](https://github.com/yoonjonglyu/brain)
[![Case Study](https://img.shields.io/badge/作品集-架構詳解-10B981?style=flat-square)](https://archive.ryuislabs.com/work/brain)
[![CI](https://img.shields.io/github/actions/workflow/status/yoonjonglyu/brain/ci.yml?style=flat-square&label=CI)](https://github.com/yoonjonglyu/brain/actions/workflows/ci.yml)

<details>
<summary><b>快速開始 & 核心架構（XML v2.3.0 · Dolls · 多供應商路由 · RSI）</b></summary>

- **Zero-Coupling Dolls (`Aria`)**：`<= 280` tokens `<doll_identity>` 編譯器、fail-closed Heartbeat 沙盒（節省約 86% token）、有界演化與 `/doll rollback`。
- **高可靠執行環境**：XML Protocol v2.3.0、`/model sync` 動態路由（Google GenAI · Anthropic · OpenAI · OpenRouter · Ollama）、安全閉環 RSI（1–4）與跨平台 CI 與回歸測試。

- GitHub Release v2.2.1 強化執行與核准隔離、持久化復原、模型與上下文可靠性、租戶隔離、SaaS 回合收據及 Gateway、龍淵的穩定性，並承襲 v2.2.0 的認知方法論核心、模組化工作區應用及多語言目錄。 [GitHub Release v2.2.1](https://github.com/yoonjonglyu/brain/releases/tag/v2.2.1) · [官方網站](https://archive.ryuislabs.com/brain/) · [npm 套件](https://www.npmjs.com/package/ryuis-brain/v/2.2.1)

```bash
npm install -g ryuis-brain && brain
```

</details>

---

## 🎨 旗艦設計系統 · Asharyu

**[Asharyu Design System](https://github.com/yoonjonglyu/asharyu-design-public)** — 以韓國水墨畫和陰陽五行為靈感的設計系統，提供語意設計權杖、Web Components、React 18/19 元件、Figma 匯出及 AI 代理技能。

[![asharyu-design-token](https://img.shields.io/npm/v/asharyu-design-token?style=flat-square&logo=npm&label=asharyu-design-token&color=F59E0B)](https://www.npmjs.com/package/asharyu-design-token)
[![asharyu-design-web](https://img.shields.io/npm/v/asharyu-design-web?style=flat-square&logo=npm&label=asharyu-design-web&color=0EA5E9)](https://www.npmjs.com/package/asharyu-design-web)
[![asharyu-design-react](https://img.shields.io/npm/v/asharyu-design-react?style=flat-square&logo=npm&label=asharyu-design-react&color=10B981)](https://www.npmjs.com/package/asharyu-design-react)

[**公開原始碼**](https://github.com/yoonjonglyu/asharyu-design-public) · [官方文件](https://docs.ryuislabs.com/) · [Storybook](https://docs.ryuislabs.com/storybook/) · [專案介紹文章 (Medium)](https://medium.com/@yunjongRyu/asharyu-bringing-korean-ink-wash-aesthetics-to-modern-web-interfaces-0127763139aa?postPublishedType=initial) · [Tistory](https://isa-dev.tistory.com/entry/Asharyu-Design-System-%EA%B3%B5%EA%B0%9C-%ED%86%A0%ED%81%B0%EC%97%90%EC%84%9C-%EC%8B%A4%EC%A0%9C-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8%EA%B9%8C%EC%A7%80)

---

## 📱 已發佈產品

| 應用程式 | 核心特色 | 連結 |
| :--- | :--- | :--- |
| **🔐 SeedVault** `v1.0.4` | 裝置端零知識 & 支援 PQC 演進的加密金庫 (`Argon2id`, TEE 生物辨識, `FLAG_SECURE`, QR 備份) | [Google Play](https://play.google.com/store/apps/details?id=com.ryuislabs.seedvault) · [架構詳解](https://archive.ryuislabs.com/work/seedvault) |
| **🌌 ABILITY: Gravity** `v1.1+` | 基於 Pure-Dart Melos (`core`·`time`·`timestop`·`ui`) 的 4 種專注計時模式 & 4 階核心進化 | [Google Play](https://play.google.com/store/apps/details?id=com.yoonjongryu.timer) · [架構詳解](https://archive.ryuislabs.com/work/ability-gravity) |
| **☯️ ABILITY: DaoXin** `v2.2.0` | 結合每日 24 則話頭與共振調息儀式的仙俠修養習慣追蹤器 (`React 19` · `Capacitor 8`) | [Google Play](https://play.google.com/store/apps/details?id=com.yoonjongryu.daoxin) · [網頁 PWA](https://yoonjonglyu.github.io/daoxin/) · [GitHub](https://github.com/yoonjonglyu/daoxin) · [詳解](https://archive.ryuislabs.com/work/daoxin) |
| **🧱 MemoFlow** `v2.0.8` | 支援 `IndexedDB` 與無伺服器 Google Drive LWW 同步的俄羅斯方塊筆記規劃器 (`PWA` · `Android` · `Electron`) | [Google Play](https://play.google.com/store/apps/details?id=com.yoonjongryu.memo) · [網頁 PWA](https://yoonjonglyu.github.io/memo/) · [GitHub](https://github.com/yoonjonglyu/memo) · [詳解](https://archive.ryuislabs.com/work/memo) |

---

## 📦 開源引擎 & npm 套件

| 套件 | 最新版本 | 核心功能 | 連結 |
| :--- | :---: | :--- | :--- |
| **`ryuis-gamecore`** | [![npm](https://img.shields.io/npm/v/ryuis-gamecore?style=flat-square&color=10B981)](https://www.npmjs.com/package/ryuis-gamecore) | v1.3.0 · 零相依決定性 ECS、模擬工作階段、檢查點／調和與 3D 渲染快照 | [GitHub](https://github.com/yoonjonglyu/gamecore) · [文件](https://archive.ryuislabs.com/archive/package/ryuis-gamecore) · [v1.3.0](https://github.com/yoonjonglyu/gamecore/releases/tag/v1.3.0) |
| **`isa-auth`** | [![npm](https://img.shields.io/npm/v/isa-auth?style=flat-square&color=8B5CF6)](https://www.npmjs.com/package/isa-auth) | 整合認證套件：OAuth2/PKCE, SIWE, World ID, Passkey & MCP | [GitHub](https://github.com/yoonjonglyu/isa-auth) · [線上展示](https://yoonjonglyu.github.io/isa-auth/) · [文件](https://archive.ryuislabs.com/archive/package/isa-auth) |
| **`isa-util`** | [![npm](https://img.shields.io/npm/v/isa-util?style=flat-square&color=3B82F6)](https://www.npmjs.com/package/isa-util) | v1.2.0 · 零相依 TS 工具集（11 個子路徑、CSPRNG、306 項測試） | [GitHub](https://github.com/yoonjonglyu/util-helper) · [詳解](https://archive.ryuislabs.com/work/isa-util) · [v1.2.0](https://www.npmjs.com/package/isa-util/v/1.2.0) |
| **`custom-swipe`** | [![npm](https://img.shields.io/npm/v/custom-swipe?style=flat-square&color=EC4899)](https://www.npmjs.com/package/custom-swipe) | 支援 React · Vue · Svelte · Web Components 的 SSR 安全滑動引擎 | [GitHub](https://github.com/yoonjonglyu/custom-swipe) · [線上展示](https://yoonjonglyu.github.io/custom-swipe/) · [詳解](https://archive.ryuislabs.com/work/custom-swipe) |

<details>
<summary><b>更多 npm 套件 · 網頁平台 · 私人 R&D 實驗室</b></summary>

- **更多套件**：[`react-tomato-talk`](https://github.com/yoonjonglyu/react-tomato-talk) ([展示](https://yoonjonglyu.github.io/react-tomato-talk/) · [npm](https://www.npmjs.com/package/react-tomato-talk)) · [`isa-react-memo`](https://www.npmjs.com/package/isa-react-memo)
- **網頁平台**：[RyuisLabs](https://ryuislabs.com/) ([GitHub](https://github.com/yoonjonglyu/ryuislabs)) · [ISA Archive](https://archive.ryuislabs.com/) ([GitHub](https://github.com/yoonjonglyu/yoonjonglyu.github.io)) · [IsApp](https://github.com/yoonjonglyu/iapp)
- **R&D**: **RYUis : STATUS** — 記錄個人進展與技能訓練的狀態介面。已建立服務基礎，尚未正式發布。 · **[ABILITY: LogosPath](https://app.ryuislabs.com/logos-path/)** — 經典閱讀、命理與修習應用程式；Web 已公開，Android 測試中。 · **Taego** · **PersonaBook**

</details>

---

## 🏛️ 生態系架構圖 & 技術棧

> 點擊圖中任意節點，即可直接跳轉至對應專案倉庫、線上應用或官方文件。

```mermaid
flowchart LR
    Core["核心引擎 - Asharyu / GameCore / isa-auth / isa-util"]
    Brain["Brain x Aria v2.2.1 - 個人 AGI"]
    Apps["已發佈應用 - SeedVault / Gravity / DaoXin / MemoFlow"]
    Hub["RyuisLabs · ISA Archive · 全州柳氏典藏"]

    Core --> Brain
    Core --> Apps
    Brain --> Hub
    Apps --> Hub

    click Core "https://docs.ryuislabs.com/" "開啟 Asharyu 設計文件"
    click Brain "https://github.com/yoonjonglyu/brain" "開啟 Brain x Aria GitHub"
    click Apps "https://archive.ryuislabs.com/work/seedvault" "查看已發佈產品"
    click Hub "https://archive.ryuislabs.com/" "造訪 ISA Archive 作品集"
```

<details>
<summary><b>🛠 核心技術棧</b></summary>

- **Frontend**: React 19, Next.js 16, TypeScript, Tailwind CSS 4, Web Components, Jotai, Storybook, Three.js
- **Cross-Platform**: Flutter (Melos), Capacitor 8, Electron 23, Expo, Workbox PWA
- **AI & Security**: Node.js 22+, SQLite WAL, IndexedDB, Google GenAI / OpenAI / Anthropic / Ollama, MCP, Argon2id, AES-256-GCM, Ed25519
- **Infra & QA**: Cloudflare Workers (Hono · D1 · R2), Docker, GitHub Actions, Vitest, Jest

</details>

---

## 📊 GitHub 活動指標

<div align="center">

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=yoonjonglyu&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&icon_color=38BDF8&text_color=C9D1D6" height="170" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=yoonjonglyu&langs_count=6&hide=html,css&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=38BDF8&text_color=C9D1D6" height="170" alt="Top Languages" />
</p>

<p>
  <img src="https://streak-stats.demolab.com/?user=yoonjonglyu&theme=tokyonight&hide_border=true&background=0D1117&ring=38BDF8&fire=F97316&currStreakLabel=38BDF8" height="165" alt="GitHub Streak" />
</p>

**相關連結：** [作品集](https://archive.ryuislabs.com/) · [履歷](https://archive.ryuislabs.com/resume) · [RyuisLabs](https://ryuislabs.com/) · [全州柳氏典藏](https://yoonjonglyu.github.io/jjryuarchive/) · [Tistory](https://isa-dev.tistory.com) · [Medium](https://medium.com/@yunjongRyu) · [Email](mailto:yunjonglyu@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:0284C7,100:0B1120&height=95&section=footer" width="100%" alt="Footer Wave" />

</div>
