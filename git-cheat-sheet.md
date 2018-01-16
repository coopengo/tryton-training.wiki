## Git cheat sheet

This page contains the git command that you will have to use for the training
module.

### View modified files
``` bash
git status
```
### View current diff
``` bash
git diff
```
### Checkout a branch
``` bash
git checkout <branch_name>
```
### Diff against another branch
``` bash
git diff <target_branch>
```
### Reset changes for one file
``` bash
git reset --hard <file_name>
```
### Clean all changes (including new files!)
``` bash
git reset --hard HEAD && git clean -d -f
```

### Mark files for future add (enables diffing a newly created file)
``` bash
git add --intent-to-add modules/*
```
