# Repository Guidelines

本專案為臺灣在宅醫療實作指引（TW HomeCare IG，`tw.ltc.homecare`），採用 FHIR Shorthand (FSH) 建置，依賴 `tw.gov.mohw.twcore` 與 `tw.iii.ltc`。

- 僅作為 CI-Build 使用，不可設定或推送至 `ig.fhir.tw`（不可建立 `docs/CNAME`）。
- 撰寫語言以繁體中文為主，遵循 `sushi .` 與 `java -jar <publisher.jar> -ig . -tx https://tx.fhir.org` 驗證流程。
- 依 HL7 CI-Build 安全規範，repo 根目錄不可放置 `_genonce.sh` 等腳本，`publisher.jar` 請自行下載並放在 repo 之外。
