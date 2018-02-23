*← Previous: [[Models recommendations]]*

MagiModel already has a `__unicode__` method, but since it's used extensively, it's highly recommended to override it and not rely on its default value.

```python
class Card(MagiModel):
    name = models.CharField(max_length=100)

    def __unicode__(self):
      return self.name
```

For SEO purposes, try to localize it if you can:

```python
from django.utils.translation import get_language

def __unicode__(self):
    if get_language() == 'ja':
        return self.japanese_name
    return self.name
```

  If you want to use an internal cache (see ⎡[[Use an internal cache for foreign keys in models]]⎦) in your unicode function, only do it when the object has actually been created, like so:

```python
def __unicode__(self):
    if self.id:
        return u'{name} - {rarity}'.format(name=self.cached_idol.name, rarity=self.rarity)
    return u'{rarity}'.format(rarity=self.rarity)
```

# → Next: [[Use an internal cache for foreign keys in models]]