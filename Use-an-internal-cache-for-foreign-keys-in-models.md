*↑ Parent: [[Models recommendations]]*

*← Previous: [[Override unicode in models]]*

Use an internal cache for fields in forein keys that are accessed often, to avoid extra `JOIN` in your queries (ie `select_related`) which slow down the queries.

Let's say every time we display a card, we also display the name and age of the idol featured in the card:

```python
from magi.utils import AttrDict

class Card(MagiModel):
    ...
    idol = models.ForeignKey(Idol, related_name='cards')
    ...

    # Cache
    _cache_idol_days = 20
    _cache_idol_last_update = models.DateTimeField(null=True)
    _cache_idol_name = models.CharField(max_length=32, null=True)
    _cache_idol_age = models.PositiveIntegerField(null=True)

    def update_cache_idol(self):
        """
        Recommended to use select_related('idol') when calling this method
        """
        self._cache_last_update = timezone.now()
        self._cache_idol_name = self.idol.name
        self._cache_idol_age = self.idol.age

    def force_cache_idol(self):
        self.update_cache_idol()
        self.save()

    @property
    def cached_idol(self):
        if not self._cache_idol_last_update or self._cache_idol_last_update < timezone.now() - datetime.timedelta(days=self._cache_idol_days):
            self.force_cache_idol()
        return AttrDict({
            'pk': self.idol_id,
            'id': self.idol_id,
            'name': self._cache_idol_name,
            'age': self._cache_idol_age,
        })
```

In your views and templates, when you need to use the name or age of the idol in the card, do the following:

```python
print card.cached_idol.name, card.cached_idol.age
```

# → Next: [[Create utility functions in models]]