# RevoU AI Context Starter

A fictional personal-assistant project for practicing reusable context and cross-device Git sync. No real client data or credentials are included.

## Files
- AGENTS.md: instructions for an AI agent working in this folder.
- CONTEXT.md: project goal, audience, style and approved facts.
- HANDOFF.md: current status, decisions and next task.
- .gitignore: local-only files and common secret patterns to exclude.

## Setup a private GitHub repository manually
1. Install Git and GitHub CLI: https://git-scm.com/downloads and https://cli.github.com/.
2. Sign in at https://github.com/new. Name your repository `revou-ai-context`, choose Private, and leave README, .gitignore and license unselected because the starter already contains local files.
3. Download and extract the starter ZIP, open a terminal in the extracted `revou-ai-context` folder, then verify the files.
4. Authenticate on this device. Select GitHub.com, HTTPS, authenticate Git, and complete browser login yourself.

```sh
git --version
gh --version
gh auth login
gh auth status
gh auth setup-git
```

5. Configure your Git identity (replace the example values with your own; use your GitHub noreply address if preferred).

```sh
git config --global user.name "Your Name"
git config --global user.email "YOUR_EMAIL"
```

6. Initialize and review. Replace YOUR_USERNAME with your GitHub username.

```sh
git init -b main
git add README.md AGENTS.md CONTEXT.md HANDOFF.md .gitignore
git diff --cached
git commit -m "Add starter project context"
git remote add origin https://github.com/YOUR_USERNAME/revou-ai-context.git
git remote -v
git push -u origin main
```

Review every staged file before you commit, and verify the files are visible in your private repository after pushing.

## Connect an AI agent on device A
Use a desktop/terminal agent that can read and edit local files and execute Git commands, such as Codex or Hermes. Give it access only to the project folder; grant terminal/network permissions if needed for Git. Authenticate Git yourself; never give the agent your password or token in chat. The AI model login is separate from GitHub login.

Open the local repository as the agent's project/workspace (or start the agent from the repository folder). Prompt:

> Read AGENTS.md, CONTEXT.md, and HANDOFF.md. Summarize the project, then draft the short announcement requested in HANDOFF.md. Update HANDOFF.md with the completed work and the next task. Show me the diff; wait for my approval before committing or pushing.

After review, ask the agent to commit and push, or run the commands yourself:

```sh
git status
git diff
git add HANDOFF.md
git diff --cached
git commit -m "Update project handoff"
git push
```

## Continue on device B
Install Git, GitHub CLI and a compatible agent. Repeat the authentication and identity setup on this device. From a parent directory:

```sh
git clone https://github.com/YOUR_USERNAME/revou-ai-context.git
cd revou-ai-context
git status
git log -1 --oneline
```

Open the cloned folder in the agent. Prompt:

> Read AGENTS.md, CONTEXT.md and HANDOFF.md. Tell me the latest decision and continue the next task. Show me the changes before committing or pushing.

## Daily sync
- Before working: check `git status`. If clean, run `git pull --ff-only`.
- When done: update HANDOFF.md, inspect `git diff`, stage only intended changes, inspect `git diff --cached`, commit, and push after approval.
- If the pull fails or branches diverge, stop and inspect changes. Do not force push or discard work.

GitHub syncs committed files, not AI chat history, accounts, model access or local credentials. Avoid confidential data unless explicitly permitted. A private repository is not a password vault. .gitignore does not remove secrets already committed.

Official references:
- https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github
- https://docs.github.com/en/github-cli/github-cli/quickstart
- https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository
