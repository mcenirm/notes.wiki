## test if object is a mapping

https://stackoverflow.com/a/21884260/11423680

```python
try:
    from collections.abc import Mapping
except ImportError:
    from collections import Mapping

print(isinstance({}, Mapping))
```
