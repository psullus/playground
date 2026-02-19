Create a new Git Flow feature branch.

Arguments: $ARGUMENTS

## Steps

1. **Validate arguments**: `$ARGUMENTS` must contain a feature name. If empty, show this usage message and stop:
   ```
   Usage: /flow-feature-start <name>
   Example: /flow-feature-start user-authentication
   ```

2. **Verify git repo**: Check that this is a git repository. If not, report an error and stop.

3. **Check for uncommitted changes**: Run `git status --porcelain`. If there are uncommitted changes, warn the user and ask whether to stash them, carry them forward, or abort.

4. **Verify develop branch exists**: Run `git branch --list develop`. If develop doesn't exist, report an error telling the user to run `/flow-init` first.

5. **Check branch doesn't already exist**: Verify that `feature/<name>` (using the first word of `$ARGUMENTS` as `<name>`) doesn't already exist. If it does, report the error and stop.

6. **Update develop** (non-fatal): If a remote exists, run `git fetch origin develop` and `git checkout develop && git pull origin develop`. If no remote, just `git checkout develop`.

7. **Create feature branch**: Run `git checkout -b feature/<name> develop`.

8. **Push tracking branch** (non-fatal): If a remote exists, run `git push -u origin feature/<name>`. If no remote, skip silently.

9. **Confirm**: Report that the feature branch `feature/<name>` has been created from `develop` and is now the active branch.
