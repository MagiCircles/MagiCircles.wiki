*↑ Parent: [[Tutorials]]*

*← Previous: [[Single pages]]*

![](http://i.imgur.com/5X1V7ef.png)

You might not want all your links to pages and collections to be on the nav bar itself, but in dropdown lists instead.

To achieve that, you may specify a `navbar_link_list` in your page or collection settings. It's a string that corresponds to the name of a list.

By default, your website will already contain 2 lists: `you` and `more`.

You may add more lists in your settings:

```python
from magi.default_settings import DEFAULT_ENABLED_NAVBAR_LISTS

ENABLED_NAVBAR_LISTS = DEFAULT_ENABLED_NAVBAR_LISTS
ENABLED_NAVBAR_LISTS['stuff'] = { ... }
```

The settings of a navbar list may contain:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| icon | String name of a [flaticon](#flaticon) that illustrates the nav bar list | None | 'fingers' |
| image | Path to image that illustrates the nav bar list | None | 'stuff.png' |
| title | Localized name of the list or function that takes the context and return a string | *required* |

# → Next: [[Enable and disable existing collections and pages]]