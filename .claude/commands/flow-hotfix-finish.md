Finish a Git Flow hotfix branch by merging it into both main and develop, and tagging.

Arguments: $ARGUMENTS

## Steps

1. **Determine version**:
   - If `$ARGUMENTS` is provided, use the first word as the version.
   - If `$ARGUMENTS` is empty, check if the current branch matches `hotfix/*` and extract the version from it.
   - If neither works, show this usage message and stop:
     ```
     Usage: /flow-hotfix-finish <version>
     Example: /flow-hotfix-finish 1.2.1
     (Or run from the hotfix branch with no arguments)
     ```

2. **Verify git repo**: Check that this is a git repository. If not, report an error and stop.

3. **Check for uncommitted changes**: Run `git status --porcelain`. If there are uncommitted changes, warn the user and ask them to commit or stash before finishing.

4. **Verify branches exist**: Confirm `hotfix/<version>`, `main`, and `develop` all exist. Report errors if not.

5. **Show diff summary**: Run `git log main..hotfix/<version> --oneline` and `git diff --stat main...hotfix/<version>` to show what will be merged.

6. **Ask for confirmation**: Present the summary and ask the user to confirm before proceeding. Explain that this will:
   - Merge `hotfix/<version>` into `main`
   - Tag `main` with `v<version>`
   - Merge `hotfix/<version>` into `develop`
   - Delete the `hotfix/<version>` branch

7. **Merge into main**:
   - `git checkout main`
   - If remote exists, `git pull origin main` (non-fatal if no remote).
   - `git merge --no-ff hotfix/<version> -m "Merge hotfix/<version> into main"`
   - If merge conflicts occur, stop and report. Tell the user to resolve conflicts, commit, then manually complete the remaining steps.

8. **Tag the hotfix**: `git tag -a v<version> -m "Hotfix v<version>"`

9. **Merge into develop**:
   - `git checkout develop`
   - If remote exists, `git pull origin develop` (non-fatal).
   - `git merge --no-ff hotfix/<version> -m "Merge hotfix/<version> into develop"`
   - If merge conflicts occur, stop and report. The main merge and tag are already done.
   - **Special case**: If a `release/*` branch currently exists, merge the hotfix into that release branch instead of (or in addition to) develop, and inform the user.

10. **Delete hotfix branch**:
    - `git branch -d hotfix/<version>`
    - If remote exists, `git push origin --delete hotfix/<version>` (non-fatal).

11. **Push everything** (non-fatal): If remote exists:
    - `git push origin main`
    - `git push origin develop`
    - `git push origin v<version>`

12. **Confirm**: Report that the hotfix is complete. Show the tag and the final branch state.
