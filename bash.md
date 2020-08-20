## test if glob matches any files

[solution](https://stackoverflow.com/a/34195247) by [Brian Chrisman](https://stackoverflow.com/users/3303958/brian-chrisman)

```shell
compgen -G some\*gl\?b >/dev/null || echo no matches
```
