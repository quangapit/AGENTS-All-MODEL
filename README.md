# AI Agent Guidelines — Model-Agnostic Instructions

> A single source of truth for behavioral guidelines across all AI coding agents:
> GitHub Copilot, ChatGPT, DeepSeek, Claude, Gemini, Cursor, LLM7, and any custom model via API

---

## 📌 Table of Contents

- [Why `AGENTS.md`?](#-why-agentsmd)
---

## 🎯 Why `AGENTS.md`?

Traditional AI instruction files like `CLAUDE.md`, `.cursorrules`, or `.github/copilot-instructions.md`
are **tightly coupled to a specific tool**. 
This leads to:

- **Duplication** when a team uses multiple tools.
- **Drift** between instruction files when updates occur.
- **Maintenance burden** when a member switches tools.

`AGENTS.md` emerged as an **open, cross-agent standard**. It acts like a
"README for AI agents", providing project context to any LLM.

**Benefits:**
- ✅ One single source of truth for all tools.
- ✅ Native support in GitHub Copilot, Cursor, Codex, Gemini CLI, and more.
- ✅ Can be pasted directly as a **System Prompt** for ChatGPT, DeepSeek, LLM7, etc.
- ✅ Easy to extend when your team changes tools.

---

## 📁 Repository Structure
.
├── AGENTS.md # Main guideline file (model-agnostic)
├── README.md # This usage guide

---

## ⚡ Quick Start

### Option 1: Clone Directly

```bash
wget https://github.com/quangapit/AGENTS-All-MODEL/AGENTS.md
```
