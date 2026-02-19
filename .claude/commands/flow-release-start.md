Create a new Git Flow release branch.

Arguments: $ARGUMENTS

## Steps

1. **Validate arguments**: `$ARGUMENTS` must contain a version identifier. If empty, show this usage message and stop:
   ```
   Usage: /flow-release-start <version>
   Example: /flow-release-start 1.2.0
   ```

2. **Verify git repo**: Check that this is a git repository. If not, report an error and stop.

3. **Check for uncommitted changes**: Run `git status --porcelain`. If there are uncommitted changes, warn the user and ask whether to stash them, carry them forward, or abort.

4. **Verify develop branch exists**: Run `git branch --list develop`. If develop doesn't exist, report an error telling the user to run `/flow-init` first.

5. **Check branch doesn't already exist**: Verify that `release/<version>` (using the first word of `$ARGUMENTS` as `<version>`) doesn't already exist. If it does, report the error and stop.

6. **Check no other release branch exists**: Run `git branch --list 'release/*'`. If any release branch already exists, warn the user that Git Flow typically has only one active release branch at a time. Ask if they want to continue anyway.

7. **Update develop** (non-fatal): If a remote exists, run `git fetch origin develop` and `git checkout develop && git pull origin develop`. If no remote, just `git checkout develop`.

8. **Create release branch**: Run `git checkout -b release/<version> develop`.

9. **Push tracking branch** (non-fatal): If a remote exists, run `git push -u origin release/<version>`. If no remote, skip silently.

10. **Confirm**: Report that the release branch `release/<version>` has been created from `develop` and is now the active branch. Remind the user that this branch is for final testing and bug fixes only — no new features.
