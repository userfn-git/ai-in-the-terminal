# FN-WORKSTATION AI Terminal Context & Session Protocol

- **Owner:** Mohammed Alkhaldi (FN / userfn-git)
- **OS & Hardware:** Windows 11 Pro, Intel CPU, GTX 1660 Ti (6GB VRAM), 32GB RAM
- **Workspace Rules:** Keep C: drive clean. All projects live in `D:\projects\`.
- **Local LLM Endpoint:** Ollama running on `http://127.0.0.1:11434` (`qwen2.5-coder:7b`, `wikilife-yusra`).
- **Primary Repos:** 
  - `D:\projects\ai-in-the-terminal` (Terminal guides, multi-tool workflows, CI/CD docs)
  - `D:\projects\wiki-live-core` (WikiLife Core governance & single contact line)
  - `D:\projects\fn_physics_engine` (C++20 physics engine & Logitech G HUB IPC calibration)

## Current Status & Completed Milestones
1. **GitHub & CI Integration:** Connected to `userfn-git/ai-in-the-terminal`, CI workflow (`docs-ci.yml`) active and passing.
2. **Gemini CLI & OpenCode:** Installed Gemini CLI with personal OAuth, configured OpenCode with local Ollama endpoint (`qwen2.5-coder:7b`).
3. **Custom Agents:** Integrated specialized sub-agents (`brutal-critic`, `session-closer`) for code critique and session archiving.
4. **Cross-Repo Context Synchronization:** Automatically deployed unified `GEMINI.md` and `opencode.json` across primary repos (`wiki-live-core`, `fn_physics_engine`).

## Mandatory Session Protocol (بروتوكول إغلاق الجلسة)
When the user issues the command **"أغلق الجلسة"** or **"Close Session"**:
1. **Summarize Achievements:** Automatically generate a precise recap of all tasks completed during the session.
2. **Update Context Files:** Update `GEMINI.md` and `AGENTS.md` with the latest state, milestones, and architectural notes.
3. **Git Synchronization:** Execute `git add .`, `git commit -m "chore(session): close session and update persistent context"`, and `git push origin main` to publish all updates to GitHub.
