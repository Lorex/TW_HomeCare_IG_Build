### 版本異動

本頁說明臺灣在宅醫療實作指引各版本之異動內容與改版原因。

#### 0.1.0（CI-Build 草稿）

**改版原因**：在宅急症照護（HaH）資料交換規範原收錄於臺灣長期照顧實作指引（TW LTC IG）STU 1.1.0。為使在宅醫療規範能依其臨床性質獨立演進，自本版起拆出為獨立之實作指引。

**異動內容**

1. **獨立為子實作指引**：套件名稱為 `tw.ltc.homecare`，canonical 為 `http://ltc-ig.fhir.tw/homecare`，相依 TW Core IG 1.0.0 與 TW LTC IG 2.0.0-ci。
2. **搬移在宅急症規範文件**：收錄 25 個 Profiles、3 個 Extensions、1 個 Logical Model（150 個資料元素）、5 個 CodeSystems、7 個 ValueSets、1 份收案評估問卷與 39 個範例。
3. **Canonical URL 遷移**：在宅急症自有之 Profiles、Extensions、術語與問卷，其 canonical URL 由 `http://ltc-ig.fhir.tw/...` 改為 `http://ltc-ig.fhir.tw/homecare/...`。
4. **解除跨模組耦合**：[HAHCommunication](StructureDefinition-HAHCommunication.html) 改為繼承 TW LTC IG 之共用通訊基底 `LTCCommunicationBase`，體溫等生理量測範例改用 `LTCObservationVitalSigns`。
5. **新增能力聲明**：新增[伺服端與用戶端能力聲明](capability-statements.html)，並提供[查詢參數及操作定義](searchparameters-and-operation.html)說明。
6. **調整網站架構**：依衛生福利部「FHIR IG 網站內容一致化規定」，補齊應用說明（介紹、背景、範圍、循序圖、閱讀說明、作者與貢獻者）、[安全性](security.html)及本頁。

**與 TW LTC IG STU 1.1.0 之相容性**：資料結構與必填條件未變動。既有實作需將在宅急症自有資源之 canonical URL（含 `meta.profile`、Extension `url`、CodeSystem 與 ValueSet 之 `system`）更新為新路徑。
