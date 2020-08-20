## /usr/share/dict/words

| distro | package(s) | file(s) | comments |
| -- | -- | -- | -- |
| alpine 3.12.x | words-{de,fr,en,gb,es,it,fi} | /usr/share/dict/* | requires testing repo (2020-08) |

### alpinelinux

(eg `docker run --rm -it alpine`)

```shell
echo https://dl-cdn.alpinelinux.org/alpine/edge/testing >> /etc/apk/repositories
apk update
apk add words-en words-fr
```

```
/ # apk info -L words-en words-fr
words-en-2.1-r0 contains:
usr/share/dict/american-english
usr/share/dict/usa

words-fr-2.1-r0 contains:
usr/share/dict/french

/ # grep -i 'oufler$' /usr/share/dict/french 
boursoufler
camoufler
emmitoufler
l'époustoufler
maroufler
m'époustoufler
n'époustoufler
pantoufler
époustoufler
t'époustoufler
/ # 
```


## useradd will not create a home directory for a system account

At least this is true for RHEL 7 (and ___?), so be sure to include the `--create-home` (`-m`) option.

```shell
sudo useradd --user-group --system --base-dir /var/lib --create-home --comment 'SOME COMMENT' SOMESYSTEMUSER
```
