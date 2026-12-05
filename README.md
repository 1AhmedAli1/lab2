# CSCI313 - Software Engineering | Lab 02: Git/GitHub

GitHub account: **1AhmedAli1**

## 1. Version control
Version control tracks changes, maintains commit history and enables collaboration. Commits have descriptive messages and can be reverted.

- Remote repository: project hosted on GitHub.
- Local repository: a copy on a developer's computer.
- Git client: command-line or GUI tool used to work with Git.

## 2. Clone and synchronize

```bash
git clone https://github.com/1AhmedAli1/lab2.git
cd lab2
git pull origin main
```

## 3. Working with Git

| Command | Purpose |
| --- | --- |
| git status | Inspect the working directory and staging area |
| git add hello.py | Stage file changes for the next commit |
| git commit -m "Add greeting program" | Save staged changes to the local history |
| git push origin feature-greeting | Upload commits to the remote branch |
| git pull origin main | Fetch and integrate remote main changes |
| git log --oneline --graph --all | Inspect commit and branch history |

Workflow: Working directory -> staging area (add) -> local repository (commit) -> remote repository (push).

## 4. Branches and pull requests

The example uses a feature branch named `feature-greeting` based on `main`. The branch adds a simple Python program without changing main directly. A pull request allows the changes to be inspected before merging.

To reproduce the workflow in a fresh exercise branch after cloning:

```bash
git switch main
git pull origin main
git switch -c practice-greeting
printf 'print("Hello, Git!")\n' > practice.py
git add practice.py
git commit -m "Add practice greeting"
git push -u origin practice-greeting
```

Open a pull request from practice-greeting to main on GitHub. Review the diff before merging. After merging:

```bash
git switch main
git pull origin main
git log --oneline --graph --all
```

## 5. Merge conflicts and reverting

A merge conflict may arise when two branches change the same line differently. Inspect the conflicting files with `git status`, choose the correct combined content, remove the conflict markers, stage the resolved files and commit the resolution. Pull and push regularly to stay synchronized.

To undo a committed change without rewriting shared history, use `git revert COMMIT_SHA`, replacing COMMIT_SHA with the actual commit to undo.

## 6. Example program

Run the greeting program once the feature has been merged:

```bash
python hello.py
```

Expected output: `Hello, Git and GitHub!`

The handout describes the Git workflow rather than specifying a particular coding assignment. The greeting program is an illustrative exercise. Remote commits, the feature branch and pull request are created through GitHub; the terminal commands above are for reproducing the local workflow on your own machine.
