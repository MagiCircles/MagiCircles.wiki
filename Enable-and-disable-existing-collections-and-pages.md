*↑ Parent: [[Advanced tutorials]]*

You may enable or disable them at your convenience, or override their default configurations.

Disable a page in `${PROJECT}/settings.py`:
```python
ENABLED_PAGES = DEFAULT_ENABLED_PAGES
ENABLED_PAGES['help']['enabled'] = False
```

Disable a collection in `${PROJECT}/magicollections.py`:
```python
from magi.magicollections import ReportCollection as _ReportCollection

class ReportCollection(_ReportCollection):
    enabled = False
```

Change something in an existing collection:
```python
from magi.magicollections import AccountCollection as _AccountCollection

class AccountCollection(_AccountCollection):
    icon = 'heart'

    class ListView(_AccountCollection.ListView):
        show_edit_button = False
```

# ↓ Content

- [[Disable activities]]

# ℹ︎ See also: [[Default collections]]
# ℹ︎ See also: [[Default pages]]

# → Next: [[Translations]]