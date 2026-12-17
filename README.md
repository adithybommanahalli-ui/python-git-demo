# Git practice with Python

Eight short Python lessons run Git commands and display their output. [common.py](common.py) calls Git in the current working directory, so the folder you run a lesson from determines which repository it affects.

## Illustrated walkthrough

[![See what changes when you stage a file](docs/walkthrough.gif)](https://raw.githubusercontent.com/adithybommanahalli-ui/python-git-demo/main/docs/walkthrough.mp4)

[Download the 12-second video with sound (MP4)](https://raw.githubusercontent.com/adithybommanahalli-ui/python-git-demo/main/docs/walkthrough.mp4)

## Start with a disposable repository

Install Python 3 and Git. In Git Bash, start at the root of this checkout and run the following commands. They create a fresh temporary directory and copy the lessons into it.

```bash
practice="$(mktemp -d)" &&
  cp ./*.py "$practice/" &&
  cd "$practice" &&
  git init -b master &&
  python 01_repository_status_diff.py
```

The first lesson prints the branch, working tree status and staged and unstaged diffs. Try editing [calculator.py](calculator.py) in the practice folder, staging it with `git add calculator.py` and running the lesson again.

## Choose a lesson

| Lessons | Topics |
| --- | --- |
| 01–02 | Inspect changes, stage files and read commit history. |
| 03–04 | Practice branching, merging and remote workflows. |
| 05–06 | Explore recovery, stashes and tags. |
| 07–08 | Search history, inspect configuration and look up commands. |

Read [README_FIRST.txt](README_FIRST.txt) for the full exercise sequence and initial commit instructions. Review each script before running it. Some lessons modify the current repository. Use a separate test remote for network exercises.

## Author

Aditya Basavaraj
