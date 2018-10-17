*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Store dictionaries]]*

If you want to allow users to format text with Markdown, you can use fields with names that start with `m_` like so:

`${PROJECT}/models.py`:
```python
from magi.item_model import MagiModel

class Tweet(MagiModel):
    ...
    _cache_message = models.TextField(null=True)
    m_message = models.TextField(_('Message'), null=True)
```

Though it will work without the cache, it's recommended to keep it because the markdown content will be converted to HTML only once which is safer and more efficient. Before it gets cached or if no cache field is available, markdown will be converted to HTML in Javascript.

![Form](https://i.imgur.com/mou477M.png)

# → Next: [[Translate fields values in multiple languages]]