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

- Available settings:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| base_fields_icons | To use instead of `fields_icons` when setting icons for fields that are not per version or language. Make sure you extend the existing value instead of overriding it | A bunch of icons already set | <code>base_fields_icons = _BaseEventCollection.base_fields_icons.copy()<br>base_fields_icons.update({ 'boost_value': 'statistics' })</code> |
| fields_icons_per_version | Set icons for fields that are per version. Make sure you extend the existing value instead of overriding it | A bunch of icons already set | 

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
