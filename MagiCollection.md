Collections available should be configured in `sample/magicollections.py`.

All collections must inherit from the class `MagiCollection`.

```python
from magi.magicollections import MagiCollection
from sample import models

class IdolCollection(MagiCollection):
    queryset = models.Idol.objects.all()
```

For each collection, you may also override the fields and methods. When overriding methods, it's recommended to call their `super`. Not doing so may cause unexpected behavior.

# ℹ︎ See also: [[MagiCollection settings]]

# ↓ Children

- [[Views]]
- [[Collectible]]
- [[CuteForm]]
- [[Alt views]]
- [[Item Types]]
- [[Account collection]]
- [[API]]

# → Next: [[MagiForm]]