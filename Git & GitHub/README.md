# 📚 Git & GitHub Complete Guide

> **Master Version Control Like a Pro** | Professional notes for developers, students, and teams

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com)
[![Git](https://img.shields.io/badge/GIT-E44C30?style=for-the-badge&logo=git&logoColor=white)](https://git-scm.com/)
[![Learning](https://img.shields.io/badge/Interactive_Learning-4285F4?style=for-the-badge&logo=google&logoColor=white)](https://learngitbranching.js.org/)

---

## 🎯 What's Inside?

This repository contains **comprehensive Git & GitHub notes** designed for:
- 💼 **Professionals** looking to master version control
- 🎓 **Students** learning collaborative development
- 👥 **Teams** wanting to streamline their workflow
- 🚀 **Beginners** starting their coding journey

---

## 🎮 Learn Git by Playing!

**Want to learn Git while having fun?** Check out this amazing interactive tutorial:

### 🕹️ [Learn Git Branching - Interactive Game](https://learngitbranching.js.org/)

This gamified learning platform makes Git concepts intuitive and fun! You'll:
- ✅ Visualize Git commands in real-time
- ✅ Master branching and merging through challenges
- ✅ Learn by doing, not just reading
- ✅ Progress from basics to advanced techniques

**Perfect for visual learners and hands-on practice!**

---

## 📖 Complete Git Command Reference

### 🚀 Getting Started

#### Initialize & Clone
```bash
# Initialize a new Git repository
git init

# Clone an existing repository
git clone <repository-url>

# Clone with custom directory name
git clone <repository-url> <directory-name>
```

#### Configuration
```bash
# Set your name (globally)
git config --global user.name "Your Name"

# Set your email (globally)
git config --global user.email "your.email@example.com"

# Enable colorful output
git config --global color.ui auto

# View all configurations
git config --list

# Set local repository config (project-specific)
git config user.name "Project Name"
```

---

### 📝 Basic Workflow

#### Checking Status
```bash
# Check working directory status
git status

# Short status format
git status -s
```

#### Staging Files
```bash
# Add specific file to staging
git add <filename>

# Add all changes to staging
git add .

# Interactively choose what to stage
git add -p

# Add all files with specific extension
git add *.js
```

#### Committing Changes
```bash
# Commit staged changes
git commit -m "Your descriptive message"

# Stage and commit in one command
git commit -am "Message for tracked files"

# Open editor for detailed commit message
git commit

# Amend the last commit (change message or add files)
git commit --amend
```

#### Removing & Moving Files
```bash
# Remove file from Git and filesystem
git rm <filename>

# Remove from Git but keep in filesystem
git rm --cached <filename>

# Move/rename file
git mv <old-name> <new-name>
```

---

### 🌿 Branching & Merging

#### Branch Operations
```bash
# List all branches (* shows current branch)
git branch

# List branches sorted by last commit
git branch --sort=-committerdate

# Create new branch
git branch <branch-name>

# Create and switch to new branch
git checkout -b <branch-name>
# OR (newer syntax)
git switch -c <branch-name>

# Switch to existing branch
git checkout <branch-name>
# OR
git switch <branch-name>

# Delete branch (safe - prevents deleting unmerged)
git branch -d <branch-name>

# Force delete branch
git branch -D <branch-name>

# Rename current branch
git branch -m <new-name>
```

#### Merging
```bash
# Merge branch into current branch
git merge <branch-name>

# Merge with squash (combine all commits into one)
git merge --squash <branch-name>

# Abort merge in case of conflicts
git merge --abort
```

---

### 🔍 Viewing History

#### Log Commands
```bash
# View commit history
git log

# One-line compact log
git log --oneline

# Show graph of branches
git log --graph

# View specific branch history
git log <branch-name>

# Show graph comparing two branches
git log --graph <branch-a> <branch-b>

# View commits that changed specific file
git log <filename>

# Follow file through renames
git log --follow <filename>

# Show commits on branchA not in branchB
git log branchB..branchA

# Search for commits containing specific text
git log -S "search-term"
```

#### Viewing Changes
```bash
# Show unstaged changes
git diff

# Show staged changes (ready to commit)
git diff --staged

# Show all changes (staged + unstaged)
git diff HEAD

# Compare two commits
git diff <commit-id-1> <commit-id-2>

# Show diff for specific file
git diff <commit-id> <filename>

# Show summary statistics
git diff --stat

# Show specific commit details
git show <commit-id>

# Show merge commit diff
git show --remerge-diff <merge-commit-id>
```

#### Code Archaeology
```bash
# Show who last modified each line
git blame <filename>

# Find commits that added/removed specific text
git log -S "text-to-find"
```

---

### ↩️ Undoing Changes

#### Unstaging & Resetting
```bash
# Unstage specific file (keep changes)
git reset <filename>

# Unstage everything
git reset HEAD

# Undo last commit (keep changes in working directory)
git reset HEAD^

# Reset to specific commit (keep changes)
git reset <commit-id>

# Hard reset - DESTROYS changes permanently
git reset --hard <commit-id>
```

#### Restoring Files
```bash
# Discard unstaged changes in specific file
git checkout <filename>

# Restore file from specific commit
git checkout <commit-id> <filename>
# OR (newer syntax)
git restore <filename> --source <commit-id>

# Discard all unstaged changes
git checkout HEAD <filename>

# Discard ALL changes (staged + unstaged)
git reset --hard
```

#### Stashing (Temporary Storage)
```bash
# Save current changes temporarily
git stash

# List all stashes
git stash list

# Apply most recent stash
git stash pop

# Apply without removing from stash list
git stash apply

# Remove most recent stash
git stash drop

# Clear all stashes
git stash clear

# Stash with descriptive message
git stash save "WIP: feature description"
```

---

### 🌐 Remote Repositories

#### Remote Management
```bash
# Add remote repository
git remote add <name> <url>

# List remote repositories
git remote -v

# Remove remote
git remote remove <name>

# Rename remote
git remote rename <old-name> <new-name>
```

#### Fetching & Pulling
```bash
# Fetch changes from remote (don't merge)
git fetch <remote-name>

# Fetch all remotes
git fetch --all

# Fetch specific branch
git fetch <remote-name> <branch-name>

# Pull changes and merge into current branch
git pull

# Pull with rebase instead of merge
git pull --rebase

# Pull from specific remote and branch
git pull <remote-name> <branch-name>
```

#### Pushing
```bash
# Push current branch to remote
git push

# Push specific branch to remote
git push <remote-name> <branch-name>

# Push new branch and set upstream
git push -u <remote-name> <branch-name>

# Force push (use with caution!)
git push --force-with-lease

# Push all tags
git push --tags

# Delete remote branch
git push <remote-name> --delete <branch-name>
```

---

### 🔧 Advanced Operations

#### Rebasing
```bash
# Rebase current branch onto another
git rebase <branch-name>

# Interactive rebase (last 5 commits)
git rebase -i HEAD~5

# Continue rebase after resolving conflicts
git rebase --continue

# Abort rebase
git rebase --abort

# Skip current commit during rebase
git rebase --skip
```

#### Cherry-picking
```bash
# Apply specific commit to current branch
git cherry-pick <commit-id>

# Cherry-pick without committing
git cherry-pick -n <commit-id>
```

#### Reflog (Recovery)
```bash
# View reference log (useful for recovering lost commits)
git reflog

# View reflog for specific branch
git reflog <branch-name>

# Recover to specific state
git reset --hard <reflog-entry>
```

#### Cleaning
```bash
# Remove untracked files (dry run - shows what would be deleted)
git clean -n

# Remove untracked files
git clean -f

# Remove untracked files and directories
git clean -fd
```

---

### 🏷️ Tags

```bash
# List all tags
git tag

# Create lightweight tag
git tag <tag-name>

# Create annotated tag with message
git tag -a <tag-name> -m "Tag message"

# Tag specific commit
git tag <tag-name> <commit-id>

# Delete tag
git tag -d <tag-name>

# Push tags to remote
git push --tags

# Delete remote tag
git push <remote-name> --delete <tag-name>
```

---

### 🙈 .gitignore Patterns

Create a `.gitignore` file in your repository root to exclude files:

```gitignore
# Log files
logs/
*.log

# Dependencies
node_modules/
vendor/

# Environment files
.env
.env.local

# Build outputs
dist/
build/
*.min.js

# IDE files
.vscode/
.idea/
*.swp

# OS files
.DS_Store
Thumbs.db

# Temporary files
*.tmp
*.temp
*.notes

# Pattern matching
pattern*/
**/temp/
```

**Global gitignore:**
```bash
git config --global core.excludesfile ~/.gitignore_global
```

---

### 🔗 Useful Git Aliases

Add shortcuts to your Git config:

```bash
# Create aliases
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.cm commit
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual 'log --graph --oneline --all'
```

---

## 📺 Video Tutorials

### 🇬🇧 English Tutorials

#### Beginner Level
1. **[Git & GitHub Tutorial for Beginners](https://www.youtube.com/watch?v=RGOj5yH7evk)** - freeCodeCamp.org
   - Duration: ~1 hour
   - Perfect introduction to Git basics
   
2. **[Git and GitHub for Beginners - Crash Course](https://www.youtube.com/watch?v=SWYqp7iY_Tc)** - Traversy Media
   - Duration: 33 minutes
   - Quick crash course covering essentials

3. **[Git Tutorial for Beginners: Learn Git in 1 Hour](https://www.youtube.com/watch?v=8JJ101D3knE)** - Programming with Mosh
   - Duration: 1 hour
   - Comprehensive beginner guide

#### Intermediate to Advanced
4. **[Advanced Git Tutorial](https://www.youtube.com/watch?v=Uszj_k0DGsg)** - freeCodeCamp.org
   - Duration: 40 minutes
   - Covers advanced concepts like rebasing, cherry-picking

5. **[Git Branching Strategies](https://www.youtube.com/watch?v=aJnFGMclhU8)** - ArjanCodes
   - Duration: 15 minutes
   - Learn GitFlow and other branching strategies

### 🇮🇳 Hindi Tutorials (हिंदी ट्यूटोरियल)

#### शुरुआती स्तर (Beginner Level)
1. **[Git & GitHub Complete Course in Hindi](https://www.youtube.com/watch?v=RyJw7XyAz3s)** - CodeWithHarry
   - Duration: 1 hour 40 minutes
   - संपूर्ण Git और GitHub कोर्स
   
2. **[Git & GitHub Tutorial For Beginners In Hindi](https://www.youtube.com/watch?v=gwWKnnCMQ5c)** - Tech Gun
   - Duration: 25 minutes
   - आसान हिंदी में Git की शुरुआत

3. **[Complete Git and GitHub Tutorial](https://www.youtube.com/watch?v=Bvo73z0jqeg)** - WsCube Tech
   - Duration: 2 hours
   - विस्तृत हिंदी ट्यूटोरियल

#### मध्यम से उन्नत (Intermediate to Advanced)
4. **[Git Advanced Concepts in Hindi](https://www.youtube.com/watch?v=tGaBDlWZl_k)** - Apna College
   - Duration: 45 minutes
   - उन्नत Git अवधारणाएं

5. **[GitHub Actions & CI/CD in Hindi](https://www.youtube.com/watch?v=R8_veQiYBjI)** - CodeWithHarry
   - Duration: 30 minutes
   - GitHub Actions और DevOps

---

## 🎓 Learning Path

### Week 1: Fundamentals
- ✅ Install Git and set up configuration
- ✅ Learn basic commands: `init`, `add`, `commit`, `status`
- ✅ Understand staging area concept
- ✅ Practice with local repositories

### Week 2: Branching & Merging
- ✅ Create and switch branches
- ✅ Merge branches
- ✅ Resolve merge conflicts
- ✅ **Play through [Learn Git Branching](https://learngitbranching.js.org/) game**

### Week 3: Remote Repositories
- ✅ Create GitHub account
- ✅ Push local repo to GitHub
- ✅ Clone repositories
- ✅ Learn pull/fetch operations

### Week 4: Collaboration
- ✅ Fork repositories
- ✅ Create pull requests
- ✅ Code reviews
- ✅ Contribute to open source

### Week 5+: Advanced Concepts
- ✅ Rebasing
- ✅ Cherry-picking
- ✅ Git hooks
- ✅ GitHub Actions
- ✅ Advanced workflows (GitFlow, GitHub Flow)

---

## 💡 Best Practices

### Commit Messages
```
✅ GOOD:
- "Add user authentication feature"
- "Fix navbar responsive design bug"
- "Update README with installation steps"

❌ BAD:
- "changes"
- "fix"
- "update"
- "asdfgh"
```

### Commit Message Format
```
<type>: <subject>

<body (optional)>

<footer (optional)>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code formatting
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Example:**
```
feat: Add dark mode toggle

Implemented dark mode functionality with user preference persistence.
Added toggle button in navigation bar and CSS variables for theming.

Closes #123
```

### Branch Naming Conventions
```
feature/user-authentication
bugfix/navbar-responsive
hotfix/security-patch
release/v1.2.0
```

### Git Workflow Tips
1. **Commit often** - Small, focused commits are easier to review
2. **Pull before push** - Always sync with remote before pushing
3. **Use branches** - Never work directly on `main`/`master`
4. **Write meaningful messages** - Future you will thank present you
5. **Review before commit** - Use `git diff` to check changes
6. **Test before push** - Ensure code works before sharing

---

## 📚 Important Git Concepts

### The Three Trees
1. **Working Directory** - Your actual files
2. **Staging Area (Index)** - Prepared files for next commit
3. **Repository** - Committed history

### Git States
- **Modified** - Changed but not staged
- **Staged** - Marked for next commit
- **Committed** - Stored in repository

### Ways to Reference Commits
```bash
HEAD          # Current commit
HEAD^         # Parent of current commit
HEAD~3        # 3 commits before HEAD
main          # Branch name
v1.0          # Tag name
3e887ab       # Commit hash
origin/main   # Remote branch
```

---

## 🔥 Common Scenarios & Solutions

### Undo Last Commit (Keep Changes)
```bash
git reset HEAD~1
```

### Undo Last Commit (Discard Changes)
```bash
git reset --hard HEAD~1
```

### Recover Deleted Branch
```bash
git reflog
git checkout -b <branch-name> <commit-id>
```

### Fix Wrong Commit Message
```bash
git commit --amend -m "Corrected message"
```

### Move Commits to New Branch
```bash
git branch <new-branch-name>
git reset --hard HEAD~3  # Remove last 3 commits from current branch
git checkout <new-branch-name>
```

### Sync Fork with Original Repository
```bash
git remote add upstream <original-repo-url>
git fetch upstream
git checkout main
git merge upstream/main
git push origin main
```

---

## 🛠️ Essential Tools & Resources

### Git GUI Clients
- **GitKraken** - Beautiful, cross-platform Git client
- **Sourcetree** - Free Git client by Atlassian
- **GitHub Desktop** - Simple Git client by GitHub
- **Git Tower** - Professional Git client (paid)

### Online Playgrounds
- 🎮 **[Learn Git Branching](https://learngitbranching.js.org/)** - Interactive tutorial (HIGHLY RECOMMENDED!)
- 📖 **[GitHub Skills](https://skills.github.com/)** - Hands-on tutorials
- 🌐 **[Git Visualizer](https://git-school.github.io/visualizing-git/)** - Visualize Git commands

### Documentation
- 📘 [Official Git Documentation](https://git-scm.com/doc)
- 📗 [Pro Git Book](https://git-scm.com/book/en/v2) (Free)
- 📙 [GitHub Docs](https://docs.github.com/)
- 📕 [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)

### Cheat Sheets
- [GitHub Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)
- [Atlassian Git Cheat Sheet](https://www.atlassian.com/git/tutorials/atlassian-git-cheatsheet)

---

## 🤝 Contributing

This is an open resource! Contributions are welcome:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/amazing-addition`)
3. Commit your changes (`git commit -m 'Add amazing content'`)
4. Push to the branch (`git push origin feature/amazing-addition`)
5. Open a Pull Request

---

## 📞 Support & Community

### Get Help
- 💬 [Stack Overflow - Git Tag](https://stackoverflow.com/questions/tagged/git)
- 💭 [GitHub Community Forum](https://github.community/)
- 📧 Git Mailing List: git@vger.kernel.org

### Follow for Updates
- 🐙 [GitHub Blog](https://github.blog/)
- 🐦 [GitHub on Twitter](https://twitter.com/github)
- 📺 [GitHub YouTube](https://www.youtube.com/github)

---

## ⚖️ License

This educational resource is provided under the MIT License. Feel free to use, share, and modify for commercial or personal purposes.

---

## 🌟 Final Tips

1. **Practice Daily** - The best way to learn Git is by using it
2. **Don't Fear Mistakes** - Git is designed to help you recover from errors
3. **Use the Interactive Game** - [learngitbranching.js.org](https://learngitbranching.js.org/) makes learning fun!
4. **Join Communities** - Learn from experienced developers
5. **Contribute to Open Source** - Real-world practice is invaluable

---

<div align="center">

### ⭐ Star this repository if you found it helpful!

**Happy Coding! 🚀**

Made with ❤️ for the developer community

[🔝 Back to Top](#-git--github-complete-guide)

</div>