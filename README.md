# 🛠️ Git Command Cheatsheet — Complete Edition (Beginner → Senior Engineer)

A comprehensive Git reference from basic usage to advanced workflows, debugging, releases, and repository optimization.

---

## 0️⃣ Basic Setup & Info
| Command | Description |
|---------|-------------|
| `git --version` | Show Git version |
| `git help <command>` | Show help for a command |
| `git config --list` | View all config settings |
| `git config --global user.name "Your Name"` | Set username |
| `git config --global user.email "you@example.com"` | Set email |
| `git config --global core.editor "vim"` | Set default editor |

---

## 1️⃣ Repository Basics
| Command | Description |
|---------|-------------|
| `git init` | Initialize a new repository |
| `git clone <url>` | Clone a repository |
| `git status` | Show working directory changes |
| `git add <file>` | Stage file |
| `git add .` | Stage all files |
| `git commit -m "message"` | Commit staged changes |
| `git diff` | Show unstaged changes |
| `git diff --staged` | Show staged changes |
| `git log` | Show commit history |
| `git log --oneline` | Show short commit history |

---

## 2️⃣ Branching & Workflow
| Command | Description |
|---------|-------------|
| `git branch` | List local branches |
| `git branch -a` | List local + remote branches |
| `git switch <branch>` | Switch to branch (modern) |
| `git switch -c <branch>` | Create & switch branch |
| `git checkout <branch>` | Legacy switch branch |
| `git fetch -p` | Prune deleted remote branches |
| `git merge --no-ff <branch>` | Merge preserving commit history |
| `git rebase <branch>` | Move commits on top of another branch |
| `git rebase -i HEAD~<n>` | Interactive rebase |
| `git cherry-pick <commit>` | Apply commit from another branch |
| `git worktree add ../<dir> <branch>` | Multiple branches in parallel |

---

## 3️⃣ Commit Management
| Command | Description |
|---------|-------------|
| `git commit --amend` | Edit last commit |
| `git commit --amend --no-edit` | Add to last commit without changing message |
| `git reset --soft HEAD~1` | Uncommit but keep changes staged |
| `git reset --mixed HEAD~1` | Uncommit & unstage changes |
| `git reset --hard HEAD~1` | Remove commit and changes |
| `git commit --fixup <commit>` | Create fixup commit for autosquash |
| `git rebase -i --autosquash` | Squash fixup commits automatically |

---

## 4️⃣ Collaboration & Remote
| Command | Description |
|---------|-------------|
| `git remote -v` | Show remotes |
| `git remote add origin <url>` | Add remote |
| `git pull` | Pull changes |
| `git pull --rebase` | Pull without merge commit |
| `git push -u origin <branch>` | Push branch & set upstream |
| `git push --force-with-lease` | Safe force push |
| `git push origin :<branch>` | Delete branch from remote |
| `git fetch --all --tags --prune` | Fetch everything & prune deleted refs |

---

## 5️⃣ Tagging & Releases
| Command | Description |
|---------|-------------|
| `git tag` | List tags |
| `git tag <tag>` | Create lightweight tag |
| `git tag -a <tag> -m "msg"` | Create annotated tag |
| `git show <tag>` | Show tag details |
| `git push origin <tag>` | Push tag |
| `git push origin --tags` | Push all tags |
| `git tag -d <tag>` | Delete local tag |
| `git push origin :refs/tags/<tag>` | Delete remote tag |

---

## 6️⃣ Debugging & History
| Command | Description |
|---------|-------------|
| `git log --oneline --graph --decorate --all` | Pretty commit graph |
| `git log -p <file>` | File change history |
| `git blame <file>` | See who changed each line |
| `git bisect start` | Start binary search for bad commit |
| `git bisect good <commit>` | Mark commit as good |
| `git bisect bad <commit>` | Mark commit as bad |
| `git show <commit>` | Show commit details |
| `git diff <commit1> <commit2>` | Compare commits |
| `git shortlog -sn` | Commits per author |

---

## 7️⃣ Undo & Recovery
| Command | Description |
|---------|-------------|
| `git restore <file>` | Discard local changes |
| `git restore --staged <file>` | Unstage file |
| `git reset --hard <commit>` | Reset branch to commit & discard changes |
| `git revert <commit>` | Create new commit undoing changes |
| `git reflog` | View branch history (including deleted commits) |
| `git branch <new> <commit>` | Create branch from commit |
| `git reset --keep <commit>` | Reset but keep uncommitted changes |

---

## 8️⃣ Stashing
| Command | Description |
|---------|-------------|
| `git stash` | Stash changes |
| `git stash push -m "msg"` | Stash with message |
| `git stash list` | List stashes |
| `git stash pop` | Apply & remove last stash |
| `git stash apply stash@{n}` | Apply specific stash |
| `git stash drop stash@{n}` | Delete stash |
| `git stash clear` | Remove all stashes |
| `git stash show -p stash@{n}` | Show stash diff |

---

## 9️⃣ Repo Maintenance & Optimization
| Command | Description |
|---------|-------------|
| `git gc --prune=now --aggressive` | Optimize repo |
| `git fsck --full` | Check repo integrity |
| `git count-objects -vH` | Show repo size breakdown |
| `git repack -a -d --depth=250 --window=250` | Deep repack |
| `git prune` | Remove unreachable objects |
| `git remote prune origin` | Remove stale branches |

---

## 🔟 Submodules & Monorepos
| Command | Description |
|---------|-------------|
| `git submodule add <url>` | Add submodule |
| `git submodule update --init --recursive` | Init & update submodules |
| `git submodule foreach git pull origin master` | Update all submodules |
| `git clone --recursive <url>` | Clone with submodules |

---

## 1️⃣1️⃣ Useful Aliases
Add to `~/.gitconfig`:
```ini
[alias]
    st = status -sb
    co = checkout
    sw = switch
    br = branch -vv
    lg = log --oneline --graph --decorate --all
    unstage = restore --staged
    amend = commit --amend --no-edit
    last = log -1 HEAD
    hist = log --pretty=format:'%h %ad | %s%d [%an]' --graph --date=short
