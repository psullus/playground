Show the current Git Flow branch state for this repository.

## Steps

1. **Verify git repo**: Check that this is a git repository by running `git rev-parse --is-inside-work-tree`. If not, report an error and stop.

2. **Current branch**: Run `git branch --show-current` to display the current branch name. Identify which Git Flow category it belongs to:
   - `main` or `master` — main branch
   - `develop` — develop branch
   - `feature/*` — feature branch
   - `release/*` — release branch
   - `hotfix/*` — hotfix branch
   - Other — not a standard Git Flow branch

3. **List all branches**: Run `git branch -a` and group them by Git Flow category:
   - Main branch
   - Develop branch
   - Feature branches (`feature/*`)
   - Release branches (`release/*`)
   - Hotfix branches (`hotfix/*`)
   - Other branches

4. **Uncommitted changes**: Run `git status --short` and report if there are any uncommitted changes.

5. **Recent activity**: Run `git log --oneline -10 --all --graph --decorate` to show recent commit activity across branches.

6. **Remote status**: If remotes exist (`git remote`), show if the current branch is ahead/behind its upstream with `git status -sb`.

7. **Summary**: Present all this information in a clear, organized format so the user can quickly understand the state of their Git Flow branches.
