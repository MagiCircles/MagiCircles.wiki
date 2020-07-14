*↑ Parent: [[Enable and disable existing collections and pages]]*

## Disable activities

`${PROJECT}/settings.py`:

```python
from magi.default_settings import DEFAULT_ENABLED_PAGES

ENABLED_PAGES = DEFAULT_ENABLED_PAGES
ENABLED_PAGES['index']['enabled'] = True
```

`${PROJECT}/magicollections.py`:

```python
from magi.magicollections import ActivityCollection as _ActivityCollection

class ActivityCollection(_ActivityCollection):
    enabled = False
```

The header can be changed by setting `header_template` in the context of the index function.

## Disable activities but keep news for staff members

`${PROJECT}/settings.py`:

```python
from magi.default_settings import DEFAULT_ENABLED_PAGES

ENABLED_PAGES = DEFAULT_ENABLED_PAGES
ENABLED_PAGES['index']['enabled'] = True
```

`${PROJECT}/magicollections.py`:

```python
from magi.models import Notification
from magi.magicollections import ActivityCollection as _ActivityCollection

Notification.MESSAGES[0][1]['url'] = u'/news/{}/{}/'

class ActivityCollection(_ActivityCollection):
    enabled = False

Activity.collection_name = 'news'

class NewsCollection(_ActivityCollection):
    plural_name = 'news'
    title = _('Staff News')
    plural_title = _('Staff News')
    reportable = False
    queryset = Activity.objects.all()
    navbar_link = True
    navbar_link_list = 'more'

    class ListView(_ActivityCollection.ListView):
        show_title = True
        item_template = 'activityItem'
        shortcut_urls = []

    class ItemView(_ActivityCollection.ItemView):
        template = 'activityItem'

    class AddView(_ActivityCollection.AddView):
        staff_required = True
```

# → Next: [[Translations]]