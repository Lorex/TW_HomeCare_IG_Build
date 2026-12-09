# TW_HomeCare_IG_Build 交接文件（Agent Handoff）

> 本文件說明「臺灣在宅醫療實作指引（TW HomeCare IG）」自「臺灣長期照顧實作指引（TW LTC IG）」拆出後的現況、架構邊界、操作紅線與後續待辦事項，供後續接手的 Agent 或開發者快速對齊。

---

## 一、專案基本資訊

| 項目 | 內容 |
|---|---|
| **Package ID** | `tw.ltc.homecare` |
| **Canonical URL** | `http://ltc-ig.fhir.tw/homecare` |
| **目前版本 / 狀態** | `0.1.0` / `draft`（`releaseLabel: ci-build`） |
| **FHIR 版本** | `4.0.1`（R4） |
| **GitHub Repository** | `https://github.com/Lorex/TW_HomeCare_IG_Build`（使用 `main` branch） |
| **正式發佈網址** | `https://ig.fhir.tw/homecare/` |
| **CI-Build 網址** | `https://build.fhir.org/ig/Lorex/TW_HomeCare_IG_Build/` |
| **QA 報告網址** | `https://build.fhir.org/ig/Lorex/TW_HomeCare_IG_Build/qa.html` |
| **IG Template** | `fhir2.base.template#current`（依 HL7 2026-03 安全規範，不可退回 `fhir.base.template`） |
| **上層相依套件** | `tw.gov.mohw.twcore: 1.0.0`、`tw.iii.ltc: current$dev` |

### 本地開發環境

- 本機路徑：`/home/lorex/repo/TW_HomeCare_IG_Build`
- 上游 Core IG 本機路徑：`/home/lorex/repo/TWLongTermCare_IG_Build`（`dev` branch）
- 若需在本機離線/快速測試 `sushi .` 且需要最新版 `tw.iii.ltc`，可依 `tw.iii.ltc#2.0.0-ci` 或對應版本檢查 `~/.fhir/packages/` 快取；在 `build.fhir.org` 上則透過 `tw.iii.ltc: current$dev` 直接解析 `https://build.fhir.org/ig/Lorex/TWLongTermCare_IG_Build/branches/dev/package.tgz`。

---

## 二、嚴格操作紅線（Guardrails）

1. **發佈方式（2026-12-09 起變更）**：
   - 本 IG 正式發佈於 `https://ig.fhir.tw/homecare/`，由 Cloudflare Worker `ig-homecare`（靜態資產，route `ig.fhir.tw/homecare*`）提供，設定在 `wrangler.jsonc`。此 repo 有 Wrangler 設定，Cloudflare 操作一律用 Wrangler。
   - `.github/workflows/deploy.yml` 在 push 到 `main` 或手動觸發時建置 IG 並部署，QA 有 Error 或 Broken Link 時不發佈。push 到 `main` 等同更新線上網站。
   - 本 repo 仍**不可**建立 `docs/CNAME` 或使用 GitHub Pages。`TWLongTermCare_IG_Build` 的 `docs/`、`docs/CNAME` 與 `main` branch 亦**不可**異動。
   - `ig.fhir.tw` 入口頁與其他 IG 的路由在 `SitatechCo/ig-fhir-tw-root`。
2. **上游 `TWLongTermCare_IG_Build` 的分支與隱私權限規則**：
   - 涉及 `TWLongTermCare_IG_Build` 的任何調整**僅限 `dev` branch**。
   - `TWLongTermCare_IG_Build` 平時維持 **`PRIVATE`**。因 HL7 `build.fhir.org` 僅能建置 Public repo，若日後需要更新 `tw.iii.ltc` 的 `branches/dev` CI-Build，必須：
     1. 暫時切換為 `PUBLIC` 並觸發建置；
     2. 確認 `branches/dev/package.tgz` 更新完成後，**立即改回 `PRIVATE`** 並驗證 `isPrivate: true`。
3. **XML / 術語驗證規定**：
   - `input/includes/menu.xml` 須維持合法單一根元素 `<ul>...</ul>`，樣式請寫在 `input/images/assets/css/ig.css`，並由 `input/includes/fragment-css.html` 載入（`fhir2.base.template` 會執行嚴格 XSLT XML 檢查，且不再套用 `_append.fragment-css.html`）。
   - `ig.css` 同時負責還原 TW LTC IG v1.1.0 的 theme（藍色 navbar、連結色等）與選單 hover 展開，兩個 repo 須保持同一份內容。
   - 選單下拉項目不可使用 `href="#"`，`sushi-config.yaml` 的 `old-artifacts: true` 用於維持舊版規範文件清單版面。
   - IG Publisher 完整建置須使用 `https://tx.fhir.org`，不可略過術語驗證。

---

## 三、已完成之拆分與解耦項目

本次已從 `TWLongTermCare_IG_Build`（STU 1.1.0）拆出在宅急症照護（HaH）模組至本 repo，並完成以下解耦：

1. **獨立 IG 骨架與設定**：
   - `ig.ini` 指向 `fsh-generated/resources/ImplementationGuide-tw.ltc.homecare.json` 與 `fhir2.base.template#current`，與 `tw.iii.ltc` 完全隔離。
   - 搬移 HaH 全部 FSH 定義與文件：25 個 Profiles、3 個 Extensions、1 個 Logical Model（150 個資料元素）、5 個 CodeSystems、7 個 ValueSets、1 份問卷（`hah-intake-assessment`）及 39 個範例（合計 40 個 Instances）。
2. **解除跨模組耦合**：
   - **通訊基底抽離**：在上游 `tw.iii.ltc` 新增 `LTCCommunicationBase`；本 repo 的 `HAHCommunication`（原繼承長照 SDK `LTCCommunicationServiceA`）改為繼承 `LTCCommunicationBase`。
   - **生理量測解耦**：`hah-temperature` 範例（原使用 `sports/` 的 `PASportObservationBodyTemperature`）改為使用 Core 的 `LTCObservationVitalSigns`（搭配 `$LOINC#8310-5`）。
   - **Canonical URL 遷移**：將 `ExtHAHOutcome`、`ExtHAHVisitMode`、`hah-intake-assessment`、`hah-outcome` 等 HaH 自有 canonical URL 與 Invariant 表達式從 `http://ltc-ig.fhir.tw/...` 更新為 `http://ltc-ig.fhir.tw/homecare/...`。
3. **雙邊 CI-Build 驗證通過**：
   - `TWLongTermCare_IG_Build`（`dev`）：已於 `build.fhir.org` 產出最新 `branches/dev/package.tgz` 並已恢復 `PRIVATE`。
   - `TW_HomeCare_IG_Build`（`main`）：`https://build.fhir.org/ig/Lorex/TW_HomeCare_IG_Build/` 已成功上線。

---

## 四、目前 QA 狀態（2026-12-08 CI-Build）

根據 `https://build.fhir.org/ig/Lorex/TW_HomeCare_IG_Build/qa.txt`：
- **所有 81 個 FSH 產出資源（Profiles、Extensions、Logical Model、CodeSystems、ValueSets、Instances）皆為 `0 Errors`**。
- 整體建置統計：`Errors: 8, Warnings: 15, Info: 129, Broken Links: 6`，主要集中於 `Build Errors` 與 `ImplementationGuide-tw.ltc.homecare`：
  - `input/pagecontent/2026-track4.md` 仍保留原單體 IG 時期的相對連結（如 `StructureDefinition-Organization-twltc.html`、`StructureDefinition-LTCPractitioner.html`、`StructureDefinition-LTCPractitionerRole.html`、`StructureDefinition-LTCObservationVitalSigns.html` 等屬於上游 `tw.iii.ltc` 的資源頁面），造成 Broken Links 與 Build Errors。

---

## 五、後續待辦工作

### A. 本專案（`TW_HomeCare_IG_Build`）近期項目
1. **清零 QA Errors 與 Broken Links**：
   - 檢視 `https://build.fhir.org/ig/Lorex/TW_HomeCare_IG_Build/qa.html` 的 8 筆 Errors 與 6 筆 Broken Links。
   - 修正 `input/pagecontent/2026-track4.md` 中指向上游 `tw.iii.ltc` 資源的連結（改為純文字或指向上游 IG 完整 URL）。
2. **補齊在宅醫療工程規格**：
   - 新增專屬的 `CapabilityStatement`（Server / Client）與 `SearchParameter`（目前僅留存頁面與基礎資源）。
   - 若需納入一般「居家醫療整合照護」或「在宅安寧」情境，可在此 repo 以 HaH 架構為基礎擴充。
3. **鎖定上游依賴版本**：
   - 待上游 `tw.iii.ltc` 發佈正式 `2.0.0` NPM Package 後，將 `sushi-config.yaml` 中的 `tw.iii.ltc: current$dev` 改為正式版號（例如 `2.0.0`），確保建置可重現性。

### B. 上游 `TWLongTermCare_IG_Build` 後續拆分路線
（完整規劃詳見 `TWLongTermCare_IG_Build/analysis/ig-modularization-plan.md`）
1. **Core 基礎生理量測抽離**：將 `sports/` 中的 12 個通用基礎生理量測移回 Core，解除 `home-nursing` 對 `sports/` 的依賴。
2. **案件編號 Extension 解耦**：將 `ExtTWLTCExportCaseNo` 升格為 Core 共通 Extension，或合併納入照管申報子 IG。
3. **依序拆出其餘 3 個子 IG**：
   - `tw.ltc.feeaudit`（支付審查＋長照 SDK）
   - `tw.ltc.home-nursing`（居家護理照護管理系統 V5.0.16）
   - `tw.ltc.sports`（運動處方與體組成量測）
