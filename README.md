# Git and GitHub

[![Git Logo](https://git-scm.com/images/logos/downloads/Git-Logo-2Color.png)](https://git-scm.com/book/en/v2/Getting-Started-About-Version-Control)

## 1. Check Git Version

Before starting, let's check whether Git is installed on our system.

- Check the installed Git version:

  ```bash
  git --version
  ```

## 2. Software Versioning

A software version generally follows the format:

v1.0.0

- MAJOR: Major changes that may introduce breaking changes.
- MINOR: Adding new features without breaking existing functionality.
- PATCH: Bug fixes and minor improvements.

To track changes made to a software project, we use Git or any other Version Control System (VCS).

## 3. Git Configuration

Before using Git, we need to configure our username and email address.

- Set your Git username:

  ```bash
  git config --global user.name "Your Name"
  ```

- Set your Git email:

  ```bash
  git config --global user.email "your@email.com"
  ```

- Check all Git configurations:

  ```bash
  git config --list
  ```

- Check username:

  ```bash
  git config user.name
  ```

- Check email:

  ```bash
  git config user.email
  ```

## 4. Generate SSH Key

SSH keys allow us to connect our local machine to GitHub securely without entering our username and password every time.

- Generate an SSH key:

  ```bash
  ssh-keygen -t ed25519 -C "your@email.com"
  ```

- Press Enter to save the key at the default location.
- Enter a passphrase if required, or press Enter to skip.

## 5. Add SSH Key to SSH Agent

- Start the SSH agent:

  ```bash
  eval "$(ssh-agent -s)"
  ```

- Add your SSH private key to the SSH agent:

  ```bash
  ssh-add ~/.ssh/id_ed25519
  ```

## 6. Add SSH Key to GitHub

- Display your public SSH key:

  ```bash
  cat ~/.ssh/id_ed25519.pub
  ```

- Copy the displayed public key.

- Open GitHub and navigate to:

  Settings → SSH and GPG keys → New SSH key

- Enter a suitable title.
- Paste your copied public key.
- Click Add SSH key.

Note: Never share your private SSH key (id_ed25519). Only add your public key (id_ed25519.pub) to GitHub.

## 7. Test SSH Connection

Check whether your machine can connect to GitHub:

  ```bash
  ssh -T git@github.com
  ```

## 8. Initialize Git Repository

Initializes an empty Git repository or reinitializes an existing one.

- Syntax:

  ```bash
  git init [directory]
  ```

- Example:

  ```bash
  git init
  ```

## 9. .git Directory

The .git directory is created when we initialize a Git repository.

- It stores the information required by Git to track project changes.
- It contains repository configurations, commit history, branches, and other Git-related data.

## 9. Git Architecture
[![Git & Github Architecture](https://lh7-us.googleusercontent.com/MpGL9X8VgKi1o96riAwbN_4rYwaNyNQboqrd_uBCWW80SfTtstfCybDq7UZ2R4IBZ36BXsXBX8P86ntHdbhBIpU3P5WWfZxTOsAuAv7e2eThReHH2Mj-A7naNL4IZDAtI0C4NC6YL2zht8fMLs2W6aw)](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F)

## 10. git status

Displays the current status of the working tree.

- Shows modified, untracked, and staged files.

  ```bash
  git status
  ```

## 11. git add

Adds file contents to the staging area (index).

- Syntax:

  ```bash
  git add [file]
  ```

- To add all modified and untracked files:

  ```bash
  git add .
  ```

## 12. git commit

Records the staged changes in the repository.

- Syntax:

  ```bash
  git commit -m "commit message"
  ```

- Example:

  ```bash
  git commit -m "Initial project setup"
  ```

## 13. git log

Displays the commit history of the repository.

- View the complete commit history:

  ```bash
  git log
  ```

- View commit history in a single line:

  ```bash
  git log --oneline
  ```

- View the latest 5 commits:

  ```bash
  git log -5
  ```

- View commit history with a graphical representation:

  ```bash
  git log --oneline --graph --all
  ```

## 14. git remote add origin

Connects your local Git repository to a remote repository hosted on GitHub or another Git hosting platform.

- Syntax:

  ```bash
  git remote add origin [url]
  ```

- Example:

  ```bash
  git remote add origin git@github.com:username/project-name.git
  ```

Note: Use the SSH repository URL from GitHub.

## 15. Check Remote Repository

Displays the configured remote repositories.

  ```bash
  git remote -v
  ```

## 16. git push

Uploads local commits to a remote repository such as GitHub.

- Syntax:

  ```bash
  git push [remote] [branch]
  ```

- Example:

  ```bash
  git push origin main
  ```

Note: Before git push run the command below to switch the master branch to main
```bash

  git branch -m main
```

### Setting Upstream Branch

Sometimes, when pushing a branch for the first time, Git does not know which remote branch it should track.

In that case, we need to set the upstream branch.

- Syntax:

  ```bash
  git push -u origin [branch]
  ```

- Example:

  ```bash
  git push -u origin main
  ```

The `-u` option sets the upstream branch.

After setting the upstream branch, we can simply use:

  ```bash
  git push
  ```

Note: We generally need to set the upstream branch only when pushing a local branch to a remote repository for the first time. Subsequent pushes can use `git push`.

## 17. Git Branching


![Git Branching Workflow Diagram](./resources/img/git-branching.png)

If we have to add new feature to our existing codebase, we don't don't add new features to the **main** branch itself, rather we create a feature branch for that particular feature.

  - To list the available branches

  Syntax:

  ```bash
  git branch
  ```


  - To create a new feature branch and swith/jump into it

  Syntax:

  ```bash
    git checkout -b <new-branch-name>
  ```

  OR

  ```bash
    git switch -c <new-branch-name>
  ```


  - To simply switch to the branch

  Syntax:

  ```bash
    git checkout <branch-name>
  ```

  OR

  ```bash
    git switch <branch-name>
  ```


  - To merge the feature branch to main

  Syntax:

  ```bash
  git merge <branch-name-to-be-merged>
  ```

  Note: your HEAD is needed to be present in the branch where you want to merge the feature from the feature branch i.e HEAD-> main we merge feat1 in this case

  Note: While merging any two branches if the same line contains two different contents then it throws merge conflict because git tracks the changes line by line

```bash
     λ  git-lab git:(main) git merge feat1
    Auto-merging a.txt
    CONFLICT (content): Merge conflict in a.txt
    Recorded preimage for 'a.txt'
    Automatic merge failed; fix conflicts and then commit the result.
     λ  git-lab git:(main) ✗ git status
    On branch main
    You have unmerged paths.
      (fix conflicts and run "git commit")
      (use "git merge --abort" to abort the merge)
    
    Unmerged paths:
      (use "git add <file>..." to mark resolution)
    	both modified:   a.txt
    
    no changes added to commit (use "git add" and/or "git commit -a")
```

Note: This is state with <<<<HEAD separated by ===== >>>>> feature-branch is shown in the file with conflict

```bash
    A: first edit from main
    B: second edit from main
    C: third edit from main
    <<<<<<< HEAD
    E: fourth edit from main
    =======
    D: first edit from feat1
    F: second edit from feat1
    >>>>>>> feat1
```

Note: Edit the file according to your need and remove <<<<HEAD, =====, >>>> feature-branch line before accepting the incoming new changes from the feature branch

We too accepted the incoming changes this way:

```bash
    A: first edit from main
    B: second edit from main
    C: third edit from main
    D: first edit from feat1
    E: fourth edit from main
    F: second edit from feat1
```
