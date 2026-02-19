Finish a Git Flow feature branch by merging it into develop.

Arguments: $ARGUMENTS

## Steps

1. **Determine feature name**:
   - If `$ARGUMENTS` is provided, use the first word as the feature name.
   - If `$ARGUMENTS` is empty, check if the current branch matches `feature/*` and extract the name from it.
   - If neither works, show this usage message and stop:
     ```
     Usage: /flow-feature-finish <name>
     Example: /flow-feature-finish user-authentication
     (Or run from the feature branch with no arguments)
     ```

2. **Verify git repo**: Check that this is a git repository. If not, report an error and stop.

3. **Check for uncommitted changes**: Run `git status --porcelain`. If there are uncommitted changes, warn the user and ask them to commit or stash before finishing.

4. **Verify branches exist**: Confirm both `feature/<name>` and `develop` branches exist. Report errors if not.

5. **Show diff summary**: Run `git log develop..feature/<name> --oneline` to show what commits will be merged. Also run `git diff --stat develop...feature/<name>` to show files changed.

6. **Ask for confirmation**: Present the summary and ask the user to confirm before proceeding with the merge and branch deletion.

7. **Merge into develop**:
   - `git checkout develop`
   - If remote exists, `git pull origin develop` (non-fatal if no remote).
   - `git merge --no-ff feature/<name> -m "Merge feature/<name> into develop"`
   - If merge conflicts occur, stop and report the conflicts. Tell the user to resolve them, then run `git commit` and manually delete the feature branch.

8. **Delete feature branch**:
   - `git branch -d feature/<name>`
   - If remote exists, `git push origin --delete feature/<name>` (non-fatal).

9. **Push develop** (non-fatal): If remote exists, `git push origin develop`.

10. **Confirm**: Report that `feature/<name>` has been merged into `develop` and the feature branch has been deleted.
