# Copilot Azure DevOps Release PR Summary Prompt

## 流程說明

1. 抓取最新 release PR 紀錄：
   - 取得 repo 目前 dev 分支最新合併的 PR（release PR），包含 PR 標題、描述、來源/目標分支、合併 commit。

2. 取得 PR 連結的 Work Items：
   - 透過 Azure DevOps API 查詢該 PR 關聯的所有 work item（Epic、Feature、Task 等），並取得每個 work item 的標題、描述、類型。

3. 取得本次換版程式內容：
   - 以 PR 合併 commit 為基準，取得本次 release 前後的 commit 差異（git diff），列出所有異動檔案及其內容。

4. 整理並生成文件：
   - 將 PR 資訊、work item 詳細內容、程式異動內容、commit message 以 Markdown 格式彙整成一份 release summary 文件。

## 產出範例

- PR 標題、描述、來源/目標分支
- 連結的 work item（ID、標題、描述、類型）
- 本次 PR 改動檔案及內容
- commit message
- 自然語言簡述本次 release

---

此流程可用於自動化產出 Azure DevOps release PR 的完整換版紀錄文件。
