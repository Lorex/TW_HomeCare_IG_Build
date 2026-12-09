### 介紹

臺灣在宅醫療實作指引（Taiwan HomeCare Implementation Guide，簡稱 TW HomeCare IG，`tw.ltc.homecare`）採用 HL7® FHIR® standard（Fast Healthcare Interoperability Resources）IG 建置方法，在 [FHIR R4.0.1](http://hl7.org/fhir/R4/) 之標準基礎上，定義在宅醫療與在宅急症照護（Hospital at Home，簡稱 HaH）之資料交換規範。本指引自[臺灣長期照顧實作指引（TW LTC IG）](http://ltc-ig.fhir.tw/)獨立拆出，為其領域子實作指引。

本指引之主要目的如下：

1. 提供在宅急症照護收案評估、正式收案、訪視、生理量測、檢驗、給藥處置、照會交班與結案轉銜之共通資料格式。
2. 讓醫療機構、在宅照護團隊與資料儲存庫之間能以一致的 FHIR Profiles 與 RESTful 互動交換資料。
3. 沿用國內既有標準，降低實作者同時對接長照與在宅醫療系統之成本。

#### 與 TW Core IG 及 TW LTC IG 的繼承關聯

本指引之 Profiles 優先繼承臺灣核心實作指引與臺灣長期照顧實作指引，僅在兩者皆無適用結構時才直接繼承 FHIR R4 基礎資源。

| 相依實作指引 | 套件（Package） | 版本 | 繼承範疇 |
| --- | --- | --- | --- |
| [臺灣核心實作指引（TW Core IG）](https://twcore.mohw.gov.tw/ig/twcore/index.html) | `tw.gov.mohw.twcore` | 1.0.0 | 就診、照護團隊、檢驗結果、檢驗報告、給藥處方、過敏資訊與文件附件等 Profiles，以及檢體、藥品之直接沿用。 |
| [臺灣長期照顧實作指引（TW LTC IG）](http://ltc-ig.fhir.tw/) | `tw.iii.ltc` | 2.0.0-ci | 個案、收案療程、診斷、照護計畫、照護目標、服務請求、處置、問卷回覆、通訊與摘要文件等共用基底，以及人員、機構、關係人、地點與基礎生理量測之直接沿用。 |
{: .grid .rwd-table}

各 Profile 之繼承來源詳見[在宅急症照護主題說明](hah.html)。本指引之實作方式有兩種：

1. **僅支援 Profiles**：系統僅支援 TW HomeCare Profiles 以呈現在宅醫療相關資料。
2. **支援 Profiles + RESTful 互動**：系統支援 TW HomeCare Profiles 及[能力聲明](capability-statements.html)所列之 RESTful 互動。

> 目前版本（0.1.0）為 CI-Build 草稿，收錄 25 個 Profiles、3 個 Extensions、1 個 Logical Model、5 個 CodeSystems、7 個 ValueSets、2 份能力聲明、1 份收案評估問卷與 39 個範例。

### 背景

在宅急症照護讓原本需要住院的急性病患，在符合收案條件時改於自宅接受醫師訪視、護理照護、檢驗與靜脈給藥等住院等級之治療。照護過程橫跨醫院、在宅照護團隊、藥局與後送機構，資料分散於各系統，交班與轉銜常仰賴紙本或非結構化文件。

在宅急症照護（HaH）資料交換規範原收錄於 TW LTC IG STU 1.1.0。考量在宅醫療之臨床性質、實作對象與改版節奏皆與長照行政申報不同，自本版起獨立為 TW HomeCare IG，並保留對 TW LTC IG 共用資源之相依，使兩者可分別演進。

本指引之內容將於後續版本持續更新，各版本之異動記錄於[版本異動](changes.html)頁面。目前所有 Profiles 之成熟度（FMM）皆為 DRAFT 0，代表規範文件已發佈於目前的建置，尚待聯測驗證。

### 範圍

本指引適用於在宅急症照護之資料交換。一般居家醫療整合照護與在宅安寧情境尚未納入，後續版本將以相同架構擴充。

#### 使用案例

| 使用案例 | 利益關係人 | 交換內容 |
| --- | --- | --- |
| 初次訪視與收案 | 醫師、個案管理師、個案與家屬 | 收案評估問卷回覆、照護同意、收案療程、整段照護就診、初訪紀錄、急症診斷與臨床評估。 |
| 持續訪視與治療 | 醫師、護理師、藥師、檢驗單位 | 各次實地或遠距訪視、生理量測、檢驗結果與報告、給藥處方、實際給藥與輸注紀錄、處置紀錄。 |
| 後續照護安排與交班 | 在宅照護團隊、照會專科、個案管理師 | 照護計畫、照護目標、照護工作派案、照會與交班紀錄。 |
| 結案與轉銜 | 在宅照護團隊、接續照護機構 | 療程結束原因、結案或轉銜摘要文件（Composition 與 Bundle）。 |
{: .grid .rwd-table}

各使用案例之交易步驟、請求與預期回應，詳見[聯測賽道說明](2026-track4.html)。

#### 循序圖

下圖說明在宅照護端系統與資料儲存庫（FHIR Server）之間的資料交換順序。

<pre class="mermaid">
sequenceDiagram
    autonumber
    participant C as 在宅照護端系統（Client）
    participant S as 資料儲存庫（FHIR Server）
    participant R as 接續照護機構系統
    Note over C,S: 初次訪視與收案
    C->>S: POST QuestionnaireResponse、Consent
    C->>S: POST EpisodeOfCare
    C->>S: POST Encounter（整段照護 IMP）
    C->>S: POST Encounter（初訪 HH）、Condition、ClinicalImpression
    S-->>C: 201 Created
    Note over C,S: 持續訪視與治療
    C->>S: POST Encounter（訪視 HH 或 VR，partOf 整段照護）
    C->>S: POST Observation、DiagnosticReport
    C->>S: POST MedicationRequest、MedicationAdministration、Procedure
    C->>S: GET Encounter?subject=Patient/{id}&amp;part-of=Encounter/{id}
    S-->>C: 200 OK（searchset Bundle）
    Note over C,S: 後續照護安排與交班
    C->>S: POST CarePlan、Goal、Task、Communication
    C->>S: GET Task?patient=Patient/{id}&amp;status=requested
    S-->>C: 200 OK（searchset Bundle）
    Note over C,R: 結案與轉銜
    C->>S: PUT EpisodeOfCare、Encounter（結案）
    C->>S: POST Bundle（document，首筆為 Composition）
    R->>S: GET Bundle/{id}
    S-->>R: 200 OK（摘要文件 Bundle）
</pre>

### 如何閱讀這個實作指引（IG）

TW HomeCare IG 之網站架構如下圖所示，各章節說明如後。

<pre class="mermaid">
flowchart LR
    IG[TW HomeCare IG]
    IG --> A[應用說明]
    IG --> T[主題說明]
    IG --> N[規範文件]
    IG --> E[範例]
    IG --> D[結構定義與範例檔下載]
    IG --> S[安全性]
    IG --> K[聯測賽道說明]
    IG --> H[版本異動]
    T --> T1[在宅急症照護]
    T --> T2[視覺化邏輯模型（欄位對照）]
    N --> N1[能力聲明]
    N --> N2[查詢參數及操作定義]
    N --> N3[邏輯模型]
    N --> N4[FHIR Profiles 及 Extensions]
    N --> N5[專門術語]
</pre>

- **[應用說明](index.html)**：本指引之介紹、背景、範圍、閱讀說明及作者與貢獻者。
- **主題說明**
  - **[在宅急症照護](hah.html)**：照護流程、繼承關係、Profiles、術語與文件範例總覽。
  - **[視覺化邏輯模型（欄位對照）](hah-mapping.html)**：以邏輯模型為主，對照 150 個資料元素至各 Profile 之欄位。
- **[規範文件](artifacts.html)**：本指引所有規範文件之總覽。
  - **[能力聲明](capability-statements.html)**：伺服端必須支援、用戶端建議支援之 Profiles、RESTful 互動與查詢參數。
  - **[查詢參數及操作定義](searchparameters-and-operation.html)**：各資源類型可使用之查詢參數與操作定義。
  - **[邏輯模型](logical-models.html)**：在宅急症照護資料集之邏輯模型，可透過其「Mappings」頁籤瞭解各資料項目對應之 Profile 欄位。
  - **[FHIR Profiles 及 Extensions](profiles-and-extensions.html)**：所有 Profiles 與 Extensions 之定義。
  - **[專門術語](terminologies.html)**：本指引定義之代碼系統（CodeSystems）與值集（ValueSets）。
- **[範例](examples.html)**：所有 Profiles 之範例。
- **[結構定義與範例檔下載](downloads.html)**：完整 IG 網站壓縮檔、套件（package.tgz）、規範定義檔與範例壓縮檔。
- **[安全性](security.html)**：採用本指引實作時，有關通訊、認證、授權與稽核之要求。
- **[聯測賽道說明](2026-track4.html)**：2026 專案聯測賽道 4 之情境、角色與交易規格。
- **[版本異動](changes.html)**：各版本之異動內容與改版原因。

### 作者與貢獻者

<table class="grid rwd-table">
  <thead>
    <tr class="header">
      <th style="width:10%; vertical-align: middle;">角色</th>
      <th style="width:10%; vertical-align: middle;">貢獻版次</th>
      <th style="width:25%; vertical-align: middle;">機構名稱</th>
      <th style="width:15%; vertical-align: middle;">姓名</th>
      <th style="width:30%; vertical-align: middle;">所屬單位</th>
      <th style="vertical-align: middle;">聯絡方式</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="vertical-align: middle;">作者</td>
      <td style="vertical-align: middle;">0.1.0</td>
      <td rowspan="5" style="vertical-align: middle;">經濟部產業發展署<br />（Industrial Development Administration, Ministry of Economic Affairs）</td>
      <td style="vertical-align: middle;">楊宇凡（Yu-Fan Yang）</td>
      <td style="vertical-align: middle;">矽塔資訊服務有限公司<br />（Sitatech Information Services Co., Ltd）</td>
      <td style="vertical-align: middle;"><a href="mailto:ceo@sita.tech">ceo@sita.tech</a></td>
    </tr>
    <tr>
      <td style="vertical-align: middle;">貢獻者</td>
      <td style="vertical-align: middle;">0.1.0</td>
      <td style="vertical-align: middle;">陳靖勳（Jing-Syun Chen）</td>
      <td style="vertical-align: middle;">矽塔資訊服務有限公司<br />（Sitatech Information Services Co., Ltd）</td>
      <td style="vertical-align: middle;"><a href="mailto:pt@sita.tech">pt@sita.tech</a></td>
    </tr>
    <tr>
      <td style="vertical-align: middle;">貢獻者</td>
      <td style="vertical-align: middle;">0.1.0</td>
      <td style="vertical-align: middle;">張士宏（Shih-Hong Jhang）</td>
      <td style="vertical-align: middle;">矽塔資訊服務有限公司<br />（Sitatech Information Services Co., Ltd）</td>
      <td style="vertical-align: middle;"><a href="mailto:kevin0216@sita.tech">kevin0216@sita.tech</a></td>
    </tr>
    <tr>
      <td style="vertical-align: middle;">貢獻者</td>
      <td style="vertical-align: middle;">0.1.0</td>
      <td style="vertical-align: middle;">李祥豪（Siang-Hao Lee）</td>
      <td style="vertical-align: middle;">九日生行動健康科技公司<br />（9Rise International Mobile Health Technology Co., Ltd.）</td>
      <td style="vertical-align: middle;"><a href="mailto:shvoidlee@gmail.com">shvoidlee@gmail.com</a></td>
    </tr>
    <tr>
      <td style="vertical-align: middle;">貢獻者</td>
      <td style="vertical-align: middle;">0.1.0</td>
      <td style="vertical-align: middle;">楊宗翰（Chung-Han Yang）</td>
      <td style="vertical-align: middle;">九日生行動健康科技公司<br />（9Rise International Mobile Health Technology Co., Ltd.）</td>
      <td style="vertical-align: middle;"></td>
    </tr>
  </tbody>
</table>
