# APEX Team — Git Marketplace

Publish this folder to GitHub once, then install **apex-team** on any device — including your **phone**
(Claude app -> Code tab). Use the unzipped contents of `apex-team-marketplace.zip` (or this folder).

## 1. Create an empty GitHub repo
Make a new **empty public** repo named `apex-team-marketplace` at https://github.com/new
(don't add a README/license — these files already exist here).

## 2. Turn this folder into a repo and push
Open a terminal **inside this folder**, replace YOUR-USERNAME, and run:

    git init
    git add .
    git commit -m "apex-team marketplace v0.11.2"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/apex-team-marketplace.git
    git push -u origin main

(Prefer the GitHub CLI? After `git init && git add . && git commit -m "init"`, one line publishes it:
`gh repo create apex-team-marketplace --public --source=. --remote=origin --push`)

## 3. Install it (phone or any Claude Code)
Open the **Claude app -> Code tab** (Claude Code on mobile), then:

    /plugin marketplace add YOUR-USERNAME/apex-team-marketplace
    /plugin install apex-team@apex-team-marketplace

Start the team with: **Hey Jarvis ...**

## Updating later
After pushing changes to the repo, in Claude Code run:

    /plugin marketplace update apex-team-marketplace

## Optional: validate before pushing
    claude plugin validate .

## Good to know
- Plugin **skills** work in web chat, the Claude Desktop "Chat" tab, and Cowork.
- The **23 sub-agents** run in **Cowork** (and Claude Code) — the full Jarvis-dispatches-the-team experience.
- Adding the marketplace via **Git** (these steps) is required for the plugin's relative-path source to resolve.
