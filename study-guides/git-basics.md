# Beginner Git & GitHub Cheat Sheet

A quick, copy-paste reference of the essential Git commands students and first-time contributors need to fork a repository, make changes, and open a Pull Request (PR).

---

## 1. One-Time Setup (Run Once on Your Laptop)
Tell Git your name and email so your commits are linked to your GitHub profile:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

---

## 2. The 5-Step Pull Request Workflow

### Step 1: Fork & Clone
1. Click the **Fork** button on the top-right of the GitHub repository (e.g., `studentstips/StudentsTips`).
2. Copy your forked repository URL, then download it to your computer:

```bash
git clone https://github.com/YOUR-USERNAME/StudentsTips.git
cd StudentsTips
```

### Step 2: Create a New Branch
Never edit `main` directly—create a separate branch for your change:

```bash
git checkout -b add-my-update
```

### Step 3: Stage & Commit Your Changes
After editing a file (or adding a new one), check what changed, stage it, and save a snapshot:

```bash
git status
git add .
git commit -m "Add clear one-line summary of your change"
```

### Step 4: Push to Your GitHub Fork
Upload your new branch to your GitHub account:

```bash
git push origin add-my-update
```

### Step 5: Open a Pull Request
1. Visit your forked repo on GitHub.
2. Click the yellow **Compare & pull request** banner.
3. Describe what you changed (for example, `Closes #3`) and click **Create pull request**.

---

## 3. Useful Everyday Commands

| Command | What It Does |
| :--- | :--- |
| `git status` | Shows which files are modified, staged, or untracked |
| `git branch` | Lists all local branches and highlights your current branch |
| `git checkout main` | Switches back to the `main` branch |
| `git pull origin main` | Downloads the latest changes from GitHub |
| `git log --oneline` | Shows a compact list of recent commits |

---

## 4. Quick Glossary
* **Repository (Repo):** A project folder tracked by Git.
* **Fork:** Your own copy of someone else's GitHub repository.
* **Branch:** A safe workspace to make edits without breaking `main`.
* **Commit:** A saved checkpoint of your changes with a short message.
* **Pull Request (PR):** A request asking the repo owner to review and merge your changes.

---

> Ready to practice? Check the **Issues** tab in [StudentsTips](https://github.com/studentstips/StudentsTips) for tasks labeled `good first issue`!
