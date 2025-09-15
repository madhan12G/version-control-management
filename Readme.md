# 🔧 Setup
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --list

# 📁 Initialize or Clone
git init
git clone <repo_url>

# 📄 Stage & Commit
git status
git add <file>         # Stage specific file
git add .              # Stage all changes
git commit -m "Your message"
git commit -am "Quick commit for tracked files"

# 🌿 Branching
git branch             # List branches
git checkout -b new-feature
git checkout main
git merge new-feature
git branch -d old-feature

# 🌐 Remote
git remote add origin <url>
git push -u origin main
git pull origin main
git fetch

# 🧹 Undo & Reset
git reset <file>
git restore <file>
git reset --hard HEAD
git revert <commit>

# 📜 Logs & History
git log
git diff
git show <commit>

# 🏷️ Tags
git tag v1.0
git push origin v1.0

# 🧠 Advanced
git stash
git rebase <branch>
git cherry-pick <commit>
