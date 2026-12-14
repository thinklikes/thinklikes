## 👋 Hi, I'm Rhys

台北的後端工程師，14–15 年後端開發經驗，專精 **PHP、Golang 與非同步系統設計**。

在支付系統、BI 報表、博弈平台等高流量、重一致性的業務中設計並實作核心架構。擅長系統效能優化、架構設計，以及和 AI 協作開發。

📄 [完整履歷（PDF）](./resume.pdf)　·　📝 [部落格](https://coder-adventure.pages.dev/)　·　📍 Taipei, Taiwan　·　✉️ thinklikes@gmail.com

---

## 📊 代表成果

| 做了什麼 | 成果 | 在哪裡 |
|---|---|---|
| 大量遊戲數據每 500 筆切片、非同步並行寫入 | 10 萬筆驗證＋寫入 **2–3 分鐘 → 10 秒內** | 尼克偲科技 |
| 診斷 MySQL 慢查詢並解決 N+1 問題 | 日常業務執行時間 **1000 秒 → 8 秒** | 光曳資訊 |
| 以 go test 建立單元測試框架 | 一個月內覆蓋率 **0% → 30%** | 尼克偲科技 |
| Laravel Event / Queue 解耦開獎流程 | 系統運行時間 **降低約 10%** | 金波信息 |
| 導入 PHPUnit 單元測試 | 覆蓋率達 **50%** | 金波信息 |
| 基於 Apache Doris 的 BI 報表聚合系統 | 每日處理 **數百萬筆** 用戶行為數據 | 尼克偲科技 |

<details>
<summary>使用的技術與工具</summary>

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Hyperf](https://img.shields.io/badge/Hyperf-1E88E5?style=flat-square&logo=php&logoColor=white)
![Swoole](https://img.shields.io/badge/Swoole-3C5AA7?style=flat-square&logo=php&logoColor=white)
![Go](https://img.shields.io/badge/Golang-00ADD8?style=flat-square&logo=go&logoColor=white)
![Gin](https://img.shields.io/badge/Gin-008ECF?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vue](https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Apache Doris](https://img.shields.io/badge/Apache_Doris-0052CC?style=flat-square&logo=apache&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![SVN](https://img.shields.io/badge/SVN-809CC9?style=flat-square&logo=subversion&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white)

</details>

---

## 🧭 我怎麼做後端

| | 關注什麼 | 在工作裡的例子 |
|---|---|---|
| ⚡ **效能** | 先量測、找瓶頸，再動手 | 切片＋非同步寫入讓 10 萬筆資料 10 秒內完成；解掉 N+1 讓批次從 1000 秒降到 8 秒 |
| 🧩 **解耦** | 用事件與佇列拆開長流程 | RabbitMQ 串起投注與獎金發放微服務；Laravel Event / Queue 拆解開獎流程 |
| 🛡️ **一致性** | 金流與遊戲數據不能錯 | 日交易量 3 萬筆以上的支付流程、每日 20 萬筆遊戲數據寫入的穩定與一致 |
| 🧪 **可維護** | 測試先補上，改動才敢做 | go test 一個月覆蓋率 0% → 30%；PHPUnit 覆蓋率達 50% |
| 🤖 **AI 協作** | AI 寫得快，人負責判斷與驗收 | 用 Claude Code 協作開發，產出一律經過測試與審查才算完成 |

---

## 📝 部落格：[中年碼農的職場奇妙冒險](https://coder-adventure.pages.dev/)

我在公司裡從零建立各種 AI 應用，再把過程寫成第一人稱的紀錄；另外也寫給非工程師看的 AI 省時小工具教學。

**🤖 中年碼農的 AI 職場冒險記**：在公司從零打造 RAG 知識庫的實戰紀錄

- [（1）新公司，與一個天真的知識庫狂想](https://coder-adventure.pages.dev/posts/rag/rag-1-is-rag-the-answer/)
- [（2）沒有珍珠的奶茶不是珍珠奶茶，沒有資料的知識庫不是知識庫](https://coder-adventure.pages.dev/posts/rag/rag-2-no-data-no-knowledge-base/)

**🛠️ AI 省時小工具**：寫給不懂技術的人的 AI 操作教學

- [用 ChatGPT 串接 GitHub，做一個自己的個人網站](https://coder-adventure.pages.dev/posts/ai-tools/chatgpt-github-pages-website/)
- [不用寫程式：做一個會自動回話的 LINE Bot](https://coder-adventure.pages.dev/posts/ai-tools/line-reply-bot/)
- [用手機讓 Claude、ChatGPT、Gemini 透過 Notion 玩成語接龍](https://coder-adventure.pages.dev/posts/ai-tools/ai-relay-notion/)
- [用 Meta Muse 之前，先看懂資安與資料蒐集](https://coder-adventure.pages.dev/posts/ai-tools/meta-muse-privacy-check/)

👉 [看所有文章](https://coder-adventure.pages.dev/)

---

## 💼 工作經歷

### 🎮 資深後端工程師 · 尼克偲科技股份有限公司 · 2023.02 – 2025.12

支付流程、遊戲網關等核心模組的開發與維護。

- 💳 支付流程日交易量約 **3 萬筆以上**，每日處理 **20 萬筆** 遊戲數據寫入，確保交易穩定、數據一致與系統可用
- 🚀 大量資料每 **500 筆**切片並非同步寫入，10 萬筆數據驗證＋寫入從 **2–3 分鐘縮短到 10 秒內**
- 📈 設計並實作用戶交易報表 / 營運報表的 Golang 後台 API；建置基於 **Apache Doris** 的 BI 報表聚合系統，每日處理數百萬筆用戶行為數據
- 🧪 用 go test 建立單元測試框架，一個月內覆蓋率 **0% → 30%**

**🛠️ 技術棧：** PHP · Hyperf · Swoole · Golang · Gin · MySQL · PostgreSQL · MongoDB · Redis · RabbitMQ · Git

---

### 📱 後端工程師 · 奕特資訊有限公司 · 2022.05 – 2023.01

影音 App 的後端服務 API 開發，涵蓋活動系統、內容管理等模組。

- 以 PHP Swoft + MySQL + Redis 實作業務邏輯，確保邏輯正確與服務穩定運作

**🛠️ 技術棧：** PHP · Swoft · MySQL · Redis · Docker · Git

---

### ⚽ 後端工程師 · 智雲資訊服務有限公司 · 2021.09 – 2022.04

體育遊戲後端開發，包含從開獎到獎金計算的完整背景處理服務原型。

- 🔀 引入 **RabbitMQ** 做微服務間非同步訊息通訊，設計投注系統與獎金發放系統的微服務架構，提升擴展性與穩定性
- 🐳 撰寫 `.gitlab-ci.yml` 建置 Dockerfile，讓應用容器化，提升部署正確性

**🛠️ 技術棧：** PHP · Laravel · Swoole · MySQL · MongoDB · Redis · RabbitMQ · Docker · Git

---

### 🎰 資深後端工程師 · 金波信息技術諮詢有限公司 · 2019.02 – 2021.08

彩票遊戲後端的架構評估與開發，包含購買、開獎、中獎查詢等核心服務原型。

- 🧩 用 **Laravel Event / Queue** 解耦複雜的開獎流程，系統運行時間降低約 10%
- 🎨 以**裝飾者模式**實作開獎計算邏輯，提升程式碼重用性與可維護性
- 🧪 導入 **PHPUnit**，測試覆蓋率達 50%，減少缺陷、提升開發效率
- 🐳 開發環境遷移至 Docker 並統一團隊環境
- 🛠️ 維護內容平台與客服工單系統，支援用戶問題處理

**🛠️ 技術棧：** PHP · Laravel · MySQL · Redis · WebSocket · Docker · Git

---

### 🎲 後端工程師 · 光曳資訊有限公司 · 2016.10 – 2019.01

彩票遊戲後端，包含遊戲初始化、開獎等核心功能與後台報表。

- ⚡ 優化 MySQL 查詢並解決 **N+1** 問題，日常業務執行時間從 **1000 秒降到 8 秒**
- 🕷️ 以 PHP 爬蟲抓取並解析 HTML，自動同步公開數據，支援開獎數據即時更新
- 💻 開發環境遷移至 Vagrant 虛擬化環境，提升團隊效率

**🛠️ 技術棧：** PHP · Laravel · MySQL · Redis · Vagrant · Git · SVN

---

## 🎓 技術領域

### 後端語言與框架

- **PHP** — Laravel、Hyperf、Swoole、Swoft；Event / Queue、設計模式（裝飾者等）
- **Golang** — Gin、後台 API 服務、go test 單元測試
- **TypeScript / Vue.js** — 後台介面與前端協作

### 非同步與分散式

- **RabbitMQ** — 微服務間非同步訊息、Event Queue
- **Laravel Queue** — 長流程解耦、背景任務
- **資料切片並行寫入** — 大量資料分批、非同步處理
- **CDC** — 資料異動擷取與同步

### 資料庫與資料處理

- **MySQL** — 查詢優化、索引設計、N+1 診斷
- **PostgreSQL / MongoDB** — 依業務選用關聯式或文件型儲存
- **Redis** — 快取、計數、暫存
- **Apache Doris** — BI 報表聚合、每日數百萬筆數據分析

### DevOps 與工程品質

- **Docker / Vagrant** — 容器化與統一開發環境
- **GitLab CI** — 建置與部署自動化
- **自動化測試** — PHPUnit、go test
- **版本控制** — Git、SVN

### AI 協作

- **Claude Code** — 日常開發協作；AI 產出視為需要驗收的程式碼，經測試與審查才合併

---

📫 歡迎聯絡：thinklikes@gmail.com　·　📝 [部落格](https://coder-adventure.pages.dev/)　·　📄 [下載履歷](./resume.pdf)
