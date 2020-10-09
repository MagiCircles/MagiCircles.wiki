*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Customize views with MagiModel properties]]*

Events are a common collection for MagiCircles websites, especially those about mobile games.

MagiCircles provides a bunch of abstract models and collections you can use to save some time and effort.

- [Utils](#utils)
- [BaseEvent Model](#baseevent-model)
- [Base event model when multiple versions exist](#base-event-model-when-multiple-versions-exist)

Also available & highly recommended with event models:

- [[BaseEventCollection|Abstract collections]]

### Utils

Can be used with or without using the BaseEvent models.

```python
from magi.utils import eventToCountDownField
```

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| toCountDownField | Returns a countdown field that can be added to the list of fields displayed under an item in list view or item view, for example using `get_extra_fields` | date, field_name=None, verbose_name=None, sentence=None, classes=None, icon=None, image=None | dict (see [[MagiFields]]) |
| eventToCountDownField | Auto-determines which date to display based on event status and returns a countdown field made using `toCountDownField` | start_date, end_date, field_name=None, verbose_name=None | dict (see [[MagiFields]]) |


### BaseEvent model

`${PROJECT}/models.py`:
```python
from magi.abstract_models import BaseEvent

class Event(BaseEvent):
    ...
```

It contains:
- a name (translatable)
- a description (allowing markdown)
- a start date
- an end date
- an image

`event.status` can be access to know the status of the event. For details of what status can be, see `getEventStatus` in [[Python Utils]].

### Base event model when multiple versions exist

Just like `BaseEvent`, it contains:
- a name (translatable)
- a description (allowing markdown)

It also contains, for each version, using the prefix specified in `VERSIONS`:
- a start date
- an end date
- an image

`${PROJECT}/models.py`:
```python
from collections import OrderedDict
from magi.abstract_models import getBaseEventWithVersions

VERSIONS = OrderedDict((
    ('JP', {
        'translation': _('Japanese version'),
        'prefix': 'jp_',
    }),
    ('WW', {
        'translation': _('Worldwide version'),
        'prefix': 'ww_',
    }),
))

class Event(getBaseEventWithVersions(VERSIONS)):
    ...
```

`VERSIONS` is an ordered dict with values being dicts containing:
- required: `translation`, `prefix`
- optional: `language`, `languages`, `image`, `icon`, `timezone`, `timezones`

`getBaseEventWithVersions` allows a few optional parameters:

| Name | Description| Type  |
|------|-------------|------|
| `extra_fields` | Allows to add custom model fields per version.<ul><li>key must contain '{}' which will be replaced with the version prefix</li><li>value must be a lambda that takes version name and version details (dict) and return the model field (ex: lambda _vn, _v: models.CharField(...))</li></ul> | ordered dict of `field name` -> `lambda` |
| `extra_utils` | Allows to specify your own utils per version, being properties, methods, or variables.<br><ul><li>key must contain '{}' which will be replaced with the version prefix</li><li>value must be a lambda that takes version name and version details (dict) and returns your utility.</li></ul>Ex: `{ '{}duration': lambda _version_name, _version: property(lambda _s: _s.getDuration(_version_name)) }` | ordered dict of `field name` -> `lambda` |
| `fallbacks` | See `Properties per version` | dict of `field name` -> `bool`<br>Ex: { '{}image': False } |
| `defaults` | See `Utils per version` and `Properties per version` | dict of field name -> default value<br>Ex: { '{}image': 'default.png' } |

##### Properties per version

All the default fields and custom fields will be available per version using their prefix as native model fields (`extra_fields`). Ex: `ww_image`.

The following utility properties are also available:

| Name | Example | Description |
|------|---------|-------------|
| {}name | `ww_name` | When `language` or `languages` is specified in `VERSIONS`, will return the name of the event in the given version. When a version has multiple languages, it will automatically return the name in the most relevant language, based on the current user's language |
| {}status | `ww_status` | The status of the event in given version, see `getEventStatus` in [[Python Utils]] |

##### Properties with auto-detected version

`relevant_{}` properties will automatically be available for all the fields, including the default ones and your custom ones (`extra_fields`). These properties will automatically determine the relevant value to return within the available versions.

```python
event = models.Event.objects.get(pk=1)
print event.versions # [ "WW" ]
event.relevant_image # will return value of ww_image
```

By default, if none of the "relevant" versions have a value, it will try to fallback to other versions that have a value.

This can be disabled by setting `fallbacks` to False for the given field name. Finally, if no value is available in any version (or fallback is disabled), it will return what's in `defaults` for the given field, or None.

##### Other properties

| Name | Description |
|------|-------------|
| `relevant_version` | Returns the most relevant version for this event |
| `relevant_name` | When `language` or `languages` is specified in `VERSIONS`, returns the most relevant name for this event by auto-detecting the most relevant language for the user |
| `image` | A shortcut to `relevant_image` |

##### Methods per version

`get_{}_for_version` methods will automatically be available for all the default fields and custom fields (`extra_fields`). These method take the version name as parameter and return the value for that version. They don't use `defaults`, but you can call the method and follow it with `or your_default_value`

```python
event = models.Event.objects.get(pk=1)
event.get_image_for_version('WW')
```

In addition, the following methods are available per version:

| Name | Parameters | Description |
|------|------------|-------------|
| `get_name_for_version` | version_name | When `language` or `languages` is specified in `VERSIONS`, returns the most relevant name for this event and this version by auto-detecting the most relevant language for the user |
| `get_field_for_version` | field_name, version_name, get_value=None | This is the same method called by the auto methods `get_{}_for_version` described above. |
| `get_status_for_version` | version_name | This is the same method called by the auto-properties `{}_status` described above. |
| `get_translated_values_for_version` | field_name, version_name | When `language` or `languages` is specified in `VERSIONS`, return all the values for a translated field in that version. For example, if `WW` version has languages `['en', 'zh-hant']`, then it will return the value in English and Chinese. This is useful if you have other translated fields than the `name` that should still be displayed per version. |

##### Methods with auto-detected version

| Name | Parameters | Description |
|------|------------|-------------|
| `get_relevant_name` | return_version=False | This is the same method called when accessing `relevant_name`, but allows an optional parameter to return the version name |
| `get_field_for_relevant_version` | field_name, default=None, get_value=None, return_version=False, fallback=True | Get the value of a field for the most relevant version. It's the same method called by the auto properties `relevant_{}` described above, but allows more flexibility using parameters. |
| `get_translated_value_for_relevant_version` | field_name, default=None, return_version=False | When `language` or `languages` is specified in `VERSIONS`, get the value of a translated field for the most relevant version by auto-detecting the most relevant language for the user |

##### Class methods

These methods are directly available at the class level. In other words, you don't need an instance of the model to call them.

| Name | Parameters | Description |
|------|------------|-------------|
| `get_version_name` | version_name | Returns the value of `translation` specified in `VERSIONS` for given version |
| `get_version_image` | version_name | Returns the value specified in `VERSIONS` for given version |
| `get_version_icon` | version_name | Returns the value specified in `VERSIONS` for given version |
| `get_field_name_for_version` | field_name, version_name | Returns the name of a field for a given version. For ex: `models.Event.get_field_name_for_version('{}name', 'WW')` will return `"ww_name"` |
| `get_version_languages` | version_name | Returns the list of languages for a given version |
| `get_version_info` | version_name, field_name, default=None | Returns any field specified in `VERSIONS`. Fail safe. |

# → Next: [[Form utils]]