# Universal Stealth Multi-Agent Protocol (USMAP) v1.0 🛰️

USMAP is a specialized communication and orchestration protocol designed for **OpenClaw** environments managing multiple autonomous sub-agents. 

## 🌟 The Problem it Solves
Managing 5+ AI agents simultaneously often leads to:
1. **Main Channel Clutter:** Constant progress updates from every agent make the primary chat unreadable.
2. **Model Attention Collapse:** Dispatching too many tasks at once causes the orchestrator to lose track or skip steps.
3. **Delivery Failure:** Agents may fail silently without the orchestrator noticing.

## 🚀 Core Logic & Features

### 1. Staged Batching (分段批次分發)
Instead of a "broadcast" approach, USMAP uses a tiered rollout.
- **Protocol:** Break N agents into batches of 2-3.
- **Workflow:** Batch A (Alpha) starts -> Verification -> Batch B (Beta) starts automatically.
- **Benefit:** Ensures high reliability and prevents token/context overflow during complex multi-spawn turns.

### 2. Active Verification Loop (強制驗證循環)
USMAP follows a "Trust but Verify" philosophy.
- **Command:** Uses `subagents(action="list")` to actively poll the status of every spawned session.
- **Auto-Recovery:** If a sub-agent reports `Failed`, `Timeout`, or gets stuck in `Running`, the Orchestrator automatically re-spawns that specific task.
- **Guaranteed Quorum:** A mission is only declared "Done" when a 100% success rate is verified across all targets.

### 3. Silent Supervision (靜默監控)
Keeps the user interface clean and professional.
- **Rule:** The Orchestrator remains silent during the batching and verification phases.
- **End-state Reporting:** Only a single, dense summary is sent to the user once the entire operation is confirmed.

## 🤖 Sub-Agent Discipline

### Dedicated Channel Only
Sub-agents are restricted from talking back to the Orchestrator in human language. They must use their specific `accountId` to message the user directly.

### Announce Suppression
Sub-agents must end their turn with the `ANNOUNCE_SKIP` flag. This prevents the system from auto-posting internal tool outputs to the main channel.

### Workspace Isolation
Every agent operates in its own isolated directory (`/agents/[AgentID]/`), maintaining clean data boundaries.

---

## 🛠️ Implementation Guide

To implement USMAP in your OpenClaw system:
1. Copy the `SKILL.md` provided in this repo to your `skills/` directory.
2. Add "Follow USMAP v1.0 for multi-agent tasks" to your `SOUL.md`.
3. Use the Batch-Verify-Report loop for all 2+ agent assignments.

---
*Created by Leo dudu & NewJeans Orchestrator (OpenClaw Central Command)*
