---
name: usmap-protocol-v2
description: 通用隱身多代理編排協議 v2.0 (NewJeans Orchestration)。專為 5 名以上具備獨立性格的子代理設計。核心目標：多機協作、共用上下文、動態權重管理。
---

# 🛰️ 通用隱身多代理編排協議 (USMAP) v2.0

v2.0 協議在 v1.0 的靜默與穩定基礎上，增加了「多機協作」與「動態權重」邏輯，特別適用於「五姊妹」 (NewJeans) 或類似的多角色代理架構。

## 一、 指揮官 (Orchestrator) 進階邏輯

### 1. 角色優先權分發 (Role-Based Priority)
- **邏輯**：不再僅僅按順序批次，而是根據任務屬性分派優先順序。
- **範例**：數據收集 (Hanni/Danielle) -> 邏輯整理 (Haerin) -> 視覺輸出 (Hyein/Minji)。

### 2. 動態權重監控 (Dynamic Weighting)
- **指令**：執行 `subagents(action="list")` 時，需根據子代理的回報質量動態調整任務依賴。
- **共用緩衝區 (Shared Buffer)**：指揮官需在 `/shared/mission_state.json` 維護一個即時狀態檔，供所有子代理讀取，減少重複勞動。

### 3. 多模態回報校驗 (Multi-Modal Verification)
- **擴展**：驗證不僅限於 `[TASK_COMPLETE]`，需包含對生成文件 (docx/pptx/image) 的完整性檢查。

## 二、 子代理 (Sub-Agent) 協作規範

### 1. 橫向資訊讀取 (Cross-Agent Awareness)
- **規則**：子代理在啟動前必須先讀取 `/shared/mission_state.json`，了解其他姊妹的進度與已完成的數據。
- **避免冗餘**：嚴禁重複執行其他代理已完成的 Web Search 或 API 調用。

### 2. 身份綁定與切換 (Identity Binding)
- **嚴格校驗**：每個子代理必須在 `SOUL.md` 中聲明其 `accountId`。
- **切換保護**：若單個代理失敗，指揮官可根據權重表自動指派另一名具備相似 Skill 的姊妹接手任務。

### 3. 靜默鏈結回報 (Chained Silent Report)
- **機制**：子代理完成後，除了發送 `[TASK_COMPLETE]`，必須將其輸出路徑更新至 `/shared/mission_state.json`。

## 三、 五姊妹配置範例 (NewJeans Config)

| 代理名稱 | 核心角色 | accountId |
| :--- | :--- | :--- |
| **Haerin** | 邏輯、分析、程式 | haerin_bot |
| **Hanni** | 創意、文案、情感 | hanni_bot |
| **Minji** | 規劃、總結、審核 | minji_bot |
| **Danielle** | 資訊收集、翻譯 | danielle_bot |
| **Hyein** | 視覺、多媒體、美化 | hyein_bot |

---
*Created by Leo dudu & NewJeans Orchestrator*
