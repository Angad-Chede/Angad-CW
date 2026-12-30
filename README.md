# Angad-CW

This repository demonstrates a Git workflow with two branches merged into main. It currently contains documentation and Git configuration only. No build or application dependencies are required.

## Get started

Install Git and run the following commands from a parent directory.

```sh
git clone https://github.com/Angad-Chede/Angad-CW.git
cd Angad-CW
git status -sb
```

For an existing clone, switch to main and run `git pull --ff-only` with a clean working tree.

## Explore the changes

- `chore/ignore-local` adds rules for local environment files, logs and desktop metadata.
- `docs/workflow` adds the [contribution guide](CONTRIBUTING.md).

Run `git log --graph --decorate --oneline --all` to see the branch history. Use `git log --first-parent --merges --oneline main` to list merge commits.
