### 能力聲明（Capability Statements）

本頁提供臺灣在宅醫療實作指引之能力聲明（CapabilityStatement）。能力聲明描述 FHIR Server 或 Client 所支援的 Profiles、RESTful 互動方式與查詢參數，供系統開發者進行規格對齊與互通性驗證。

#### TW HomeCare IG 能力聲明

- [臺灣在宅醫療實作指引 - 伺服端能力聲明](CapabilityStatement-CapabilityStatementHomeCareServer.html)
- [臺灣在宅醫療實作指引 - 用戶端能力聲明](CapabilityStatement-CapabilityStatementHomeCareClient.html)

#### 能力聲明說明

**伺服端能力聲明（Server CapabilityStatement）**

- 定義伺服端系統**必須（SHALL）**支援的 FHIR RESTful API 功能。
- 涵蓋 30 種資源類型之支援 Profiles、互動方式與查詢參數。
- 適用於提供 FHIR API 服務之資料儲存庫。

**用戶端能力聲明（Client CapabilityStatement）**

- 定義用戶端系統**建議（SHOULD）**支援的 FHIR RESTful API 功能。
- 用戶端可依實際參與之交換情境，選擇實作所需之資源類型與互動。
- 適用於在宅照護端系統、個案管理系統等使用 FHIR API 之系統。

#### 互動範圍

| 資源分類 | 資源類型 | 支援互動 |
| --- | --- | --- |
| 在宅急症臨床與行政資料 | Patient、EpisodeOfCare、Encounter、CareTeam、Task、QuestionnaireResponse、Condition、CarePlan、Goal、ServiceRequest、ClinicalImpression、Procedure、Observation、DiagnosticReport、Specimen、MedicationRequest、MedicationAdministration、AllergyIntolerance、Device、Communication、DocumentReference、Consent、Composition、Bundle | read、search-type、create、update |
| 預載之基本資料與問卷 | Organization、Practitioner、PractitionerRole、RelatedPerson、Location、Questionnaire | read、search-type |
{: .grid .rwd-table}

各資源類型之查詢參數詳見[查詢參數及操作定義](searchparameters-and-operation.html)，認證與授權要求詳見[安全性](security.html)。
