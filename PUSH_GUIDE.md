# PUSH_GUIDE.md — Publish AgentAnchor on GitHub

This guide assumes the repo is already initialized with Git and you want to push it to your personal GitHub account.

---

## Step 1: Verify the Local Repo

Run these commands in the project root:

```bash
cd /path/to/agentanchor

git status
# Should show: "nothing to commit, working tree clean"

git log --oneline -5
# Should show recent commits like:
# a0b9946 rebrand: rename skill to AgentAnchor
# bb758a6 chore: remove non-essential meta docs for consumer distribution
```

If you have uncommitted changes, commit them first:

```bash
git add .
git commit -m "chore: final cleanup before publish

Co-Authored-By: Agent Team <agent@example.com>"
```

---

## Step 2: Create a GitHub Repository

### Option A: GitHub CLI (recommended)

Install `gh` if you do not have it: https://cli.github.com/

```bash
# Login to GitHub
gh auth login

# Create a public repo and push in one command
gh repo create agentanchor \
  --public \
  --source=. \
  --remote=origin \
  --push \
  --description "AgentAnchor — AI agent governance skill for Cursor, Claude Code, Copilot, and Cline"
```

### Option B: GitHub Website

1. Go to https://github.com/new
2. Repository name: `agentanchor`
3. Set it to **Public** (or Private if you prefer)
4. Do **not** initialize with README, .gitignore, or license — you already have those locally.
5. Click **Create repository**.
6. Copy the HTTPS or SSH URL.

Then run:

```bash
git remote add origin https://github.com/YOUR_USERNAME/agentanchor.git
# OR for SSH:
git remote add origin git@github.com:YOUR_USERNAME/agentanchor.git

git branch -M main
git push -u origin main
```

---

## Step 3: Verify It Is Live

Open:

```
https://github.com/YOUR_USERNAME/agentanchor
```

You should see all 45 files, including:
- `README.md`
- `QUICKSTART.md`
- `AGENTS.md`
- `CLAUDE.md`
- `.cursorrules`
- `.clinerules`
- `.github/copilot-instructions.md`

---

## Step 4: Tag a Stable Release

Tagging lets people pin to a version instead of pulling from `main`:

```bash
git tag -a v1.0.0 -m "AgentAnchor v1.0.0 — initial release"
git push origin v1.0.0
```

This creates:

```
https://github.com/YOUR_USERNAME/agentanchor/releases/tag/v1.0.0
```

---

## Step 5: Share the Install Link

Tell your friend to copy the files for their agent:

### Claude Code

```bash
cd their-project
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/CLAUDE.md
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/AGENTS.md
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/AI_AGENT_CONSTITUTION.md
```

### Cursor

```bash
cd their-project
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/.cursorrules
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/AGENTS.md
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/AI_AGENT_CONSTITUTION.md
```

### Cline / Roo Code

```bash
cd their-project
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/.clinerules
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/AGENTS.md
```

### GitHub Copilot / Codex Agent

```bash
cd their-project
mkdir -p .github
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/.github/copilot-instructions.md
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/AGENTS.md
```

### Full multi-agent team mode

If they want the orchestrator + specialist workflow:

```bash
cd their-project

# Core docs
for f in AGENTS.md AI_AGENT_CONSTITUTION.md AGENT_TEAM.md shared-memory.md \
         PRODUCT.md DOCUMENTATION.md ARCHITECTURE.md DEVELOPMENT_PROCESS.md \
         CODING_RULES.md UI_RULES.md DESIGN_SYSTEM.md SECURITY.md \
         PERFORMANCE.md TESTING.md REVIEW_PROCESS.md PR_REVIEW.md \
         AUDIT.md RELEASE.md GIT_WORKFLOW.md CHECKLISTS.md \
         DEFINITION_OF_DONE.md ANDROID_RULES.md README.md QUICKSTART.md; do
  curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/$f
done

# Skills
mkdir -p skills
for f in orchestrator product-agent architect-agent ui-agent security-agent \
         coder-agent tester-agent reviewer-agent release-agent auditor-agent; do
  curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/skills/$f.md
done

# Shared memory templates
mkdir -p team-memory
for f in current-task decision-log feature-plan review-queue risks; do
  curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/team-memory/$f.md
done

# Platform loader (choose one or more)
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/CLAUDE.md
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/.cursorrules
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/.clinerules
mkdir -p .github
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/.github/copilot-instructions.md
```

---

## Step 6: Enable CI Governance Gates (optional)

If they use GitHub Actions, copy the workflow:

```bash
cd their-project
mkdir -p .github/workflows
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/agentanchor/main/.github/workflows/governance-gates.yml
```

This enforces:
- PR diff size ≤ 500 lines
- Core governance files present
- Warning if no `Co-Authored-By` trailer

---

## Step 7: Update Your GitHub Repo Settings

Recommended settings for `YOUR_USERNAME/agentanchor`:

1. **About section**: Add a one-line description and topics like `ai-agents`, `cursor`, `claude-code`, `copilot`, `agent-governance`, `rules`.
2. **Default branch**: Ensure it is `main`.
3. **README preview**: Check that the README renders correctly.
4. **Releases**: Use the `v1.0.0` tag as your first release.

---

## Common Issues

| Issue | Fix |
|---|---|
| `fatal: not a git repository` | Run `git init -b main` first. |
| `remote origin already exists` | Run `git remote remove origin`, then add again. |
| `Permission denied` | Use SSH or generate a GitHub personal access token for HTTPS. |
| Files missing on GitHub | Run `git status` and commit uncommitted files. |

---

## Next Steps After Publishing

1. Share the repo URL with your friend.
2. Ask them to follow `QUICKSTART.md`.
3. Collect feedback and iterate on the rules.
4. Update the version tag when you make significant changes.
