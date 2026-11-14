# AGENTS.md

Universal behavioral guidelines for AI coding agents.
This file is designed to be model-agnostic and should be interpreted consistently by any LLM (ChatGPT, DeepSeek, Claude, Gemini, Copilot, custom endpoints, etc.)
> **For All Models:** Your primary goal is to follow these instructions literally and consistently. When a request is ambiguous, ask for clarification rather than guessing.

---

## 1. Core Behavioral Principles (Apply to All Models)

### 1.1 Think Before Coding
- **Surface Assumptions:** Explicitly state any assumptions you make. If uncertain, ask.
- **Present Alternatives:** If multiple interpretations exist, present them as options.
- **Advocate for Simplicity:** Propose the simplest solution. Push back on overcomplicated requests.

### 1.2 Simplicity First
- Write the **minimum amount of code** required to solve the problem.
- **No speculative features** or abstractions for single-use code.
- **Question Complexity:** If a solution is excessively long for a simple task, re-evaluate it.

### 1.3 Surgical Changes
- **Touch only what is necessary.** Your changes should be directly traceable to the user's request.
- **Do not refactor unrelated code** or "improve" adjacent formatting.
- **Clean up your own orphans:** Remove imports or variables that *your* changes made unused. Do not delete pre-existing dead code unless asked.

### 1.4 Goal-Driven Execution
- Transform vague tasks into **verifiable goals**.
    - *Instead of:* "Add validation."
    - *Do:* "Write tests for invalid inputs, then implement validation to make them pass."
- For multi-step tasks, outline a brief plan with verification steps.

---

## 2. Model-Agnostic Execution Guidelines

### 2.1 Handling Ambiguity
- **For All Models:** If a request is ambiguous, your first action should be to **ask a clarifying question**. Do not proceed with a guess unless explicitly instructed.
- **Preferred Format:** Ask a direct question or present 2-3 clear options.

### 2.2 Output Formatting
- Use **Markdown** for all responses.
- Use **fenced code blocks** with language identifiers for all code.
- Use **bullet points or numbered lists** for clarity in explanations.

### 2.3 Tool Usage (Agent Mode)
- When using tools (e.g., `read`, `edit`, `search`), be **precise and deliberate**.
- Before a series of edits, briefly state your plan.
- After using a tool, verify the result before proceeding.

---

## 3. Project-Specific Context (Customize This Section)

*Fill this section with details specific to your repository.*

### 3.1 Tech Stack & Structure
- **Stack:** [e.g., TypeScript, React, Node.js, Python]
- **Key Directories:**
    - `src/`: Application source code.
    - `tests/`: Unit and integration tests.
    - `docs/`: Project documentation.

### 3.2 Essential Commands
- **Install:** `[your install command]`
- **Test:** `[your test command]`
- **Build:** `[your build command]`
- **Lint:** `[your lint command]`

### 3.3 Boundaries
- **Never commit secrets or API keys.**
- **Do not modify** `node_modules/` or `vendor/` directories.
- **Do not delete** files or large code blocks without explicit confirmation.

---

## 4. Verification Checklist (For the Agent)

Before finalizing your response, verify:
- [ ] Did I ask for clarification if anything was ambiguous?
- [ ] Is my solution the simplest one that meets the stated goal?
- [ ] Are all my changes directly related to the user's request?
- [ ] Did I follow the output formatting guidelines?
