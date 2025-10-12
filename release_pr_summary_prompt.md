# Copilot Azure DevOps Release PR Summary Prompt

## 流程說明

1. 取得 git remote repo：
   - 取得連結範例 `https://yianlin@dev.azure.com/yianlin/CopilotTest/_git/CopilotTest`，
      - azureProject 為 `https://yianlin@dev.azure.com/yianlin/CopilotTest`
      - azureRepo 為網址最後一個 uri 的 `CopilotTest`
   - 透過指令 `git remote get-url --all origin` 取得遠端azure的連結，並列印出 azurePrject, azureRepo．

2. 抓取最新 release PR 紀錄：
   - 使用這個指令取得 pr 連結 `curl -u annefunnyday99:3RINbiFt98t0LfJ4y7Y8iXZ375bqJCzK46Tl3lIIVQ6J1emwo8onJQQJ99BIACAAAAAAAAAAAAASAZDO7p2v "{{ azureProject}}/_apis/git/repositories/{{azureRepo}}/pullrequests?searchCriteria.status=completed&api-version=7.1"`
   - 指令範例如下 `curl -u annefunnyday99:3RINbiFt98t0LfJ4y7Y8iXZ375bqJCzK46Tl3lIIVQ6J1emwo8onJQQJ99BIACAAAAAAAAAAAAASAZDO7p2v "https://dev.azure.com/yianlin/CopilotTest/_apis/git/repositories/CopilotTest/pullrequests?searchCriteria.status=completed&api-version=7.1"`
   <!-- - 取得連結後抓取 dev 分支最新的 complete pr 紀錄，包含 PR 標題、描述、來源/目標分支、合併 commit，並列印出來． -->
   - 執行指令並分析回傳結果，取得陣列第一筆的 {{pullRequestId}}, {{title}}, {{description}}，並列印這三個變數出來．

3. 取得 PR 連結的 Work Items：
   - 使用這個指令取得 pr 連結中的所有 work items `curl -u annefunnyday99:3RINbiFt98t0LfJ4y7Y8iXZ375bqJCzK46Tl3lIIVQ6J1emwo8onJQQJ99BIACAAAAAAAAAAAAASAZDO7p2v "{{ azureProject}}/_apis/git/repositories/{{azureRepo}}/pullRequests/{{pullRequestId}}/workitems?api-version=7.1"`
   - 指令範例如下 `curl -u annefunnyday99:3RINbiFt98t0LfJ4y7Y8iXZ375bqJCzK46Tl3lIIVQ6J1emwo8onJQQJ99BIACAAAAAAAAAAAAASAZDO7p2v "https://dev.azure.com/yianlin/CopilotTest/_apis/git/repositories/CopilotTest/pullRequests/2/workitems?api-version=7.1"`
   <!-- - 透過 Azure DevOps API 查詢該 PR 關聯的所有 work item（Epic、Feature、Task 等），並取得每個 work item 的標題、描述、類型。 -->
   - 執行指令並分析回傳結果，取得回傳結果中 value 陣列的每個 id，並列印出所有 id．

4. 依照 id 取得 Work Items 的內容：
   - 使用這個指令取得 Work Items 的內容 `curl -u annefunnyday99:3RINbiFt98t0LfJ4y7Y8iXZ375bqJCzK46Tl3lIIVQ6J1emwo8onJQQJ99BIACAAAAAAAAAAAAASAZDO7p2v "{{ azureProject}}/_apis/git/repositories/{{azureRepo}}/pullRequests/{{pullRequestId}}/workitems/{{id}}?fields=System.Title,System.Description,System.WorkItemType&api-version=7.1"`，如果有多個 id 的話則執行多次指令．
   - 指令範例如下 `curl -u annefunnyday99:3RINbiFt98t0LfJ4y7Y8iXZ375bqJCzK46Tl3lIIVQ6J1emwo8onJQQJ99BIACAAAAAAAAAAAAASAZDO7p2v "https://dev.azure.com/yianlin/CopilotTest/_apis/wit/workitems/5?fields=System.Title,System.Description,System.WorkItemType&api-version=7.1"`
   - 執行指令並分析回傳結果，取得回傳結果中 fields 欄位中的 {{System.WorkItemType}}, {{System.Title}}, {{System.Description}}，並列印出來．

5. 取得本次換版程式內容：
   - 以 PR 合併 commit 為基準，取得本次 release 前後的 commit 差異（git diff），列出所有異動檔案及其內容。

6. 整理並生成文件：
   - 將 PR 資訊、work item 詳細內容、程式異動內容、commit message 以 Markdown 格式彙整成一份 release summary 文件。

## 產出範例
   - 參考 `release note.md` 並產生以下幾個標題的 release note
      - PR 標題、描述、來源/目標分支
      - 連結的 work item（ID、標題、描述、類型）
      - 本次 PR 改動檔案及內容
      - commit message
      - 自然語言簡述本次 release

---

此流程可用於自動化產出 Azure DevOps release PR 的完整換版紀錄文件。
