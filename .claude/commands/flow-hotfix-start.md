Create a new Git Flow hotfix branch from main.

Arguments: $ARGUMENTS

## Steps

1. **Validate arguments**: `$ARGUMENTS` must contain a version identifier. If empty, show this usage message and stop:
   ```
   Usage: /flow-hotfix-start <version>
   Example: /flow-hotfix-start 1.2.1
   ```

2. **Verify git repo**: Check that this is a git repository. If not, report an error and stop.

3. **Check for uncommitted changes**: Run `git status --porcelain`. If there are uncommitted changes, warn the user and ask whether to stash them, carry them forward, or abort.

4. **Verify main branch exists**: Run `git branch --list main`. If main doesn't exist, also check for `master`. If neither exists, report an error telling the user to run `/flow-init` first.

5. **Check branch doesn't already exist**: Verify that `hotfix/<version>` (using the first word of `$ARGUMENTS` as `<version>`) doesn't already exist. If it does, report the error and stop.

6. **Update main** (non-fatal): If a remote exists, run `git fetch origin main` and `git checkout main && git pull origin main`. If no remote, just `git checkout main`.

7. **Create hotfix branch**: Run `git checkout -b hotfix/<version> main`.

8. **Push tracking branch** (non-fatal): If a remote exists, run `git push -u origin hotfix/<version>`. If no remote, skip silently.

9. **Confirm**: Report that the hotfix branch `hotfix/<version>` has been created from `main` and is now the active branch. Remind the user this branch is for critical production fixes only.
