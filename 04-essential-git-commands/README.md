# Module 04: Essential Git Commands

## 1. Module Overview

Build confidence with the Git commands used in everyday repository work. This module progresses from initializing a repository and tracking files to inspecting history, changing tracked files, restoring work, and safely undoing changes.

The module is organized into two notebooks: Basic Git Commands and Advanced Git Commands.

## 2. Learning Objectives

By completing this module, you will be able to:

- Initialize and inspect a Git repository.
- Track, stage, and commit file changes.
- Read commit history and inspect differences.
- Display details about commits and tracked files.
- Rename and remove tracked files.
- Restore working-tree and staged changes.
- Explain and use Git reset and revert appropriately.
- Preview and remove untracked files safely with Git clean.

## 3. Prerequisites

You should be familiar with:

- Basic terminal navigation and file operations.
- The purpose of version control and Git.
- Running commands in PowerShell, Git Bash, or the VS Code terminal.
- Basic repository and commit terminology.

## 4. Notebook Navigation

### Part 1 – Basic Git Commands

**Notebook:** [01_basic_git_commands.ipynb](01_basic_git_commands.ipynb)

| No. | Command / Topic | Status |
|---|---|---|
| 01 | `git init` | Completed |
| 02 | `git status` | Completed |
| 03 | `git add` | Completed |
| 04 | `git commit` | Completed |
| 05 | `git log` | Completed |
| 06 | `git diff` | Completed |
| 07 | `git show` | Completed |

### Part 2 – Advanced Git Commands

**Notebook:** [02_advanced_git_commands.ipynb](02_advanced_git_commands.ipynb)

| No. | Command / Topic | Status |
|---|---|---|
| 08 | `git rm` | Completed |
| 09 | `git mv` | Completed |
| 10 | `git restore` | Completed |
| 11 | `git reset` | Completed |
| 12 | `git revert` | Completed |
| 13 | `git clean` | Completed |

## 5. Key Concepts

- **Initialization:** Start version control in a directory.
- **Working tree:** The files and changes in the checked-out project.
- **Staging area:** The set of changes prepared for the next commit.
- **Commit:** A recorded snapshot in repository history.
- **Commit history:** The sequence of commits in a repository.
- **Diff:** A view of changes between versions or states.
- **Restore:** Restore file content or remove changes from the staging area.
- **Reset:** Move the current branch reference and, depending on the mode, update the staging area or working tree.
- **Revert:** Create a new commit that reverses the changes introduced by an earlier commit.
- **Clean:** Remove untracked files, optionally including directories.

## 6. Git Command Reference

| Command | Purpose |
|---|---|
| `git init` | Initialize a Git repository |
| `git status` | Inspect working-tree and staging status |
| `git status --short` | Show concise repository status |
| `git add <file>` | Stage a file |
| `git add .` | Stage changes under the current directory |
| `git commit -m "message"` | Create a commit |
| `git log` | View commit history |
| `git log --oneline` | View compact commit history |
| `git diff` | Compare unstaged working-tree changes |
| `git diff --staged` | Compare staged changes with the last commit |
| `git show <commit>` | Inspect a commit and its changes |
| `git rm <file>` | Remove a tracked file and stage the removal |
| `git rm --cached <file>` | Stop tracking a file while keeping it in the working directory |
| `git mv <old> <new>` | Rename or move a tracked file |
| `git restore <file>` | Restore a working-tree file from the index |
| `git restore --staged <file>` | Unstage a file while keeping its working-tree changes |
| `git reset --soft <commit>` | Move HEAD while keeping changes staged |
| `git reset <commit>` | Move HEAD and reset the index by default, keeping working-tree changes |
| `git revert <commit>` | Create a new commit that reverses an earlier commit |
| `git clean -n` | Preview untracked files that would be removed |
| `git clean -f` | Remove untracked files |
| `git clean -fd` | Remove untracked files and directories |

> **Safety note:** Review the target and preview effects before using destructive commands. `git reset --hard` discards tracked working-tree and staged changes. `git clean -f` and `git clean -fd` permanently remove selected untracked files and directories. Prefer `git clean -n` first.

## 7. Practical Exercises

Practice the commands in the notebooks and use the existing [git-init-practice project](git-init-practice/) where applicable.

Suggested practical checkpoints:

1. Initialize a repository and inspect its status.
2. Stage selected files and inspect the staged diff.
3. Create commits and inspect their history.
4. Compare working-tree and staged changes.
5. Rename and remove tracked files.
6. Unstage changes and restore file content.
7. Compare reset and revert behavior.
8. Preview untracked-file cleanup before removing anything.

## 8. Interview Preparation

Review the interview questions in both notebooks. Important questions include:

1. What is the difference between `git add` and `git commit`?
2. What information does `git status` provide?
3. What is the difference between `git log` and `git show`?
4. What is the difference between `git diff` and `git diff --staged`?
5. What is the difference between `git rm` and `git rm --cached`?
6. How does `git restore --staged` differ from `git restore`?
7. What are the differences between soft, mixed, and hard reset?
8. How is `git revert` different from `git reset`?
9. Why should you run `git clean -n` before `git clean -f`?
10. Which Git commands can permanently discard local work?

## 9. Learning Resources

- [Git official website](https://git-scm.com/)
- [Git documentation](https://git-scm.com/doc)
- [Git reference](https://git-scm.com/docs)
- [GitHub documentation](https://docs.github.com/)
- [Git restore reference](https://git-scm.com/docs/git-restore)
- [Git reset reference](https://git-scm.com/docs/git-reset)
- [Git revert reference](https://git-scm.com/docs/git-revert)
- [Git clean reference](https://git-scm.com/docs/git-clean)

## 10. Progress Tracker

| Metric | Status |
|---|---:|
| Total topics | 13 |
| Completed topics | 13 |
| Remaining topics | 0 |
| Completion | 100% |
| Module status | Learning completed |

- [x] Part 1 – Basic Git Commands (Topics 01–07).
- [x] Part 2 – Advanced Git Commands (Topics 08–13).

**Documentation status:** The two learning notebooks have been reviewed. This README provides navigation, a command reference, practical checkpoints, and revision guidance.

## 11. Learning Workflow and Usage Notes

- Use the notebook explanations and exercises for detailed learning.
- Run terminal commands in PowerShell, Git Bash, or the VS Code terminal—not as Python cells or with Jupyter Run All.
- Treat sample outputs as expected results; record your own actual terminal results when completing exercises.
- Review warnings before running commands that discard or delete changes.
- Keep the notebooks as the detailed learning material and this README as the module index and quick-revision guide.
