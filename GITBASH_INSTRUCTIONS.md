# Pushing This Project to GitHub (Git Bash)

Step-by-step, written for Git Bash on Windows. If you're on Mac/Linux terminal, the
commands are identical.

## 0. One-time setup (skip if already done)
```bash
git --version                     # confirm Git is installed
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
```

## 1. Create the repository on GitHub
1. Go to https://github.com and log in.
2. Click the **+** icon (top right) → **New repository**.
3. Name it something like `cybersecurity-capstone-project6-phishing`.
4. Consider making this one **Private** — it will contain details of a phishing
   simulation and possibly participant consent records (even anonymised, best to be
   cautious). Check with your lecturer if unsure.
5. **Do not** tick "Initialize with README" (you already have one).
6. Click **Create repository**. Keep the page open — you'll need the URL it shows you,
   something like:
   `https://github.com/your-username/cybersecurity-capstone-project6-phishing.git`

## 2. Open Git Bash in your project folder
- Extract this zip somewhere on your machine (e.g. `Documents/Project6-Phishing`).
- Right-click the `Project6-Phishing` folder → **Git Bash Here**.
  (If that option isn't in your right-click menu, open Git Bash normally and `cd` into
  the folder, e.g. `cd ~/Documents/Project6-Phishing`.)

## 3. Initialize git and make your first commit
```bash
git init
git add .
git commit -m "Initial commit: project structure and templates"
```

## 4. Connect to your GitHub repository
```bash
git branch -M main
git remote add origin https://github.com/your-username/cybersecurity-capstone-project6-phishing.git
```
Replace the URL with the one GitHub gave you in Step 1.

## 5. Push
```bash
git push -u origin main
```
- Git Bash will prompt for your GitHub username and password.
- **GitHub no longer accepts your account password here.** You need a **Personal Access
  Token (PAT)** instead:
  1. On GitHub: click your profile picture → **Settings** → **Developer settings** →
     **Personal access tokens** → **Tokens (classic)** → **Generate new token**.
  2. Give it a name, set an expiry, tick the **repo** scope.
  3. Click **Generate token** and **copy it immediately** (you won't see it again).
  4. When Git Bash asks for a password, paste the token instead.
- After the first push, Git Bash (or Windows Credential Manager) usually remembers it.

## 6. Ongoing workflow — commit as you progress
Every time you finish a phase (e.g. after consent collection, after the simulation
runs):
```bash
git add .
git commit -m "Add consent tracking and finalized scenario designs"
git push
```
Use short, clear commit messages — this also builds a visible history of your process,
useful if your lecturer asks for evidence of timeline.

## 7. Before committing — double-check for sensitive data
This project involves real people's responses. Before every `git add .`:
- Confirm participant names/emails are redacted or anonymised in anything going into
  the repo.
- Confirm no real captured credentials exist anywhere (there shouldn't be any if your
  landing page was configured correctly — but check).

## Common issues
| Problem | Fix |
|---|---|
| `fatal: not a git repository` | You're not inside the project folder — `cd` into it first |
| `remote origin already exists` | Run `git remote set-url origin <your-url>` instead of `git remote add` |
| Push rejected (`non-fast-forward`) | Someone/something changed the remote — run `git pull origin main --rebase` then push again |
| Token not accepted | Make sure you copied the full token and ticked the `repo` scope when creating it |
