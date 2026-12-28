# Lab 1: Git and GitHub

## Learning Outcomes

- Configure Git and create a repository.
- Commit and push changes.
- Collaborate using branches and pull requests.
- Resolve a merge conflict.

## Setup Evidence

```text
git --version
git config --list
git status
git log --oneline
```

## Tasks Completed

1. Initialized the local repository.
2. Added and committed the first README file.
3. Created the `feature-add-content` branch.
4. Added project content and opened a pull request.
5. Merged the pull request and updated the local `main` branch.

## Branching Commands

```bash
git switch -c feature-add-content
git add README.md
git commit -m "Add content to README"
git push -u origin feature-add-content
```

## Optional Conflict Resolution

A conflict occurs when two branches change the same lines. Keep the required
content, remove all conflict markers, stage the resolved file, and commit:

```text
<<<<<<< HEAD
main branch content
=======
feature branch content
>>>>>>> feature-add-content
```

```bash
git add README.md
git commit -m "Resolve README merge conflict"
```
