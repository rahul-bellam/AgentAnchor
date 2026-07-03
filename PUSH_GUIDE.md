# PUSH_GUIDE.md — Publish and Use This Governance Stack

## Step 1: Commit Everything Locally

Already initialized? Check status:

```bash
git status
```

Add all governance files and commit:

```bash
git add .
git commit -m "feat: initialize AI agent governance stack v1.0.0

- Add constitution, routing, domain rules, and validation evidence
- Add multi-agent team skill and shared-memory protocol
- Add platform instructions for Claude Code, Cursor, GitHub Copilot
- Enforces human approval, small PRs, AI attribution, and security gates

Co-Authored-By: Agent Team <agent@example.com>"
```

> The `Co-Authored-By` trailer is mandatory for AI-assisted commits per `AI_AGENT_CONSTITUTION.md`.

## Step 2: Create a Remote Repository

### GitHub

```bash
# Install GitHub CLI if needed: https://cli.github.com/
gh auth login
gh repo create ai-agent-governance-stack --public --source=. --remote=origin --push
```

Or create it in the browser and push:

```bash
git remote add origin https://github.com/YOUR_USERNAME/ai-agent-governance-stack.git
git branch -M main
git push -u origin main
```

### GitLab

```bash
git remote add origin https://gitlab.com/YOUR_USERNAME/ai-agent-governance-stack.git
git branch -M main
git push -u origin main
```

### Bitbucket / Azure DevOps

Use the HTTPS or SSH URL provided by the platform:

```bash
git remote add origin <REMOTE_URL>
git branch -M main
git push -u origin main
```

## Step 3: Adopt the Stack in a Real Project

### Option A: Copy into an Existing Repo

```bash
# From your target project
cd /path/to/your-project

git checkout -b chore/adopt-ai-governance

cp -r /path/to/ai-agent-governance-stack/{AGENTS.md,AI_AGENT_CONSTITUTION.md,*.md,skills,team-memory} ./

# Platform-specific file: pick one or more
cp /path/to/ai-agent-governance-stack/CLAUDE.md ./           # Claude Code
cp /path/to/ai-agent-governance-stack/.cursorrules ./        # Cursor
cp -r /path/to/ai-agent-governance-stack/.github ./          # GitHub Copilot

git add .
git commit -m "chore: adopt AI agent governance stack v1.0.0

Co-Authored-By: Agent Team <agent@example.com>"
git push -u origin chore/adopt-ai-governance
```

Open a PR and get human approval before merging.

### Option B: Use as a Subtree / Submodule

If you want to keep updates flowing from the governance repo:

```bash
# Add as a subtree
git subtree add --prefix .ai-governance \
  https://github.com/YOUR_USERNAME/ai-agent-governance-stack.git main --squash

# Update later
git subtree pull --prefix .ai-governance \
  https://github.com/YOUR_USERNAME/ai-agent-governance-stack.git main --squash
```

> Note: if you use a subfolder, update cross-references in `AGENTS.md`.

## Step 4: Configure Your Agent Platform

### Claude Code
- Ensure `CLAUDE.md` is at repo root. Claude Code reads it automatically.
- Start a task with: *"Read AGENTS.md and follow the orchestrator workflow."*

### Cursor
- `.cursorrules` at repo root is loaded automatically.
- Mention `AGENT_TEAM.md` for multi-step features.

### GitHub Copilot / Codex Agent
- `.github/copilot-instructions.md` is picked up by Copilot Workspace / Codex Agent.
- Ensure PRs are labeled `ai-generated`.

### Generic Agent
- Load `AGENTS.md` as system prompt.
- Load the relevant skill from `skills/`.
- Maintain `team-memory/` files.

## Step 5: Set Up CI Governance Gates

Add `.github/workflows/governance-gates.yml` to your project:

```yaml
name: Governance Gates
on:
  pull_request:
    branches: [main]
jobs:
  governance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Diff size gate
        run: |
          LINES=$(git diff --stat origin/main | tail -1 | awk '{print $4}')
          if [ -n "$LINES" ] && [ "$LINES" -gt 500 ]; then
            echo "PR too large: $LINES changed lines (max 500)"
            exit 1
          fi

      - name: Require AI attribution
        run: |
          if git log --format=%B origin/main..HEAD | grep -q "Co-Authored-By"; then
            echo "AI attribution found"
          else
            echo "Warning: no Co-Authored-By trailer found"
          fi

      - name: Label check
        run: |
          # Add your own label enforcement if using GitHub Actions
          echo "Ensure PR is labeled ai-generated if AI-assisted"
```

Also add language-specific lint, test, type-check, and security-scan jobs.

## Step 6: Run Your First Feature Through the Workflow

Use the example in `QUICKSTART.md` (Step 4): add a user invitation feature.

Key commands:

```bash
# View current task
cat team-memory/current-task.md

# View active risks
cat team-memory/risks.md

# View decision log
cat team-memory/decision-log.md

# Find AI-assisted commits
git log --grep="Co-Authored-By"
```

## Step 7: Maintain the Stack

- Review all governance docs every 2 weeks.
- Update `VALIDATION.md` when claims or stats change.
- Run an audit using `AUDIT.md` monthly or after any incident.
- When adopting platform-specific rules, keep them in sync with the markdown source of truth.

## Common Issues

| Issue | Fix |
|---|---|
| Agent ignores rules | Load `AGENTS.md` explicitly as system prompt. |
| Cross-references broken | Keep all `.md` files at the same relative level. |
| PRs too large | Enforce diff-size gate; break into stacked branches. |
| No AI attribution | Add `Co-Authored-By` to commit message body. |
| Active memory churn | Use template files in `team-memory/` and active copies if needed. |

## Tags and Releases

Tag stable versions of the governance stack:

```bash
git tag -a v1.0.0 -m "AI agent governance stack v1.0.0"
git push origin v1.0.0
```

Adopting projects can reference the tag in their subtree or copy operation.
