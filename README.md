# Esperia AI Plugins Marketplace

Esperia Quantum's shared plugins for [Claude Code](https://code.claude.com/docs). A **plugin** is a bundle of **skills**. A skill is a set of written instructions Claude follows for one specific task, such as drafting a pull request description. Install a plugin once and its skills are ready in every project on your computer.

- Marketplace name: **`esperia`**
- GitHub repository: **`Esperia-Quantum/ai-plugins-marketplace`** (private)

---

## Quick start (5 minutes)

**Before you begin**, make sure you have:

- [ ] A Claude account that includes Claude Code
- [ ] A GitHub account that's a member of the **Esperia-Quantum** organization
- [ ] **Read** access to this repository (if you can open it on GitHub, you have it)

If any box is unchecked, ask a GitHub org owner, then see [Step 0](#step-0-accounts-and-permissions-you-need).

**1. Install the tools** (macOS shown, see [Step 1](#step-1-install-the-tools) for others)

```bash
brew install git gh
```

Install Claude Code from https://code.claude.com/docs/en/setup, then run `claude` once to sign in.

**2. Save your GitHub login** so Claude Code can download the private repo

```bash
gh auth login        # choose GitHub.com, HTTPS, Yes, web browser
gh auth setup-git
```

**3. Add the marketplace and install your team's plugin** (inside Claude Code)

```
/plugin marketplace add Esperia-Quantum/ai-plugins-marketplace
/plugin install esperia-skills@esperia
/reload-plugins
```

UI/UX team: use `esperia-skills2@esperia` once its skills are ready.

**4. Use it.** In any project folder, start `claude` and ask:

- "Write a PR description for this branch"
- "Give me a quick summary of this project"

**5. Stay up to date.** Type `/plugin`, open **Marketplaces**, select **esperia**, and turn on **auto-update**.

Something went wrong? See [Troubleshooting](#troubleshooting). Want the full explanation? Read the detailed guide below.

---

# Detailed guide

## Contents

- [Quick start](#quick-start-5-minutes)
- [What's inside](#whats-inside)
- [Step 0: Accounts and permissions you need](#step-0-accounts-and-permissions-you-need)
- [Step 1: Install the tools](#step-1-install-the-tools)
- [Step 2: Let your computer reach the private GitHub repo](#step-2-let-your-computer-reach-the-private-github-repo)
- [Step 3: Add the Esperia marketplace](#step-3-add-the-esperia-marketplace)
- [Step 4: Install your team's plugin](#step-4-install-your-teams-plugin)
- [Step 5: Use the skills](#step-5-use-the-skills)
- [Step 6: Get updates](#step-6-get-updates)
- [Optional: Set up a repository for the whole team](#optional-set-up-a-repository-for-the-whole-team)
- [Contribute: add or change a skill](#contribute-add-or-change-a-skill)
- [Troubleshooting](#troubleshooting)
- [For admins: granting access](#for-admins-granting-access)

---

## What's inside

| Plugin | Team | Skills | Status | Install command |
|---|---|---|---|---|
| `esperia-skills` | Development | `pr-description`, `project-summary` | Ready | `/plugin install esperia-skills@esperia` |
| `esperia-skills2` | UI/UX | Placeholders only | In progress | `/plugin install esperia-skills2@esperia` |

Run the install command inside Claude Code after [adding the marketplace](#step-3-add-the-esperia-marketplace), then run `/reload-plugins`.

**`esperia-skills` (Development team)**

- **`pr-description`** compares your current branch with `main` and drafts a pull request title (under 72 characters) with **What**, **Why**, **How** and **Testing** sections. It only shows you the draft. It never creates or edits a PR unless you ask.
- **`project-summary`** reads the current project and writes a quick summary with **Goal**, **Why**, **Users** and **Tech Stack** sections.

**`esperia-skills2` (UI/UX team)**

This plugin is still being written. Its skills are empty for now, so installing it doesn't add anything useful yet.

---

## Step 0: Accounts and permissions you need

Check every item below before you start. Most setup problems come from a missing item here.

| # | What you need | Who gives it to you | How to check |
|---|---|---|---|
| 1 | A **Claude account that includes Claude Code**, such as a Pro, Max, Team or Enterprise plan, or a Claude Console (API) account | Your manager or IT, if Esperia provides the seat | You can sign in when you run `claude` |
| 2 | A **GitHub account** | You create it at [github.com](https://github.com/signup) | You can sign in to github.com |
| 3 | **Membership in the `Esperia-Quantum` GitHub organization** | A GitHub org owner (see [For admins](#for-admins-granting-access)) | `Esperia-Quantum` shows under **Your organizations** on GitHub |
| 4 | **Read access** to the `ai-plugins-marketplace` repository | A GitHub org owner or repo admin | You can open https://github.com/Esperia-Quantum/ai-plugins-marketplace in your browser |
| 5 | **Write access** to the repository *(only if you will add or edit skills)* | A repo admin | You see the **Code** button and can push a branch |
| 6 | Permission to **install software** on your computer (Git, Claude Code, GitHub CLI) | IT, if your laptop is managed | You can run an installer or Homebrew |

**What each GitHub role allows**

| Role on the repo | Can install and use plugins | Can propose changes (branch and PR) | Can merge to `main` | Can manage access |
|---|---|---|---|---|
| Read | Yes | No (fork only, if forking is allowed) | No | No |
| Write | Yes | Yes | Only if branch rules allow it | No |
| Maintain or Admin | Yes | Yes | Yes | Admin only |

> **Everyone who uses the plugins needs at least Read access.** Claude Code downloads the marketplace with *your own* git credentials, so if you can't open the repo on GitHub, Claude Code can't either.

---

## Step 1: Install the tools

You need three tools: **Git**, **Claude Code** and the **GitHub CLI** (`gh`).

**macOS** (with [Homebrew](https://brew.sh)):

```bash
brew install git gh
```

**Windows**: install [Git for Windows](https://git-scm.com/download/win) and the [GitHub CLI](https://cli.github.com).

**Linux**: install `git` with your package manager, and `gh` from https://cli.github.com.

Then install Claude Code by following the official guide: https://code.claude.com/docs/en/setup

Check that all three work:

```bash
git --version
gh --version
claude --version
```

If Claude Code is already installed, update it to the latest version with `claude update`.

Finally, run `claude` once and sign in with your Claude account (Step 0, item 1).

---

## Step 2: Let your computer reach the private GitHub repo

The repository is private. Claude Code downloads it with the git login **already saved on your computer**, and it never shows a password prompt. If no login is saved, the download fails. Set one up once with the GitHub CLI:

```bash
gh auth login
```

Pick these answers when asked:

1. **Where do you use GitHub?** `GitHub.com`
2. **Preferred protocol?** `HTTPS`
3. **Authenticate Git with your GitHub credentials?** `Yes`
4. **How would you like to authenticate?** `Login with a web browser`, then follow the steps in your browser.

Then connect it to git:

```bash
gh auth setup-git
```

**Test it.** This command should print a commit ID and no error:

```bash
git ls-remote https://github.com/Esperia-Quantum/ai-plugins-marketplace.git HEAD
```

If you see `Repository not found` or `403`, you don't have Read access yet. Go back to Step 0.

> **Using SSH keys instead?** That works too, as long as your key is loaded in `ssh-agent` (no passphrase prompt) and `github.com` is in your `known_hosts`. If you have an SSH key that *isn't* allowed on the Esperia repo, Claude Code may try it first and fail. Force HTTPS by adding `export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1` to your `~/.zshrc` or `~/.bashrc`.

---

## Step 3: Add the Esperia marketplace

Open a terminal, start Claude Code with `claude`, and type:

```
/plugin marketplace add Esperia-Quantum/ai-plugins-marketplace
```

You only do this once per computer. To check that it worked, type `/plugin` and open the **Marketplaces** tab. You should see **esperia** listed.

---

## Step 4: Install your team's plugin

Development team:

```
/plugin install esperia-skills@esperia
```

UI/UX team (once its skills are ready):

```
/plugin install esperia-skills2@esperia
```

If Claude Code asks you to pick a scope, choose **Install for you (user scope)**. That makes the plugin available in all your projects.

If Claude Code says `Run /reload-plugins to apply`, run `/reload-plugins`.

**Check it worked.** Type `/` in Claude Code. You should see `/esperia-skills:pr-description` and `/esperia-skills:project-summary` in the list.

---

## Step 5: Use the skills

You don't need to remember any commands. Ask in plain words, and Claude picks the right skill:

| Say this | Skill used |
|---|---|
| "Write a PR description for this branch" | `pr-description` |
| "Give me a quick summary of this project" | `project-summary` |

You can also run a skill directly:

```
/esperia-skills:pr-description
/esperia-skills:project-summary
```

**Tips**

- Start Claude Code **inside the project folder** you want to work on (`cd my-project && claude`). The skills read the project you're in.
- `pr-description` needs a git repository with a `main` branch to compare against.
- Claude may ask your permission before it runs commands like `git diff`. That's normal. Approve it to let the skill read your changes.

---

## Step 6: Get updates

When someone changes a skill, you don't get the change until you update.

**Update now:** type `/plugin`, open the **Marketplaces** tab, select **esperia**, and choose **Update marketplace**. This refreshes the list and updates the plugins you installed from it.

**Update automatically (recommended):** type `/plugin`, open the **Marketplaces** tab, select **esperia**, and turn **auto-update** on. Claude Code then checks for changes each time it starts. Auto-update only works if your saved GitHub login from Step 2 is in place.

When you see `Plugin updated ... Run /reload-plugins to apply`, run `/reload-plugins`.

---

## Optional: Set up a repository for the whole team

If you want everyone who works in a certain project repository to get the Esperia marketplace automatically, a person with Write access to *that project* runs this once, from the project folder, in a normal terminal:

```bash
claude plugin marketplace add Esperia-Quantum/ai-plugins-marketplace --scope project
claude plugin install esperia-skills@esperia --scope project
```

Commit the `.claude/settings.json` file this creates. Teammates who open the project in Claude Code and trust the folder get the marketplace registered. Each teammate still needs Steps 0 to 2 done on their own computer, and runs this once per clone:

```bash
claude plugin install esperia-skills@esperia --scope project
```

---

## Contribute: add or change a skill

You need **Write access** to this repository (Step 0, item 5).

### 1. Get the code

```bash
gh repo clone Esperia-Quantum/ai-plugins-marketplace
cd ai-plugins-marketplace
git checkout -b add-my-skill
```

### 2. Add a skill

Create a folder named after the skill inside your team's plugin. For example, a dev-team skill called `release-notes`:

```
plugins/esperia-skills/skills/release-notes/SKILL.md
```

Put this in `SKILL.md`:

```markdown
---
name: release-notes
description: Draft release notes from recent commits. Use when the user asks for release notes or a changelog.
---

# Release notes

1. Look at the commits since the last tag.
2. Group them into Features, Fixes and Other.
3. Show the draft to the user.
```

Rules for a good skill:

- **`name`** must match the folder name, in lowercase with hyphens.
- **`description`** is how Claude decides when to use the skill. Say *what it does* **and** *when to use it*.
- Keep the steps short, numbered and specific.
- Say clearly what the skill must **not** do (for example "Do not push").

### 3. Test it on your computer

Load your local copy for one session, without installing it:

```bash
claude --plugin-dir ./plugins/esperia-skills
```

Try the skill. Then check the whole marketplace for mistakes:

```bash
claude plugin validate .
```

### 4. Open a pull request

```bash
git add .
git commit -m "Add release-notes skill"
git push -u origin add-my-skill
gh pr create --fill
```

Once it's merged into `main`, teammates get it at their next update (Step 6).

### Add a new plugin (for a new team)

1. Create `plugins/<plugin-name>/.claude-plugin/plugin.json`:

   ```json
   {
     "name": "<plugin-name>",
     "description": "One line on what the plugin is for",
     "author": { "name": "Your Name" }
   }
   ```

2. Put its skills in `plugins/<plugin-name>/skills/<skill-name>/SKILL.md`.
3. Add it to the `plugins` list in `.claude-plugin/marketplace.json`, with the same name and description:

   ```json
   {
     "name": "<plugin-name>",
     "source": "./plugins/<plugin-name>",
     "description": "One line on what the plugin is for"
   }
   ```

### Rules for maintainers

- **Don't rename a plugin's `name`** once people have installed it. That breaks their install. To change the label people see, add `"displayName"` to `plugin.json` instead.
- **Don't add a `version` field** unless you plan to bump it on every change. Without one, people get every new commit when they update. With one, they only get changes when the number changes.
- **Never put passwords, tokens or API keys** in any file here.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| `Repository not found`, `403`, or authentication failed when adding the marketplace | You don't have Read access yet, or no GitHub login is saved. Redo Step 0 (items 3 and 4) and Step 2. |
| The add command hangs or fails with an SSH error | Set `export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1`, restart the terminal, and try again. |
| `/plugin` says it isn't available | You're in a non-interactive run. Start a normal session with `claude`. |
| Skills don't appear after installing | Run `/reload-plugins`. Then type `/plugin` and check the **Errors** tab. |
| Old version of a skill | Update (Step 6). |
| Auto-update doesn't pick up changes | Your saved GitHub login may have expired. Run `gh auth login` and `gh auth setup-git` again. |

Official docs:

- [Install and manage plugins](https://code.claude.com/docs/en/plugins/install)
- [Host and maintain a marketplace](https://code.claude.com/docs/en/plugins/host-marketplace)

---

## For admins: granting access

To onboard someone, a GitHub **organization owner** or **repository admin** does this:

1. Invite them to the `Esperia-Quantum` organization: **GitHub > Esperia-Quantum > People > Invite member**.
2. Give them access to this repository: **Repository > Settings > Collaborators and teams**.
   - Users: **Read**
   - Contributors: **Write**
   - Maintainers: **Maintain** or **Admin**
3. *(Recommended)* Create GitHub teams such as `dev-team` and `uiux-team`, give each team the right role on this repo, and add people to the team instead of one by one.
4. *(Recommended)* Protect `main` under **Settings > Branches** so changes need a reviewed pull request.

**On a Claude Team or Enterprise plan**, an admin can also distribute this marketplace to everyone from **claude.ai Organization settings > Marketplaces**, or require it on all machines through managed settings. Then people don't need their own GitHub access. See [Manage plugins for your organization](https://code.claude.com/docs/en/plugins/org).

---

## Repository layout

```
ai-plugins-marketplace/
├── .claude-plugin/
│   └── marketplace.json          # The catalog: lists every plugin
├── plugins/
│   ├── esperia-skills/           # Development team plugin
│   │   ├── .claude-plugin/plugin.json
│   │   └── skills/
│   │       ├── pr-description/SKILL.md
│   │       └── project-summary/SKILL.md
│   └── plugin2/                  # esperia-skills2, UI/UX team plugin (in progress)
│       ├── .claude-plugin/plugin.json
│       └── skills/
└── README.md
```

## Owners

- `esperia-skills` (Development): Periapandi Jeyaram
- `esperia-skills2` (UI/UX): Ranjith Rajarethinam
