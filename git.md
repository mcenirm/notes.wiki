## search for a file in a lot of bare git repos

(requires better than git 1.7.x?)

```shell
find -type d -name '*.git' -prune -print0 | xargs -r -0 -IX bash -c "git --git-dir='X' log --pretty=oneline --all --full-history -- '*an-example-file*' | grep -q . && echo 'X'"
```

https://stackoverflow.com/a/7203551/11423680


## change default branch name

```shell
git config --global init.defaultBranch main
```

https://stackoverflow.com/a/62983443


## show ignored files

`git status --ignored`

https://stackoverflow.com/q/466764
