*↑ Parent: [[More]]*

*← Previous: [[Allow your staff team to change configurations]]*

![Settings page](https://i.imgur.com/luOYyty.png)

Users can configure their preferences and settings under the settings page, which is part of the [[Default pages]].

You may want to provide more settings available to users.

To do so, you can add more `EXTRA_PREFERENCES` in your [[Website settings]] `${PROJECT}/settings.py`:

```python
from magi.default_settings import DEFAULT_EXTRA_PREFERENCES

EXTRA_PREFERENCES = DEFAULT_EXTRA_PREFERENCES + [
    ('nickname', _('Nickname')),
]
```

`EXTRA_PREFERENCES` works like choices of [[dictionary fields|Store dictionaries]].

If you need to customize the form fields, you can override the UserPreferencesForm like so:

`${PROJECT}/settings.py`:
```python
CUSTOM_PREFERENCES_FORM = True
```

`${PROJECT}/forms.py`:
```python
from magi.forms import UserPreferencesForm as _UserPreferencesForm

class UserPreferencesForm(_UserPreferencesForm):
    ...
```

# → Next: [[Contribute to MagiCircles]]