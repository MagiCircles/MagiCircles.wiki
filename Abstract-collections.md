*↑ Parent: [[References]]*

*← Previous: [[Abstract models]]*

### Events

`BaseEventCollection` only works with a model made from `BaseEvent` (with or without versions).

See [[Events]] for full details of how the generic event models work.

`${PROJECT}/magicollections.py`:
```python
from magi.abstract_collections import BaseEventCollection as _BaseEventCollection

class EventCollection(_BaseEventCollection):
    queryset = models.Event.objects.all()
```

## ℹ︎ See also: [[Events]]

# → Next: [[MagiForm settings]]
