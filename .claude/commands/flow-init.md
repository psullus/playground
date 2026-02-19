Initialize a Git Flow branching structure in this repository.

Arguments (optional): $ARGUMENTS
- First argument: main branch name (default: `main`)
- Second argument: develop branch name (default: `develop`)

## Steps

1. **Verify git repo**: Check if the current directory is a git repository. If not, run `git init`.

2. **Parse arguments**: If `$ARGUMENTS` is provided, use the first word as the main branch name and the second word as the develop branch name. If not provided, default to `main` and `develop`.

3. **Check for uncommitted changes**: Run `git status --porcelain`. If there are uncommitted changes, warn the user and ask if they want to continue (changes will be carried into the new branches).

4. **Set up main branch**:
   - Check if the main branch already exists (`git branch --list <main>`).
   - If the repo has no commits yet, create an initial commit: `git commit --allow-empty -m "Initial commit"`.
   - Rename or ensure the current branch is the main branch: `git branch -M <main>`.

5. **Set up develop branch**:
   - Check if the develop branch already exists.
   - If it doesn't exist, create it from main: `git checkout -b <develop>`.
   - If it already exists, just check it out: `git checkout <develop>`.

6. **Attempt remote sync** (non-fatal): If a remote named `origin` exists, run `git push -u origin <main>` and `git push -u origin <develop>`. If no remote exists, skip silently.

7. **Report results**: Show the final branch state with `git branch -a` and confirm initialization is complete. Display the main and develop branch names used.
