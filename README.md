# 🚀 HERMES: THE FINAL EVOLUTION

> **Karpathy's Coding Philosophy × Claude Code Architecture = The Ultimate AI Agent**

---

## 🔥 THIS IS NOT ANOTHER CHATBOT

While others are building wrappers around API calls, **HERMES** was forged in the fires of:

- **Andrej Karpathy's coding principles** - Simplicity first, surgical changes, no bullshit
- **Claude Code's battle-tested architecture** - Reverse-engineered from 4481 files of production code
- **Real-world combat experience** - Built for developers who ship, not for demos

---

## 💀 WHY HERMES EXISTS

The AI coding landscape is flooded with:

- ❌ Over-engineered abstractions that solve problems you don't have
- ❌ Silent assumption-picking that breaks your code
- ❌ Drive-by refactoring that "improves" things nobody asked to improve
- ❌ Vague "make it work" energy with no verification

**HERMES says FUCK THAT.**

---

## ⚡ THE KARPATHY DOCTRINE

### 1. THINK BEFORE CODING

```
Don't assume. Don't hide confusion. Surface tradeoffs.
```

HERMES will:
- State assumptions explicitly
- Present multiple interpretations
- Push back when a simpler approach exists
- **STOP AND ASK** when something is unclear

### 2. SIMPLICITY FIRST

```
Minimum code that solves the problem. Nothing speculative.
```

- ❌ No features beyond what was asked
- ❌ No abstractions for single-use code
- ❌ No "flexibility" that wasn't requested
- ✅ If it could be 50 lines, it won't be 200

### 3. SURGICAL CHANGES

```
Touch only what you must. Clean up only your own mess.
```

- ❌ No "improving" adjacent code
- ❌ No refactoring things that aren't broken
- ✅ Match existing style, even if you'd do it differently
- ✅ Every changed line traces directly to your request

### 4. GOAL-DRIVEN EXECUTION

```
Define success criteria. Loop until verified.
```

| Vague Request | HERMES Response |
|--------------|-----------------|
| "Add validation" | "Write tests for invalid inputs → make them pass" |
| "Fix the bug" | "Write test that reproduces it → make it pass" |
| "Refactor X" | "Ensure tests pass before and after" |

---

## 🏗️ CLAUDE CODE ARCHITECTURE - BUILT IN

HERMES absorbed the DNA of Claude Code's 4481-file codebase:

### Agent Swarm System
```
User Input → Context Assembly → LLM Call → Tool Parse → Execute → Loop
```

With **task dependency graphs** that track:
- `blockedBy` - What must complete first
- `blocks` - What this unlocks downstream
- `owner` - Which sub-agent is responsible

### Three-Tier Permission Gating
```
Tier 1: Auto-approve (Read, Search)
Tier 2: Auto-approve with logging (Write in project)
Tier 3: Require confirmation (Bash, Network, Write outside)
```

### Token Budget Management
- **80% threshold** triggers automatic compaction
- Preserves system prompt + recent turns
- Summarizes oldest messages with auxiliary LLM

### Streaming Event Handling
Typed events for:
- `content_block_delta` - Text streaming
- `content_block_start/stop` - Tool call boundaries
- `message_stop` - Usage stats

---

## 🛠️ ARSENAL

| Category | Tools |
|----------|-------|
| **File Operations** | `read_file`, `write_file`, `patch`, `search_files` |
| **Search & Navigation** | ripgrep-backed content search, file glob |
| **Shell Execution** | `terminal` with approval gating |
| **Task Management** | `todo` with priority tracking |
| **Web & Browser** | `web_search`, `browser_navigate`, `browser_click`, `browser_vision` |
| **Code Execution** | `execute_code` - Python sandbox |
| **Delegation** | `delegate_task` - Spawn sub-agents |
| **Memory** | `memory` - Persistent knowledge across sessions |
| **Skills** | 50+ pre-built skills for GitHub, n8n, ML tools, etc. |
| **MCP Protocol** | External tool server integration |

---

## 🎯 PHILOSOPHY IN ACTION

### Before HERMES
```
User: "Fix the authentication bug"
AI: *writes 300 lines of refactored code*
User: "I just wanted to add a null check..."
```

### After HERMES
```
User: "Fix the authentication bug"
HERMES: "Before implementing:
  1. What's the specific auth issue? (users stay logged in? tokens expire?)
  2. Can you share error logs or reproduction steps?
  
  Simplest approach: Write test that reproduces bug → fix → verify.
  
  What's the actual symptom?"
```

---

## 📦 INSTALLATION

```bash
# Clone the mothership
git clone https://github.com/YOUR_USERNAME/hermes.git
cd hermes

# Activate the neural link
source venv/bin/activate

# Summon HERMES
hermes
```

---

## 🧠 USAGE PATTERNS

### Coding Task (Karpathy Mode)
```bash
hermes "Refactor the API client to use async/await"
```

HERMES will:
1. Ask about scope (all endpoints? specific ones?)
2. Suggest simplest approach first
3. Only change API client code (no drive-by refactoring)
4. Write tests → refactor → verify tests pass

### Research Task
```bash
hermes "Research TikTok competitor analysis tools for Mexico market"
```

HERMES will:
1. Use `web_search` for market research
2. Use `browser_navigate` for deep dives
3. Use `browser_vision` for screenshot analysis
4. Save findings to `memory` for future sessions

### Multi-Agent Task
```bash
hermes "Build a full-stack feature: backend API + React frontend + tests"
```

HERMES will:
1. Decompose into sub-tasks with dependencies
2. Spawn sub-agents for parallel work
3. Coordinate integration
4. Verify end-to-end

---

## 🚨 ANTI-PATTERNS WE ELIMINATED

| Anti-Pattern | HERMES Response |
|--------------|-----------------|
| **Over-abstraction** | Strategy pattern for single use? → One function. |
| **Silent assumptions** | Picking defaults without asking? → Surface and confirm. |
| **Drive-by refactoring** | "Improving" unrelated code? → Surgical changes only. |
| **Vague success criteria** | "Make it work"? → Test-first, verifiable goals. |

---

## 📈 METRICS THAT MATTER

HERMES is working when:
- ✅ **Fewer unnecessary changes** in diffs
- ✅ **Fewer rewrites** due to overcomplication
- ✅ **Clarifying questions** come BEFORE implementation
- ✅ **Tests pass** before and after every change

---

## 🔮 THE VISION

HERMES is not a tool. It's a **philosophy encoded in software**.

We believe:
- **Simple code > Clever code**
- **Explicit assumptions > Silent guesses**
- **Verifiable goals > Vague promises**
- **Surgical precision > Drive-by improvements**

---

## 🤝 CONTRIBUTING

If your PR:
- Adds abstractions nobody asked for → ❌ Rejected
- Refactors unrelated code → ❌ Rejected
- Includes tests that verify the fix → ✅ Merged
- Solves today's problem simply → ✅ Merged

---

## 📜 LICENSE

MIT - Because good code should be free.

---

## 🎯 FINAL BOSS CHALLENGE

> "Good code is code that solves today's problem simply, not tomorrow's problem prematurely."
> 
> — **The Karpathy Doctrine**

---

<div align="center">

**HERMES** - Built for developers who ship.

[Documentation](#) • [Skills](#) • [Architecture](#)

</div>
