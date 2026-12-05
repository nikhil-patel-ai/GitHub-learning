# Module 05: Remote Repository Management

## 1. Module Overview

Learn how local Git repositories communicate with remote repositories and how to synchronize work with GitHub. This module covers remote configuration, pushing commits, retrieving updates, and understanding the relationship between local branches and remote-tracking branches.

## 2. Learning Objectives

By completing this module, you will be able to:

- Explain local repositories, remote repositories, and remote-tracking branches.
- Connect a local repository to a remote repository.
- Configure, inspect, and manage remote names and URLs.
- Explain the purpose of the conventional remote name `origin`.
- Upload local commits to GitHub using `git push`.
- Retrieve and integrate remote changes using `git pull`.
- Fetch remote updates without integrating them using `git fetch`.
- Compare local and remote-tracking branch histories.
- Understand upstream branch tracking.

## 3. Prerequisites

You should be familiar with:

- Git and GitHub fundamentals.
- Working directories, staging areas, and local repositories.
- Initializing repositories and creating commits.
- Basic commands such as `git init`, `git add`, `git commit`, `git status`, and `git log`.
- Running commands in PowerShell, Git Bash, or the VS Code terminal.

## 4. Topics and Notebook Navigation

| No. | Topic | Learning Notebook | Status |
|---|---|---|---|
| 01 | Understanding Remote Repositories | [Open notebook](01_understanding_remote_repositories.ipynb) | Completed |
| 02 | Connecting Local and Remote Repositories | [Open notebook](02_connecting_local_and_remote_repositories.ipynb) | Completed |
| 03 | Understanding `origin` | [Open notebook](03_understanding_origin.ipynb) | Completed |
| 04 | Adding Remote with `git remote add` | [Open notebook](04_adding_remote_with_git_remote_add.ipynb) | Completed |
| 05 | Checking Remotes with `git remote -v` | [Open notebook](05_checking_remotes_with_git_remote_v.ipynb) | Completed |
| 06 | Uploading Changes with `git push` | [Open notebook](06_uploading_changes_with_git_push.ipynb) | Completed |
| 07 | Downloading Changes with `git pull` | [Open notebook](07_downloading_changes_with_git_pull.ipynb) | Completed |
| 08 | Fetching Changes with `git fetch` | [Open notebook](08_fetching_changes_with_git_fetch.ipynb) | Completed |
| 09 | Understanding Push vs Pull vs Fetch | Coming soon | Pending |
| 10 | Setting Upstream Branches | Coming soon | Pending |

## 5. Key Concepts

- **Local repository:** The Git repository stored on your computer.
- **Remote repository:** A repository hosted elsewhere, such as on GitHub.
- **Remote name:** A short alias used to refer to a remote repository.
- **origin:** The conventional default name often assigned to the primary remote.
- **Fetch URL / Push URL:** The addresses Git uses to fetch from and push to a remote.
- **Remote-tracking branch:** A local reference that records the last fetched state of a branch on a remote, such as `origin/main`.
- **Push:** Sends local commits to a remote repository.
- **Pull:** Fetches remote changes and integrates them into the current branch.
- **Fetch:** Downloads remote updates and updates remote-tracking references without automatically merging them into the current branch.
- **Upstream branch:** The remote branch associated with a local branch for tracking and default push/pull behavior.

## 6. Git Command Reference

| Command | Purpose |
|---|---|
| `git remote` | List configured remote names |
| `git remote -v` | Display remote names and fetch/push URLs |
| `git remote add origin <url>` | Add a remote named `origin` |
| `git remote get-url origin` | Display the URL configured for `origin` |
| `git remote show origin` | Display detailed information about a remote |
| `git remote set-url origin <url>` | Change the URL of an existing remote |
| `git remote remove origin` | Remove the remote configuration named `origin` |
| `git push origin main` | Push local `main` commits to remote `main` |
| `git push -u origin main` | Push and set upstream tracking for the current branch |
| `git pull origin main` | Fetch and integrate updates from remote `main` |
| `git fetch origin` | Fetch updates from `origin` |
| `git fetch --all` | Fetch from all configured remotes |
| `git fetch --prune` | Fetch and remove stale remote-tracking references |
| `git branch -r` | List remote-tracking branches |
| `git branch -a` | List local and remote-tracking branches |
| `git diff main origin/main` | Compare the local and remote-tracking branch contents |
| `git log main..origin/main --oneline` | Show commits present on `origin/main` but not local `main` |
| `git log origin/main..main --oneline` | Show commits present on local `main` but not `origin/main` |

> **Safety note:** Commands such as `git remote remove` and branch synchronization commands change repository configuration or state. Check the remote URL and branch before running them. The two `git log A..B` examples show commits reachable from B but not A.

## 7. Practical Exercises

The topic notebooks contain guided practice. The module's practical activities include:

1. Inspect configured remotes and their URLs.
2. Connect a local repository to a GitHub remote.
3. Verify remote configuration.
4. Push a local commit to GitHub.
5. Retrieve remote updates with `git pull`.
6. Fetch remote updates without integrating them.
7. Inspect remote-tracking branches.
8. Compare local and remote commit histories.

Use the existing [Git practice project](git-practice-project/) where the relevant exercise requires it. Follow the instructions in each topic notebook and record actual results rather than treating sample output as completed work.

## 8. Interview Preparation

Use the topic notebooks for detailed explanations and answers. Important questions include:

1. What is the difference between a local and a remote repository?
2. What is `origin` in Git? Is it a reserved keyword?
3. What is the difference between `git remote` and `git remote -v`?
4. What is the purpose of `git push`?
5. How are `git pull` and `git fetch` different?
6. What is a remote-tracking branch?
7. What does `git push -u origin main` do?
8. What does `git fetch --prune` do?
9. How can you inspect commits available remotely but missing locally?
10. How can you compare local and remote branch contents?

## 9. Learning Resources

- [Git official website](https://git-scm.com/)
- [Git documentation](https://git-scm.com/doc)
- [git-remote reference](https://git-scm.com/docs/git-remote)
- [git-push reference](https://git-scm.com/docs/git-push)
- [git-pull reference](https://git-scm.com/docs/git-pull)
- [git-fetch reference](https://git-scm.com/docs/git-fetch)
- [GitHub documentation](https://docs.github.com/)

## 10. Progress Tracker

| Metric | Status |
|---|---:|
| Total topics | 10 |
| Completed topics | 8 |
| Remaining topics | 2 |
| Completion | 80% |
| Module status | In Progress |
| Next topic | 09 – Understanding Push vs Pull vs Fetch |

- [x] Topics 01–08 completed and documented.
- [ ] Topic 09 – Understanding Push vs Pull vs Fetch.
- [ ] Topic 10 – Setting Upstream Branches.

## 11. Learning Workflow

For every topic:

1. Understand the concept and terminology.
2. Learn the command syntax and examples.
3. Perform the guided practical exercises.
4. Complete the topic assessment.
5. Revise weak areas and incorrect answers.
6. Create and review the topic notebook.
7. Update this module README after the topic notebook is verified.
8. Update the root README after the module documentation is verified.
9. Commit and push the intended files.
10. Verify the uploaded files on GitHub before moving to the next topic.
