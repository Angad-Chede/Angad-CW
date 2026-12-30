# Contributing to Angad-CW

Start from an up-to-date main branch. The example below uses a documentation change.

```sh
git switch main
git pull --ff-only
git switch -c docs/update-setup
```

Edit README.md, check its links and try any new commands. Keep credentials out of commits. Use placeholders in .env.example because Git tracks that file.

```sh
git add README.md
git diff --cached --check
git diff --cached
git commit -m "Clarify setup instructions"
git push -u origin docs/update-setup
```

Open a pull request against main. Describe the change and the checks you ran. Review the changed files and resolve conflicts before merging.

## Verify a merge

After merging on GitHub, switch to main and run the following checks.

```sh
git pull --ff-only
git status -sb
git log -1 --oneline
```

Confirm the expected change appears and the working tree is clean. The initial setup used local merge commits to preserve both branch histories.
