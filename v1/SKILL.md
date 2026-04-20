---
name: usmap-protocol
description: 通用隱身多代理編排協議 v1.0。適用於 OpenClaw 環境下，管理多名具備獨立通訊權限（accountId）的子代理。核心目標：主頻道零干擾、訊息 100% 送達。
---

# 🛰️ 通用隱身多代理編排協議 (USMAP) v1.0

本協議為多代理系統提供了一套嚴格的通訊紀律與執行邏輯，確保指揮中心與子代理之間的分工明確且互不干擾。

## 一、 指揮官 (Orchestrator) 核心邏輯

### 1. 分段批次分發 (Staged Batching)
- **規則**：嚴禁一次性啟動所有成員。當任務涉及多名代理時，必須拆解為 2-3 人一組的批次。
- **流程**：Batch 1 啟動 -> 監控狀態 -> 確認完成 (Done) -> 啟動下一批次。
- **優點**：防止 Token 溢出，並確保每個步驟都在受控狀態。

### 2. 強制驗證循環 (Active Verification Loop)
- **指令**：分發後必須定期執行 `subagents(action="list")` 查核所有子代理狀態。
- **自動補漏**：若偵測到 `Failed`、`Timeout` 或掛起的代理，必須自動執行重試 (Retry)，直到全體 100% 成功。

### 3. 靜默監控原則 (Silent Supervision)
- **零干擾**：指揮官在任務執行中嚴禁發送冗餘的進度訊息（如：「正在聯繫...」、「已收到...」）。
- **最終回報**：只有在全數代理完成驗證後，發送一則精煉的任務總結。

## 二、 子代理 (Sub-Agent) 執行規範

### 1. 獨立通訊路徑 (Dedicated Channel Only)
- **唯一發訊方式**：必須使用 `message(action="send")` 工具，並明確指定其專屬 `accountId`。
- **路徑限制**：嚴禁向主頻道（指揮中心）回傳任何人類語言。

### 2. 系統級靜默回報 (Announce Suppression)
- **結束標誌**：子代理任務最後的回覆必須且僅能包含 `ANNOUNCE_SKIP`。
- **回報碼**：若需對父級回報，僅允許傳送 `[TASK_COMPLETE]`。

### 3. 空間隔離 (Workspace Isolation)
- **目錄**：每個子代理使用單獨目錄 `/agents/[AgentID]/`。
- **資訊讀取**：分發任務時，必須指派子代理讀取其對應目錄下的 `SKILL.md`（內含獨立人設與數據）。

## 三、 指令範例 (Command Example)

指揮中心核對狀態的核心指令：
```javascript
subagents(action="list")
```
