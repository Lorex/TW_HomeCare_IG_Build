### 安全性

實作者**建議應該（SHOULD）**了解與 FHIR 交易相關的[安全考量](http://hl7.org/fhir/R4/security.html)，特別是以下項目：

- [通訊（Communication）](http://hl7.org/fhir/R4/security.html#http)
- [驗證（Authentication）](http://hl7.org/fhir/R4/security.html#authentication)
- [授權／存取控制（Authorization/Access Control）](http://hl7.org/fhir/R4/security.html#authorization/access%20control)
- [稽核日誌（Audit Logging）](http://hl7.org/fhir/R4/security.html#audit%20logging)
- [數位簽章（Digital Signatures）](http://hl7.org/fhir/R4/security.html#digital%20signatures)
- [安全標籤（Security Labels）](http://hl7.org/fhir/R4/security-labels.html)
- [說明（Narrative）](http://hl7.org/fhir/R4/security.html#narrative)

就 TW HomeCare IG 而言，安全一致性要求如下：

- 系統**建議應該（SHOULD）**保留各種交易的稽核日誌（audit logs）。
- 系統**建議應該（SHOULD）**符合 [FHIR 通訊安全（Communications Security）](http://hl7.org/fhir/R4/security.html#http)要求，所有交易皆以 TLS 加密傳輸。
- 對於認證和授權，系統**建議應該（SHOULD）**支援用於用戶端與伺服器互動的 [SMART App 執行框架（launch framework）](http://www.hl7.org/fhir/smart-app-launch/history.cfml)。SMART 以 OAuth 2.0 scope 表達授權的資源與操作範圍。
- 系統**建議應該（SHOULD）**依據國家、地方和機構政策實作同意要求。在宅急症照護之同意內容以 [HAHConsent](StructureDefinition-HAHConsent.html) 記錄，業務夥伴協定（Business Associate Agreements）**建議應該（SHOULD）**記錄系統相互同意的要求。
- 系統**可以（MAY）**透過加密和相關存取控制來保護資料的機密性。

#### 在宅醫療情境之補充考量

- 在宅照護團隊常於個案住家以行動裝置存取資料，系統**建議應該（SHOULD）**對裝置端之快取與離線資料加密，並於裝置遺失時可撤銷其存取權杖。
- 視訊與電話訪視之紀錄以 Encounter 表達，影音內容本身不在本指引之交換範圍。若以 [HAHDocumentReference](StructureDefinition-HAHDocumentReference.html) 附加影像或掃描檔，系統**建議應該（SHOULD）**限制其存取對象為該次收案療程之照護團隊成員。
- 結案與轉銜摘要文件交付接續照護機構前，系統**建議應該（SHOULD）**確認個案之同意範圍包含該機構。
