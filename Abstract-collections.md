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

##### Update icons and images

ℹ️  For images, the same settings and methods are available! Just replace "icon" with "image".

- Available settings:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| base_fields_icons | To use instead of `fields_icons` when setting icons for fields that are not per version or language. Make sure you extend the existing value instead of overriding it | A bunch of icons already set | ```base_fields_icons = _BaseEventCollection.base_fields_icons.copy()```<br>```base_fields_icons.update({ 'boost_value': 'statistics' })``` |
| fields_icons_per_version | Set icons for fields that are per version. Make sure you extend the existing value instead of overriding it | A bunch of icons already set | ```fields_icons_per_version = _BaseEventCollection.fields_icons_per_version.copy()```<br>```fields_icons_per_version.update({ '{}start_date': 'event' })``` |
| fields_icons_per_version_and_language | Same but for fields per version and language | | | |

- Available methods (can be overridden):

| Name | Description | Parameters | Return value | Default |
|------|-------------|------------|--------------|---------|
| get_fields_icons_per_version | Same as fields_icons_per_version but called dynamically | version_name, version | Dict | A bunch of icons already set |
| get_fields_icons_per_version_and_language | Same but for fields per version and language | version_name, version, language | | |

##### Form

It comes with a form class that can be overridden like so:

`${PROJECT}/magicollections.py`:
```python
from . import forms

class EventCollection(_BaseEventCollection):
    ...
    def to_form_class(self):
        self._form_class = forms.to_EventForm(self)
```

`${PROJECT}/forms.py`:
```python
from magi.forms import to_EventForm as _to_EventForm

def to_EventForm(cls):
    form_class = _to_EventForm(cls)
    class _EventForm(form_class):
        ...
    return _EventForm
```

## ℹ︎ See also: [[Events]]

# → Next: [[MagiForm settings]]
