## test if object is a mapping

https://stackoverflow.com/a/21884260/11423680

```python
try:
    from collections.abc import Mapping
except ImportError:
    from collections import Mapping

print(isinstance({}, Mapping))
```


## prevent "per user site packages" from interfering with (eg, conda) environment

* [PEP 370 -- Per user site-packages directory](https://www.python.org/dev/peps/pep-0370/)
* [`export PYTHONNOUSERSITE=1`](https://docs.python.org/3/using/cmdline.html#envvar-PYTHONNOUSERSITE)
* [`python -s ...`](https://docs.python.org/3/using/cmdline.html#cmdoption-s)
