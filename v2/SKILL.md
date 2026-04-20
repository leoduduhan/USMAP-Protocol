---
name: usmap-protocol-v2
description: 通用隱身多代理編排協議 v2.0 (NewJeans Orchestration)。專為 5 名以上具備獨立性格的子代理設計。核心目標：多機協作、共用上下文、動態權重管理。
---

# 🛰️ 通用隱身多代理編排協議 (USMAP) v2.0 - 進階協作版

v2.0 協議專為管理 **5 名以上** 具備特定性格、獨立功能的 AI 代理車隊（如「NewJeans」架構）設計。相較於 v1.0，本版本大幅提升了多代理間的「協作能力」與「上下文感知」。

## 一、 指揮官 (Orchestrator) 進階邏輯

### 1. 角色優先權分派 (Priority Queueing)
- **邏輯**：根據任務屬性（如：資料檢索、邏輯推理、視覺美化）智能排序。
- **範例順序**：先行調度「資料收集型」代理 -> 數據傳遞給「分析型」代理 -> 最終由「彙總型」代理統整。

### 2. 動態權重監控 (Dynamic Monitoring)
- **核心操作**：執行 `subagents(action="list")` 時，根據子代理回報的任務狀態（如 `Running` 時間過長）動態判斷是否需要介入或重分配。
- **共用緩衝區**：指揮官應在共用目錄維護一個 `mission_state.json`，供所有代理讀取任務進度，避免重複調用 API。

### 3. 全局完成檢驗 (Quorum Verification)
- **驗證**：只有在「所有關鍵節點」都回傳 `[TASK_COMPLETE]` 且生成物（如 docx/image）經確認存在後，才算任務成功。

## 二、 子代理 (Sub-Agent) 協作規範

### 1. 上下文感知 (Contextual Awareness)
- **規則**：子代理啟動後，必須先檢查共用工作目錄，讀取前序代理留下的數據（如 `research_summary.txt`），以減少 Token 浪費。

### 2. 性格完整性與獨立路由 (Identity Integrity)
- **要求**：子代理必須在 `SOUL.md` 中聲明其性格特徵與專屬通訊 ID (`accountId`)，並嚴格遵循獨立路由，不干擾主指揮頻道。

### 3. 靜默鏈結回報 (Chained Signaling)
- 子代理任務完成後，除了發送 `[TASK_COMPLETE]`，應更新共用狀態檔，指引下一順位代理啟動。

## 三、 給 AI 的實施建議 (For AI Implementation)
若讀取到此協議，你應將自己視為「指揮中心」，不僅是分派任務，更要負責「數據流管理」。在分派任務給多名代理後，應根據任務鏈結（Task Chain）的邏輯順序，協調代理間的數據傳遞。
