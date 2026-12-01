# 程式碼地圖：每個部分做甚麼、要改哪裡

這是 Smart Study Planner 的網站原型（前端，加三支把請求轉交 Dify 的伺服器端程式）。**`dist/` 就是可修改的網站原始碼，不是編譯後不能改的成品。** 目前用 HTML、CSS、原生 JavaScript，沒有 build 步驟。

下載及交件方式見 [組員指南](../CONTRIBUTING.md)。

## 先按工作內容找位置

| 想改的部分 | 主要位置 |
|---|---|
| 顏色、字體、間距、圓角 | `dist/css/tokens.css` |
| 某一頁的文字、內容和畫面結構 | `dist/js/views/` 對應的頁面 |
| 時間表的方格、時段外觀 | `dist/js/planner.js` 與 `dist/css/planner.css` |
| 按鈕點擊後做甚麼、切換頁面 | `dist/js/app.js` |
| 新增功課、確認計劃、回報進度、保存資料等動作 | `dist/js/store.js` |
| 根據已有資料算出空檔、每日畫面、建議變動 | `dist/js/model.js` |
| 自動排程（排程方案） | 前端 `dist/js/plan-ai.js`、方案小方塊在 `dist/js/views/week.js`，伺服器端轉接 `functions/api/plan.js`；排時段的規則在 Dify「排程｜Study Planner」的 Python 節點 |
| 示範課程、功課、時段 | `dist/js/demo-data.js` |
| 示範模式的 AI 助手回覆（預先寫好） | `dist/js/scenarios.js`；「自己的計劃」的真 AI 對話在 `dist/js/chat-ai.js` 與 `functions/api/chat.js` |
| 中英文切換 | `dist/js/i18n.js`，以及各頁面的 `L('中文', 'English')` |
| 大綱交給 AI 整理（Dify 工作流程） | 前端 `dist/js/syllabus-ai.js`，伺服器端轉接 `functions/api/syllabus.js` |
| 登入、資料庫 | **尚未建立**；接駁方向見下方說明 |

## 網站入口與外觀

| 檔案 | 用途 |
|---|---|
| `dist/index.html` | 網站入口；頁首、導覽、主要容器、SVG 圖示定義，載入 CSS 和 JavaScript |
| `dist/favicon.svg` | 瀏覽器分頁的小圖示 |
| `dist/css/tokens.css` | 共用顏色、字體和尺寸變數，整體風格優先從這裡改 |
| `dist/css/base.css` | 基本排版、頁首及手機導覽 |
| `dist/css/components.css` | 共用按鈕、標籤、彈出框、提示等元件外觀 |
| `dist/css/planner.css` | 時間格、讀書時段、沒空背景、建議與確認狀態的外觀 |
| `dist/css/figma.css` | Figma 版外觀與版面覆寫；導覽、白色細框區塊、各頁比例及手機排版 |
| `dist/css/pages.css` | 各頁版面、首次使用流程、導覽與不同螢幕寬度的排版 |

## 每一個頁面

頁面檔案主要把資料畫成畫面；按鈕事件通常由 `app.js` 接收，再呼叫 `store.js` 修改資料。

| 檔案 | 對應畫面／用途 |
|---|---|
| `dist/js/views/start.js` | 歡迎頁及首次使用的設定步驟 |
| `dist/js/views/week.js` | 本週時間表、任務摘要、遠方截止日期；「改沒空的時間」模式時讀書時段變淡，右欄由 AI 助手換成沒空時間清單 |
| `dist/js/views/month.js` | 共用任務與忙碌資料的月曆、跨月切換及日期選擇 |
| `dist/js/views/task-editor.js` | 新增／編輯任務表單、子任務與附件入口；新增頁右邊的「建議拆法」（`suggestSteps`，示範用固定範本，未接 AI；接 AI 時改這裡） |
| `dist/js/views/tasks.js` | 任務列表、任務細節、步驟和進度 |
| `dist/js/views/courses.js` | 「自己的計劃」的課程資料首頁（`#/import`）：每科一張可展開的科目卡（代號、全名；展開看已確認的測驗和考試、功課、日期未公布的項目），分組看類型（`groupOf`，類型空的或「其他」才看名稱）；電腦上可把一項拖到另一組，手機長按把那一項拿起來拖，電腦右鍵選「移到…」，由 `store.js` 的 `setTaskGroup` 只改類型；雙擊卡頭或按卡底「改名」可改代號和全名（`store.js` 的 `renameCourse`，代號不能空也不能跟別科重複，寫著舊代號、未確認的資料一起跟著改）；卡底「補充資訊」和「刪除這一科」（確認後由 `store.js` 的 `deleteCourse` 刪掉科目、它的任務、讀書時段和資料，回傳要從瀏覽器刪掉的檔案），最下面虛線「增加科目」。不收上課時間 |
| `dist/js/views/import.js` | 收集資料與核對的頁面。示範模式一頁看完（預寫的抽取結果）；自己的計劃在 `#/import/add`：可打字的輸入框（`pasteBox`，貼上文字或上傳 PDF／Word），「用 AI 找出項目」→ 檢查視窗 → 核對表；「放進科目」可改，確認了才建立科目、變成任務，科目裡已有的不重複加入 |
| `dist/js/views/availability.js` | 「改沒空的時間」的說明行和右欄（睡眠、上課時間、你自己加的）；拖拉新增、右鍵移除、手機按空白處新增的處理在 `busy-paint.js`；不再是獨立頁面，由本週按「改沒空的時間」打開（`ui.editBusy`），舊網址 `#/time` 會轉到這裡 |
| `dist/js/views/margin.js` | AI 助手的對話內容、建議及選擇方案的畫面（放在右下角角色展開的面板裡） |
| `dist/js/views/dock.js` | 每頁右下角的角色入口：名牌狀態、有事時的泡泡（可直接回答）、展開／縮小；名字在 `assistantName` 改 |
| `dist/js/views/popovers.js` | 時間表上的彈出框內容：按讀書時段（`blockPopover`）、按灰色沒空時段（`hatchPopover`）、用表格新增沒空時間（`busyForm`）；只由資料算出 HTML，`app.js` 負責打開 |
| `dist/img/mascot*.webp` | 角色動畫，全部是橫向 sprite，由 CSS（`pages.css` 的 `.dock__*`）播放。「減少動態效果」時停在第 1 格。各組頭髮顏色統一成站著的顏色，切換點頭尾對齊；產生腳本放在專案的 `src/mascot-tools/build_all.py`（讀 `0_inbox` 的原片，不在本倉庫） |
| `dist/img/mascot.webp` | 站著的循環：33 格 122×189，一次完整擺動，2.75 秒 |
| `dist/img/mascot-drop.webp` | 「雙手抓住底邊」：8 格 122×189，每格雙手底部對齊 y=154；站著的圖先直直掉下去，再播一次這段 |
| `dist/img/mascot-rest.webp` | 趴著的循環：33 格 122×88（只有露出來的頭和雙手）；捲動、打字、閒置 30 秒時，以及趴在打開的面板右上角 |
| `dist/img/mascot-yawn.webp` | 打哈欠：17 格 122×88，1.5 秒（張嘴 0.15 秒、張著 1.2 秒、閉嘴 0.15 秒，各格時間寫在 `@keyframes mascot-yawn`）；趴著 20 秒後第一次，之後每次隨機隔 20–60 秒（`mascot.js`） |
| `dist/img/mascot-rise.webp` | 「撐起來站好」：25 格 122×197（每格就是角色框，底邊＝畫面底邊）：前 2 格從趴著補幀、原片 19 格、後 4 格補幀到站著第 1 格；叫醒時播 1.07 秒 |
| `dist/js/views/about.js` | 原型說明與使用說明頁 |

## 資料與功能邏輯

| 檔案 | 用途 |
|---|---|
| `dist/js/app.js` | JavaScript 入口（含獨立 `#/monthly` 月曆及 `#/add-task` 新增頁）；按網址切頁、更新畫面、接收點擊與表單等操作 |
| `dist/js/mascot.js` | 右下角角色的姿勢：何時掉下去趴著、何時撐起來、閒置 30 秒、打哈欠的計時；姿勢寫成角色容器的 class，CSS 播動畫。`app.js` 每次重畫角色後呼叫 `shown()`，其餘由它自己監聽；時間設定在 `TIMING` |
| `dist/js/busy-paint.js` | 「改沒空的時間」模式在時間表上拖拉新增、手機按一下用表格新增、右鍵移除；整個手勢都在這裡，`app.js` 只呼叫 `attachBusyPainting()` |
| `dist/js/store.js` | 管理目前狀態與修改資料的動作；自己的計劃存在瀏覽器 localStorage，示範狀態主要存在記憶體 |
| `dist/js/ai-requests.js` | 排程與小秘書請求的生命週期：更換計劃時取消舊請求；即使舊回應遲到也不套用。同類請求一次一個，網絡錯誤統一處理 |
| `dist/js/syllabus-ai.js` | 自己的大綱 → `/api/syllabus` → 待核對的項目：一次放入的幾個檔案加文字由 `app.js` 逐份交給 `readSyllabus(file)`，`mergeFound` 合成一份（同名只留一項，有日期的優先）；`readSyllabus(file)`（貼上的文字存成 .txt，以文字送出；圖片由伺服器送到工作流程的 image 欄位，先逐字辨識再整理）、`toItems(Dify 結果)`、`rowText(項目)` 按目前語言產生顯示文字、`report(大綱)` 把要你核對的事按類別分組（日期未定、比重、要確認、其他；同一句只列一次並標出次數）；`readSyllabus` 的 `onStage` 收到 Dify 每一步的進度（伺服器以 NDJSON 逐行送出），畫面據此在檢查視窗（`views/import.js` 的 `aiModal`，後面模糊）逐項轉圈；結果到了由 `checklist(大綱)` 逐行揭曉找到／找不到，最後出報告；確認後由 `store.js` 變成任務或每週沒空時間 |
| `dist/js/attachments.js` | 附件保存在本瀏覽器 IndexedDB；只有按「用 AI 找出項目」時，那一份大綱才會送到 `/api/syllabus`。存檔一律用 `keepFile(file, 上限 MB)`，大小上限在 `LIMIT_MB`（任務附件 10 MB、課程大綱 20 MB） |
| `dist/js/model.js` | 從狀態推算每日畫面、空檔、課程／任務資料和 AI 建議疊加結果 |
| `dist/js/proposal.js` | 建議裡的每一種「改動」（新增／移動／分段／不做／延後時段、新增沒空時間、遲睡、改預計時數、記進度、補資料）：確認時怎樣改資料、未確認時怎樣疊在時間表上、建議卡一行的內容、原時段的提示。新增一種改動只改這個檔，並在 `scripts/check-proposal.mjs` 加一個例子 |
| `dist/js/plan-ai.js` | 排程方案：把網站資料轉成排程工作流程的輸入、把選中的方案變成待確認的建議、方塊上的文字；不自己排時段 |
| `dist/js/planner.js` | 多頁共用的時間表繪製元件、時段和變動箭嘴 |
| `dist/js/demo-data.js` | 虛構課程、功課、時間表和匯入結果，供示範使用 |
| `dist/js/scenarios.js` | 預先寫好的對話情境、AI 示範回覆和選項 |
| `dist/js/tour.js` | 聚光燈式新手導覽與步驟定位 |
| `dist/js/i18n.js` | 語言選擇、中英文文字選用及固定文字切換 |
| `dist/js/time.js` | 日期、分鐘數、時間區間和顯示格式的小工具 |
| `dist/js/ui.js` | 提示、彈出框、圖示、文字跳脫及瀏覽器儲存的小工具 |

## 啟動、檢查和專案說明

| 檔案 | 用途／組員需不需要改 |
|---|---|
| `serve.mjs` | 在本機提供 `dist/` 檔案的預覽伺服器，並執行同一份 `functions/api/`（要設定 Dify 金鑰）；**不會發布到正式網站**。一般畫面修改不用改它 |
| `package.json` | 定義 `npm start`、`npm run check` 等命令；目前沒有第三方套件依賴 |
| `scripts/check.mjs` | 檢查 JS 語法、檔案引用、網站回應及 MIME；加新功能時可視需要擴充 |
| `scripts/check-planner.mjs` | 檢查月曆邊界、排程確認、編輯後失效處理及本機資料保存 |
| `scripts/check-modules.mjs` | 不用瀏覽器就能測的 module：角色姿勢（假時鐘、假事件）、彈出框內容、拖拉範圍、附件大小規則 |
| `scripts/start-preview.mjs` | 舊雲端流程的預覽助手；下載後本機開發用 `npm start` 就好 |
| `CONTRIBUTING.md` | 下載、執行、修改及交件步驟 |
| `CONTRIBUTORS.md` | 小組角色、實際貢獻及 GitHub 自動署名的說明 |
| `README.md` | 對外的專案介紹：用途、示範、架構、分工 |
| `docs/editing-guide.md` | 組員的修改入口：按想改的 UI／功能找到對應檔案，以及下載與本機預覽步驟 |
| `docs/code-map.md` | 本檔：程式各部分的位置 |
| `.gitignore` | 指定不要提交的本機檔案，例如環境變數、快取與憑證 |
| `.gitattributes` | 文字換行規則，以及下載 ZIP 時略過的管理設定 |

GitHub 倉庫還保留以下管理設定，普通組員不用處理；下載 ZIP 會略過它們：

| 位置 | 用途 |
|---|---|
| `.devcontainer/devcontainer.json` | 先前設定的 Codespaces 環境；不代表必須使用或一直執行 |
| `.github/workflows/check.yml` | GitHub 上的自動程式檢查 |
| `.github/workflows/deploy.yml` | 負責人手動觸發及批准後，發布到 Cloudflare |
| `.github/pull_request_template.md` | 修改申請的說明範本，普通組員直接交檔案不需要用 |
| `docs/deployment.md` | 發布管理者的設定說明 |

## 後端目前在哪裡？

**伺服器端程式只有 `functions/api/syllabus.js`、`functions/api/plan.js` 和 `functions/api/chat.js`**（Cloudflare Pages Functions，隨網站一起發布）：分別把大綱轉交給 Dify「課程資料整理｜Study Planner」、把排程資料轉交給「排程｜Study Planner」、把 AI 助手的對話轉交給「AI 助手｜Study Planner」，金鑰放在 Cloudflare 的環境變數 `DIFY_API_KEY`、`DIFY_PLAN_KEY` 和 `DIFY_CHAT_KEY`，設定方法見 [部署設定](deployment.md)。本機 `node serve.mjs` 跑同一份檔案。沒有登入 API 或共用資料庫；自己的資料儲存在自己的瀏覽器。組員下載原始碼，不會下載到其他人的 localStorage 計劃。

日後有人負責後端時，先約定 API 路徑、請求與回傳格式，再新增獨立的 `backend/` 目錄（這是建議位置，現在尚不存在）。前端接駁點主要在 `store.js`：把直接修改狀態或產生示範結果的相關動作接到後端 API，再按需要調整 `model.js` 與頁面。

- 登入、跨裝置保存：需要後端驗證、資料庫，以及前端的登入／載入／儲存動作。
- AI 對話：已接通（`chat-ai.js` → `functions/api/chat.js` → Dify）；`scenarios.js` 只供示範模式。
- Canvas 匯入：由學生下載 .ics 檔，`dist/js/canvas.js` 在瀏覽器讀取；沒有直接連接 Canvas。PDF／Word／圖片／文字大綱已經可以交給 Dify 工作流程整理（見上）。
- API 金鑰只放後端安全設定，不放在 `dist/`。前端檔案會被瀏覽器下載。
