### 查詢參數及操作定義

本頁列出臺灣在宅醫療實作指引（TW HomeCare IG）各資源類型可使用的查詢參數（SearchParameter）與操作定義（OperationDefinition），內容與[能力聲明](capability-statements.html)一致。

#### 查詢參數

本指引未自訂 SearchParameter，所列參數皆為 [FHIR R4](http://hl7.org/fhir/R4/searchparameter-registry.html) 標準查詢參數。伺服端**必須（SHALL）**支援下表所列參數，用戶端**建議（SHOULD）**依交換情境使用。查詢個案相關資料時，可使用 `subject=Patient/{id}` 或 `patient=Patient/{id}`。

| 資源類型 | 用途 | 支援互動 | 查詢參數（型態） | 對應 Profile |
| --- | --- | --- | --- | --- |
| Patient | 個案 | read、search-type、create、update | `_id`（token）、`identifier`（token）、`name`（string）、`birthdate`（date）、`gender`（token） | [HAHPatient](StructureDefinition-HAHPatient.html) |
| EpisodeOfCare | 收案療程 | read、search-type、create、update | `_id`（token）、`identifier`（token）、`patient`（reference）、`status`（token）、`date`（date）、`organization`（reference） | [HAHEpisodeOfCare](StructureDefinition-HAHEpisodeOfCare.html) |
| Encounter | 整段照護與單次訪視 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`class`（token）、`part-of`（reference）、`episode-of-care`（reference）、`date`（date） | [HAHEncounter](StructureDefinition-HAHEncounter.html)、[HAHAdmissionEncounter](StructureDefinition-HAHAdmissionEncounter.html)、[HAHVisitEncounter](StructureDefinition-HAHVisitEncounter.html) |
| CareTeam | 照護團隊 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token） | [HAHCareTeam](StructureDefinition-HAHCareTeam.html) |
| Task | 照護工作 | read、search-type、create、update | `_id`（token）、`patient`（reference）、`status`（token）、`code`（token）、`encounter`（reference）、`owner`（reference） | [HAHVisitTask](StructureDefinition-HAHVisitTask.html) |
| Questionnaire | 收案評估問卷 | read、search-type | `_id`（token）、`url`（uri）、`version`（token）、`status`（token） | [hah-intake-assessment](Questionnaire-hah-intake-assessment.html) |
| QuestionnaireResponse | 收案評估回覆 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`encounter`（reference）、`questionnaire`（reference）、`authored`（date） | [HAHAssessmentResponse](StructureDefinition-HAHAssessmentResponse.html) |
| Condition | 診斷與照護問題 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`code`（token）、`category`（token）、`encounter`（reference）、`clinical-status`（token） | [HAHCondition](StructureDefinition-HAHCondition.html) |
| CarePlan | 照護計畫 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`category`（token）、`encounter`（reference） | [HAHCarePlan](StructureDefinition-HAHCarePlan.html) |
| Goal | 照護目標 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`lifecycle-status`（token） | [HAHGoal](StructureDefinition-HAHGoal.html) |
| ServiceRequest | 服務請求 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`category`（token）、`code`（token）、`encounter`（reference）、`authored`（date） | [HAHServiceRequest](StructureDefinition-HAHServiceRequest.html) |
| ClinicalImpression | 臨床評估 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`encounter`（reference）、`date`（date） | [HAHClinicalImpression](StructureDefinition-HAHClinicalImpression.html) |
| Procedure | 處置紀錄 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`code`（token）、`encounter`（reference）、`date`（date） | [HAHProcedure](StructureDefinition-HAHProcedure.html) |
| Observation | 生理量測與檢驗結果 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`category`（token）、`code`（token）、`encounter`（reference）、`date`（date） | [LTCObservationVitalSigns](http://ltc-ig.fhir.tw/StructureDefinition-LTCObservationVitalSigns.html)、[HAHObservationLab](StructureDefinition-HAHObservationLab.html) |
| DiagnosticReport | 檢驗報告 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`category`（token）、`code`（token）、`encounter`（reference）、`date`（date） | [HAHDiagnosticReport](StructureDefinition-HAHDiagnosticReport.html) |
| Specimen | 檢體 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`type`（token）、`collected`（date） | [Specimen-twcore](https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition-Specimen-twcore.html) |
| MedicationRequest | 給藥處方 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`encounter`（reference）、`intent`（token）、`authoredon`（date） | [HAHMedicationRequest](StructureDefinition-HAHMedicationRequest.html) |
| MedicationAdministration | 給藥與輸注 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`context`（reference）、`request`（reference）、`effective-time`（date） | [HAHMedicationAdministration](StructureDefinition-HAHMedicationAdministration.html) |
| AllergyIntolerance | 過敏資訊 | read、search-type、create、update | `_id`（token）、`patient`（reference）、`code`（token）、`clinical-status`（token） | [HAHAllergyIntolerance](StructureDefinition-HAHAllergyIntolerance.html) |
| Device | 量測設備 | read、search-type、create、update | `_id`（token）、`identifier`（token）、`patient`（reference）、`type`（token）、`udi-carrier`（string） | [HAHDevice](StructureDefinition-HAHDevice.html) |
| Communication | 照會與交班 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`category`（token）、`encounter`（reference）、`sent`（date） | [HAHCommunication](StructureDefinition-HAHCommunication.html) |
| DocumentReference | 照護附件 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`category`（token）、`encounter`（reference）、`date`（date）、`type`（token） | [HAHDocumentReference](StructureDefinition-HAHDocumentReference.html) |
| Consent | 照護同意 | read、search-type、create、update | `_id`（token）、`patient`（reference）、`status`（token）、`category`（token）、`date`（date） | [HAHConsent](StructureDefinition-HAHConsent.html) |
| Composition | 結案與轉銜摘要 | read、search-type、create、update | `_id`（token）、`subject`（reference）、`patient`（reference）、`status`（token）、`encounter`（reference）、`date`（date）、`type`（token） | [HAHCompositionSummary](StructureDefinition-HAHCompositionSummary.html) |
| Bundle | 摘要文件 Bundle | read、search-type、create、update | `_id`（token）、`identifier`（token）、`type`（token）、`composition`（reference） | [HAHBundleSummary](StructureDefinition-HAHBundleSummary.html) |
| Organization | 機構 | read、search-type | `_id`（token）、`identifier`（token）、`name`（string） | [Organization-twltc](http://ltc-ig.fhir.tw/StructureDefinition-Organization-twltc.html) |
| Practitioner | 醫事人員 | read、search-type | `_id`（token）、`identifier`（token）、`name`（string） | [LTCPractitioner](http://ltc-ig.fhir.tw/StructureDefinition-LTCPractitioner.html) |
| PractitionerRole | 醫事人員角色 | read、search-type | `_id`（token）、`practitioner`（reference）、`organization`（reference） | [LTCPractitionerRole](http://ltc-ig.fhir.tw/StructureDefinition-LTCPractitionerRole.html) |
| RelatedPerson | 關係人 | read、search-type | `_id`（token）、`patient`（reference）、`name`（string） | [LTCRelatedPerson](http://ltc-ig.fhir.tw/StructureDefinition-LTCRelatedPerson.html) |
| Location | 照護地點 | read、search-type | `_id`（token）、`name`（string）、`address`（string） | [Location-twltc](http://ltc-ig.fhir.tw/StructureDefinition-Location-twltc.html) |
{: .grid .rwd-table}

#### 常用查詢範例

| 交換情境 | 查詢語法 |
| --- | --- |
| 查詢個案之收案療程 | `GET [base]/EpisodeOfCare?patient=Patient/{id}` |
| 查詢個案之整段在宅住院照護 | `GET [base]/Encounter?subject=Patient/{id}&class=IMP` |
| 查詢整段照護下之各次訪視 | `GET [base]/Encounter?subject=Patient/{id}&part-of=Encounter/{admission_id}` |
| 查詢個案體溫量測 | `GET [base]/Observation?subject=Patient/{id}&code=http://loinc.org\|8310-5` |
| 查詢待執行之照護工作 | `GET [base]/Task?patient=Patient/{id}&status=requested` |
| 查詢交班紀錄 | `GET [base]/Communication?subject=Patient/{id}&category=handover` |
{: .grid .rwd-table}

完整交易步驟請參閱[聯測賽道說明](2026-track4.html)。

#### 操作定義

本指引目前未自訂 OperationDefinition。結案與轉銜摘要以 `document` 類型之 Bundle（[HAHBundleSummary](StructureDefinition-HAHBundleSummary.html)）進行交換，以一般 RESTful 互動建立與讀取。
