## loglevel

| test    | QUIET   | FATAL    | ERROR   | INFO       |
| ------- | ------- | -------- | ------- | ---------- |
| banner  | ❌ none | ❌ none | ❌ none | ✔️ stderr |
| timeout | ❌ none | ❌ none | ✔️ log | ✔️ log |
| not resolve | ❌ none | ❌ none |✔️ log | ✔️ log |
| bad login | ❌ none |✔️ log | ✔️ log | ✔️ log |

Goofy bash snippet for figuring this out:
```shell
(
  for h in NORMAL TIMEOUT NONAME BADLOGIN@NORMAL
  do
    i=0
    for d in QUIET FATAL ERROR INFO # VERBOSE DEBUG DEBUG2 DEBUG3
    do
      let ++i
      f=$h.$i.$d
      rm $f.*
      ssh -E $f.log -o loglevel=$d -o connecttimeout=1 -o batchmode=yes -nxT $h true > $f.out 2> $f.err
      for x in $f.log $f.out $f.err
      do
        [ -s $x ] || rm $x
      done
      compgen -G $f.\* >/dev/null || touch $f.silent
    done
  done
)
```
