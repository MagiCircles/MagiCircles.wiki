*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Store dictionaries]]*

If you want to allow users to format text with Markdown, you can use fields with names that start with `m_` like so:

`${PROJECT}/models.py`:
```python
from magi.item_model import MagiModel

class Idol(MagiModel):
    ...
    _cache_message = models.TextField(null=True)
    m_message = models.TextField(_('Message'), null=True)
```

Though it will work without the cache, it's recommended to keep it because the markdown content will be converted to HTML only once which is safer and more efficient. Before it gets cached or if no cache field is available, markdown will be converted to HTML in Javascript.

![Form](https://i.imgur.com/mou477M.png)

### Accessing the value internally

To access the markdown value as typed in by users in the form:

```python
idol.m_message
```

Example: `Hello **world**!`

To access the value converted to HTML:

```python
idol.message
```

It returns a tuple with:
- Wether or not the value has been converted to markdown
- The converted (HTML) or original (markdown) value

Example: `(True, "Hello <b>world</b>!")`

- If needed, the value can be converted to HTML with Javascript by specifying the `to-markdown` class.
- `with-github` class will call the GitHub API, which is the one used when the cache gets filled (otherwise, will use a local library with fewer available features). [See GitHub method used](https://docs.github.com/en/rest/reference/markdown).
- To allow HTML within markdown (not recommended), the class `allow-html` can also be added.

```html
{% if idol.message.0 %}
{{ idol.message.1|safe }}
{% else %}
<div class="to-markdown with-github">{{ idol.message.1 }}</div>
{% endif %}
```

# → Next: [[Translate fields values in multiple languages]]