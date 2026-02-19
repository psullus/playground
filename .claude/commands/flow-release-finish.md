Finish a Git Flow release branch by merging it into both main and develop, and tagging.

Arguments: $ARGUMENTS

## Steps

1. **Determine version**:
   - If `$ARGUMENTS` is provided, use the first word as the version.
   - If `$ARGUMENTS` is empty, check if the current branch matches `release/*` and extract the version from it.
   - If neither works, show this usage message and stop:
     ```
     Usage: /flow-release-finish <version>
     Example: /flow-release-finish 1.2.0
     (Or run from the release branch with no arguments)
     ```

2. **Verify git repo**: Check that this is a git repository. If not, report an error and stop.

3. **Check for uncommitted changes**: Run `git status --porcelain`. If there are uncommitted changes, warn the user and ask them to commit or stash before finishing.

4. **Verify branches exist**: Confirm `release/<version>`, `main`, and `develop` all exist. Report errors if not.

5. **Show diff summary**: Run `git log main..release/<version> --oneline` and `git diff --stat main...release/<version>` to show what will be merged.

6. **Ask for confirmation**: Present the summary and ask the user to confirm before proceeding. Explain that this will:
   - Merge `release/<version>` into `main`
   - Tag `main` with `v<version>`
   - Merge `release/<version>` back into `develop`
   - Delete the `release/<version>` branch

7. **Merge into main**:
   - `git checkout main`
   - If remote exists, `git pull origin main` (non-fatal if no remote).
   - `git merge --no-ff release/<version> -m "Merge release/<version> into main"`
   - If merge conflicts occur, stop and report. Tell the user to resolve conflicts, commit, then manually complete the remaining steps.

8. **Tag the release**: `git tag -a v<version> -m "Release v<version>"`

9. **Merge back into develop**:
   - `git checkout develop`
   - If remote exists, `git pull origin develop` (non-fatal).
   - `git merge --no-ff release/<version> -m "Merge release/<version> into develop"`
   - If merge conflicts occur, stop and report. The main merge and tag are already done.

10. **Delete release branch**:
    - `git branch -d release/<version>`
    - If remote exists, `git push origin --delete release/<version>` (non-fatal).

11. **Push everything** (non-fatal): If remote exists:
    - `git push origin main`
    - `git push origin develop`
    - `git push origin v<version>`

12. **Confirm**: Report that the release is complete. Show the tag and the final branch state.
