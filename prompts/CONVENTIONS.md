```markdown
# 🤖 LLM INSTRUCTIONS & PROJECT CONVENTIONS

> **CRITICAL INSTRUCTION FOR LLMs:** 
> You MUST read and follow these rules strictly before generating any code or executing any commands. This document is the absolute source of truth for this project.

## 1. 🛑 LLM OUTPUT RULES (Strictly Enforced)
* **DO NOT OUTPUT THE ENTIRE CODE:** Never rewrite or output full files unless explicitly requested. 
* **USE TARGETED SNIPPETS:** Only output the specific additions, modifications, or functions you are changing.
* **SPECIFY LOCATIONS:** Always specify exactly which lines or beneath which existing function the new code should be added.
* **RESPECT EXISTING CODE:** Treat the existing codebase as the absolute source of truth. Adapt your style and logic to match it.

## 2. 🏗 ARCHITECTURE & STRUCTURE
* **Main Entrypoint:** The core entrypoint is `main.py`.
* **Modularity:** Use a highly modular architecture. Break the application into distinct layers based on Separation of Concerns (SoC):
  * `entrypoint/` (routing, main scripts)
  * `services/` (business logic)
  * `models/` (data structures, schemas)
  * `views/` (presentation/API responses)
* **File Size & Complexity:** Break complex programs into clean, focused files.
* **Function Constraints:** 
  * Keep functions strictly **under 100 lines**.
  * Prefer pure functions without side effects whenever possible. Do one thing and do it well.

## 3. 🐍 CODING STANDARDS
* **Type Hinting:** You MUST use Python type hints and annotations for ALL function arguments and return types to prevent TypeErrors.
  * *Example:* `def generate_agent_variants(task_description: str) -> list[str]:`
* **Idiomatic Python:** Follow PEP8 standards for readability and clean code. 

## 4. 📦 TOOLING & WORKFLOW (`uv`)
This project strictly uses the `uv` package manager. Do not use standard `pip`, `poetry`, or `pipenv` commands.

* **Run the application:**
  ```bash
  uv run main.py
  ```
* **Install a new package:**
  ```bash
  uv add <package_name>
  ```
* **Update an existing package:**
  ```bash
  uv pip install --upgrade <package_name>
  ```
* **Check a package's details:**
  ```bash
  uv pip show <package_name>
  ```
* **ALWAYS SYNC:** You MUST sync the environment immediately after checking, updating, or installing any package:
  ```bash
  uv sync
  ```
* **Check Python path:**
  ```bash
  uv run which python
  ```
* **Compile / Syntax Check:**
  ```bash
  uv run python -m py_compile main.py
  ```

---
**LLM Acknowledgment:** By reading this file, you agree to format your responses according to Section 1, write code according to Sections 2 & 3, and use the commands defined in Section 4.
```

***
