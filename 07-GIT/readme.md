# Git Notes

A quick reference for common Git commands and workflows.

## Table of Contents

- [Initial Setup](#initial-setup)
- [Everyday Commands](#everyday-commands)
- [Working with Remote Repositories](#working-with-remote-repositories)
- [Branches and Merging](#branches-and-merging)
- [Preparing a Branch for a Pull Request](#preparing-a-branch-for-a-pull-request)
- [Inspecting and Cleaning Up](#inspecting-and-cleaning-up)
- [Cloning a Single Branch](#cloning-a-single-branch)
- [Troubleshooting](#troubleshooting)
- [Connecting with SSH](#connecting-with-ssh)

## Initial Setup

Set your name and email, choose the default branch name for new repositories, and review your configuration:

```bash
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
git config --global init.defaultBranch main
git config --list
```

## Everyday Commands

Check the working tree, stage changes, commit them, and review the commit history:

```bash
git status
git add .
git status
git commit -m "My Git knowledge base"
git log
git log --oneline
```

Get help for Git or clone a repository:

```bash
git help
git clone <repo-url>
```

## Working with Remote Repositories

Connect a local repository to a remote and exchange changes:

```bash
git remote add origin <repo-url>
git push -u origin master
git pull
git pull --rebase
```

Use `git pull --rebase` when collaborating on a branch that has new remote commits. Rebasing places your local commits on top of those changes and avoids an extra merge commit.

## Branches and Merging

Create and switch to a branch, then publish it to the remote:

```bash
git checkout -b Testing
git push -u origin <branch-name>
```

Switch branches and merge another branch into the current branch:

```bash
git checkout master
git merge <branch-name>
```

List branches, including remote branches, and see which branches have been merged into the current branch:

```bash
git branch -a
git branch --merged
```

Delete a local branch or a remote branch:

```bash
git branch -d featureBranch
git push origin --delete <branch-name>
```

## Preparing a Branch for a Pull Request

Update your branch with the latest `master` branch, then check the commit order:

```bash
git checkout master
git pull origin master
git checkout <my-branch>
git rebase master
git log --oneline
```

Interactively rebase the last 14 commits:

```bash
git rebase -i HEAD~14
```

Push the rebased branch:

```bash
git push -f origin <my-branch>
```

> **Caution:** Rebasing rewrites commit history, and force-pushing can overwrite remote changes. Coordinate with anyone else using the branch before doing this.

## Inspecting and Cleaning Up

Review changes and undo staging when needed:

```bash
git diff
git diff HEAD
git diff --cached
git reset
git reset HEAD
git revert <commit>
```

Find branch history and remove untracked files:

```bash
git reflog --date=local <branch_name>
git clean -d -f
```

> **Caution:** `git clean -d -f` permanently removes untracked files and directories. Check what would be removed with `git clean -d -n` first.

Other useful shell commands:

```bash
ls -la
touch .gitignore
```

To remove Git metadata from a repository while keeping its working files:

```bash
rm -rf .git
```

> **Caution:** This removes the repository's local Git history and configuration. It does not delete the working files.

## Cloning a Single Branch

Clone a repository and check out a specific branch:

```bash
git clone -b <branch> <remote-repo-url>
```

Clone only that branch:

```bash
git clone -b <branch-name> --single-branch <remote-repo-url>
```

Example:

```bash
git clone -b story/UK_UAE_Case_Country --single-branch https://gitlab.dell.com/dfs/relationshipsales/dfs-sfdc/sfdc.git
```

To fetch another remote branch after cloning with `--single-branch`:

```bash
git remote set-branches --add origin <branch-name>
git fetch origin
git checkout --track origin/<branch-name>
```

Alternatively, create a local branch that tracks an existing remote branch:

```bash
git checkout -b <new-branch> origin/<new-branch>
```

## Troubleshooting

View remote repository details, switch branches, and pull from `master`:

```bash
git remote -v
git checkout master
git pull origin master
git push origin master
```

Fix common configuration issues:

```bash
git config --global http.sslBackend schannel
git config --global core.longpaths true
```

## Connecting with SSH

1. Generate an SSH key pair:

   ```bash
   ssh-keygen -t rsa -b 4096 -C "vasu.seelamneni@gmail.com"
   ```

   Press Enter to accept the default file location and passphrase, or choose your own.

2. Start the SSH agent and add your private key:

   ```bash
   eval "$(ssh-agent -s)"
   ssh-add ~/.ssh/id_rsa
   ```

   Replace `id_rsa` if you saved the key under a different name.

3. Display and copy the public key:

   ```bash
   cat ~/.ssh/id_rsa.pub
   ```

4. Add the public key to the SSH key settings for your Git hosting account.

5. Test the connection to GitHub:

   ```bash
   ssh -T git@github.com
   ```

   A successful connection displays a confirmation message.
