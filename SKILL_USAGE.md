# SKILL_USAGE.md — Use This Repo as an Agent Skill

This repo is designed to be consumed as an **agent skill / project rule set**. Below are the exact ways to plug it into different AI coding tools.

---

## Quick Pick

| Tool | File(s) to copy | Where to place them |
|---|---|---|
| **Claude Code** | `CLAUDE.md` + `AGENTS.md` | Repo root |
| **Cursor** | `.cursorrules` | Repo root |
| **GitHub Copilot / Codex Agent** | `.github/copilot-instructions.md` | `.github/copilot-instructions.md` |
| **Cline / Roo Code** | `.clinerules` | Repo root |
| **Generic agent** | `AGENTS.md` + skill files from `skills/` | Load as system prompt |
| **Aider** | `AGENTS.md` + `.cursorrules` content | `.aider.conf.yml` or conventions file |

---

## 1. Claude Code

Claude Code automatically reads `CLAUDE.md` at the repo root.

```bash
cd your-project
cp /path/to/ai-agent-governance-stack/CLAUDE.md ./
cp /path/to/ai-agent-governance-stack/AGENTS.md ./
cp /path/to/ai-agent-governance-stack/AI_AGENT_CONSTITUTION.md ./
```

Then just start Claude Code in that directory. It will:
1. Read `CLAUDE.md`
2. Route to `AGENTS.md` for every task
3. Read the correct governance document before coding

If you want multi-agent mode, also copy `AGENT_TEAM.md` and `team-memory/`.

---

## 2. Cursor

Cursor reads `.cursorrules` from the repo root automatically.

```bash
cd your-project
cp /path/to/ai-agent-governance-stack/.cursorrules ./
cp /path/to/ai-agent-governance-stack/AGENTS.md ./
cp /path/to/ai-agent-governance-stack/AI_AGENT_CONSTITUTION.md ./
```

For multi-agent workflow support, also copy `AGENT_TEAM.md`, `skills/`, and `team-memory/`.

---

## 3. GitHub Copilot / Codex Agent

Copilot Workspace and Codex Agent read `.github/copilot-instructions.md`.

```bash
cd your-project
mkdir -p .github
cp /path/to/ai-agent-governance-stack/.github/copilot-instructions.md ./.github/
cp /path/to/ai-agent-governance-stack/AGENTS.md ./
```

Ensure AI-generated PRs are labeled `ai-generated` and require human review.

---

## 4. Cline / Roo Code

Cline and Roo Code read `.clinerules` from the repo root.

```bash
cd your-project
cp /path/to/ai-agent-governance-stack/.clinerules ./
cp /path/to/ai-agent-governance-stack/AGENTS.md ./
```

---

## 5. Generic / Custom Agent

Load `AGENTS.md` as part of the system prompt. For a task, also load the relevant skill:

| Task | Load |
|---|---|
| Product validation | `skills/product-agent.md` + `PRODUCT.md` |
| Architecture | `skills/architect-agent.md` + `ARCHITECTURE.md` |
| UI/UX | `skills/ui-agent.md` + `UI_RULES.md` + `DESIGN_SYSTEM.md` |
| Security review | `skills/security-agent.md` + `SECURITY.md` |
| Coding | `skills/coder-agent.md` + `CODING_RULES.md` |
| Testing | `skills/tester-agent.md` + `TESTING.md` |
| Review | `skills/reviewer-agent.md` + `REVIEW_PROCESS.md` + `PR_REVIEW.md` |
| Release | `skills/release-agent.md` + `RELEASE.md` |
| Audit | `skills/auditor-agent.md` + `AUDIT.md` |

---

## 6. Aider

Aider supports conventions files. Copy `.cursorrules` or `AGENTS.md` into `.aider.conf.yml` or a `.aider-conventions.md` file.

```bash
cd your-project
cp /path/to/ai-agent-governance-stack/AGENTS.md ./.aider-conventions.md
# OR
cp /path/to/ai-agent-governance-stack/.cursorrules ./.aider-conventions.md
```

---

## 7. As a Git Submodule / Subtree

Keep the governance stack in its own folder and pull updates later.

### Submodule

```bash
git submodule add https://github.com/YOUR_USERNAME/ai-agent-governance-stack.git .ai-governance
```

### Subtree (recommended)

```bash
git subtree add --prefix .ai-governance \
  https://github.com/YOUR_USERNAME/ai-agent-governance-stack.git main --squash

# Update later
git subtree pull --prefix .ai-governance \
  https://github.com/YOUR_USERNAME/ai-agent-governance-stack.git main --squash
```

If you use a subfolder, update cross-references in `AGENTS.md`.

---

## What End Users Need to Know

When someone clones your repo with these files, their agent will:
1. Read the rules automatically (depending on tool).
2. Route every task to the correct governance doc.
3. Stop on security red lines.
4. Require human approval for merges/releases.
5. Produce small, attributed, tested, reviewable changes.

They do **not** need to understand all 20 markdown files. They only need to know:
- `AGENTS.md` is the router.
- `AI_AGENT_CONSTITUTION.md` is the supreme law.
- Their agent will tell them which doc to read next.

---

## One-File Distributions

Some users may want a single-file version. You can generate these from the repo:

| Tool | One-file source |
|---|---|
| Cursor | `.cursorrules` |
| Claude Code | `CLAUDE.md` |
| Cline / Roo Code | `.clinerules` |
| Copilot | `.github/copilot-instructions.md` |

For a fully self-contained single prompt, concatenate `AI_AGENT_CONSTITUTION.md` + `AGENTS.md` + the platform file.

---

## CI Enforced Skill

Copy `.github/workflows/governance-gates.yml` to enforce the rules in CI. This makes the skill self-policing:
- PR size gate
- AI attribution check
- Core governance files presence check

---

## Summary

This repo is both:
1. **A standalone governance framework** you read and enforce manually.
2. **An agent skill** that major coding tools load automatically once the right file is at repo root.

The easiest adoption path is: copy the platform file + `AGENTS.md` + `AI_AGENT_CONSTITUTION.md` into your repo. The agent does the rest.
