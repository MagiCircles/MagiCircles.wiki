*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Check choices at form level instead of model level]]*

# When should internal caches be used?

N+1 queries should be avoided at all cost using `select_related` and `prefetch_related` (read more about this in [[Coding-style]], section "Optimize queries"). By following this simple rule, most performance issues related to databases queries can be solved.

However, in some rare cases, using `select_related` and `prefetch_related` is not enough because the page is very popular and loaded often. In that case, it's possible to use an internal cache.

# What are internal caches?

Internal caches are a way to store details from foreign keys, many to many items, or reverse relations, directly inside the item.

# How to add an internal cache to a model?

1. **What's your cache name?**

    It's recommended to use the same name as your foreign key, many to many or reverse relation. For the rest of the steps, replace `XXX` with your cache name.

2. **What kind of data do you want to store in that cache?**

    - Emulate the foreign key, many to many or reverse relation as if you had access to it directly (ex: access `card.cached_idol.unit` and `card.cached_idol.t_name` like you were accessing `card.idol.unit` and `card.idol.t_name` before):

        ```python
        _cache_j_XXX = models.TextField(null=True)
        ```
        → See [JSON internal cache](#json-internal-cache)

    - A complex object with multiple structured values:

        ```python
        _cache_j_XXX = models.TextField(null=True)
        ```
        → See [JSON internal cache](#json-internal-cache)

    - A list of simple values:

        ```python
        _cache_c_XXX = models.TextField(null=True)
        ```
        → See [CSV internal cache](#csv-internal-cache)

    - A single value, any type of your choice:

        ```python
        _cache_XXX = models.FieldTypeOfYourChoice(null=True)
        ```
        → See [Generic internal cache for single values](#generic-internal-cache-for-single-values)

    - A single value that happens to be a `i_` field (see [[Save choices values as integer rather than strings]]):

        ```python
        XXX_CHOICES = ...
        _cache_i_XXX = models.PositiveIntegerField(null=True)
        ```
        → See [i_ internal cache](#csv-internal-cache)

3. **How frequently should the cache be updated?**

    You can specify how often, in days, your cache should be updated. Note that the cache is NOT refreshed at that frequency, but instead, is refreshed whenever it's accessed and has expired.

    ```python
    _cache_XXX_days = 20
    _cache_XXX_last_update = models.DateTimeField(null=True)
    ```

    If you want a cache that never expires and that you update yourself manually, you can omit these 2 fields.

4. **How should the data to store in the cache be retrieved?**

    You must specify a `to_cache_XXX` method. This method should get the item(s) from the db and return a value of the type that corresponds to the type of cache you decided to use.

5. **You're all set!**

    Your values can now be accessed from your code without having to perform extra queries.

# How to force update the cache?


    - Methods `update_cache` and `force_update_cache` which both take the XXX as an argument (example: `card.update_cache('gachas')`)
TODO



# Types of cache

## JSON internal cache

Your cache is stored as a JSON object or a list of JSON objects, which you can retrieve in Python as dictionaries or list of dictionaries.

- 👍 Pros:

    - It allows to store many details within a single field.
    - It emulates many features you normally use on regular MagiModel items, such as [[i_ choices|Save choices values as integer rather than strings]], utils like item URLS and images URLS, etc.

- 👎 Cons:

    - It's not possible to sort or filter by values stored in JSON.

- Name of the field: `_cache_j_XXX = models.TextField(null=True)`

- Value returned by `to_cache_XXX`: dictionary or list of dictionaries.

- When accessing `cached_XXX`, you will get a dictionary or list of dictionaries that will contain the data you saved and some extra details automatically added for you:
    - `unicode` (name or id or '?')
    - If the dictionary(ies) returned by `to_cache_XXX` contain an `id`: `pk`, `item_url`, `ajax_item_url`, `full_item_url`, `http_item_url`
     - If the dictionary(ies) contain `image`: `image_url`, `http_image_url`
     - If the dictionary(ies) contain `i_` fields, utilities will be available (`i_something`, `something`, `t_something`).
     - If the fictionary(ies) contain a string field (ex: `name`) and the same field name with an s at the end containing a dictionary (ex: `names`), a `t_` field (ex: `t_name`) will be available and will contain what will be guessed to be the value for the current language. It doesn't know whether the field is a translatable field or not, so if it isn't, you can just ignore the `t_` field added for you.

- Optional settings:

    - `_cached_XXX_collection_name` will be used to format the auto URLs like `.item_url`, `.ajax_item_url`. If it's not provided, `XXX` will be used as the base URL.

    - `cached_XXX_pre` and `cached_XXX_extra` are both optional ***class*** methods which can be called when `cache_XXX` property is being retrieved. It's generally recommended to use `_extra` except to provide `unicode`, `id` or `image` dynamically.

    - If you're saving `i_` fields in the dictionary(ies) returned by `to_cache_XXX`, you should provide `_cache_XXX_fk_class` which will be used when calling `cache_XXX` to return the usual helpers for `i_` fields. (example: `_cache_gachas_fk_class = Gacha` or _`cache_gachas_fk_class = classmethod(lambda _s: Gacha)`)

Example:

`${PROJECT}/models.py`:
```python
    _cache_idol_days = 10
    _cache_idol_last_update = models.DateTimeField(null=True)
    _cache_j_idol = models.TextField(null=True)

    def to_cache_idol(self):
        return {
            'id': self.idol.id,
            'name': self.idol.name,
            'names': self.idol.names,
            'i_unit': self.idol.i_unit,
        }

    @classmethod
    def cached_idol_extra(self, d):
        d['main'] = d['unit'] in Idol.MAIN_UNITS
        return d
```

Example of usage of the cache:

```python
card = models.Card.objects.get(id=1)

print card.cached_idol.unit
# Will print: μ's

print card.cached_idol
# Will print:
# {
#  'id': 10,
#  'pk': 10,
#  'i_unit': 0,
#  'unit': u'μ\'s',
#  't_unit': u'μ\'s',
#  'name': u'Ayase Eli',
#  'names': {
#    'ja': u'絢瀬 絵里',
#  },
#  't_name': u'Ayase Eli',
#  'main': True,
#  'item_url': u'/idol/10/Ayase-Eli/',
#  'ajax_item_url': u'/ajax/idol/10/',
#  'full_item_url': u'http://schoolido.lu/idol/10/Ayase-Eli/',
#  'http_item_url': u'http://schoolido.lu/idol/10/Ayase-Eli/',
#  'unicode': u'Ayase Eli',
# }
```

For more examples, you can check [the unit tests](https://github.com/MagiCircles/MagiCircles/blob/master/tests/test/test_item_model_cache.py) (see also [models used for the unit tests](https://github.com/MagiCircles/MagiCircles/blob/master/tests/test/models.py#L149) (Idol, Card, Gacha)).

## CSV internal cache

Your cache is stored as a string of values separated by a comma, in the standard CSV format. You can then retrieve the values in Python as a list.

- Name of the field: `_cache_c_XXX = models.TextField(null=True)`

- Value returned by `to_cache_XXX`: List of strings. You can return a list of integers or other simple values, but they will be turned into string for storage and returned as such.

- When accessing `cached_XXX`, you will get list of strings.

- Optional settings:

    - `_cached_XXX_map` can be called for each item to change it for you. For example, if you store integers, you can do `_cached_XXX_map = classmethod(lambda _s, _v: int(_v))` to convert all the values back to integers before returning them.

Example:

`${PROJECT}/models.py`:
```python
    _cache_cards_ids_days = 10
    _cache_cards_ids_last_update = models.DateTimeField(null=True)
    _cache_c_cards_ids = models.TextField(null=True)

    def to_cache_cards_ids(self):
        return self.cards.all().values_list('id', flatten=True)

    @classmethod
    def cached_cards_ids_map(self, card_id):
        return int(card_id)
```

## i_ internal cache

Your cache is stored as an integer. You can then retrieve the integer values, as well as the other utilities of `i_` fields. (See [[Save choices values as integer rather than strings]]).

- Name of the field: `_cache_i_XXX = models.PositiveIntegerField(null=True)`

- Choices must be specified using `XXX_CHOICES`, like regular `i_` fields.

- Value returned by `to_cache_XXX`: Integer.

- When accessing `cached_i_XXX`, you will get the integer value.

- When accessing `cached_XXX`, you will get the string value of the choice.

- When accessing `cached_t_XXX`, you will get the verbose value of the choice.

Example:

`${PROJECT}/models.py`:
```python
    _cache_unit_days = 10
    _cache_unit_last_update = models.DateTimeField(null=True)
    _cache_i_unit = models.PositiveIntegerField(null=True)

    def to_cache_unit(self):
        return self.idol.i_unit
```

Example of usage of the cache:

```python
card = models.Card.objects.get(id=1)

print card.cached_t_unit
# Will print "μ's"
```

## Generic internal cache for single values

You can store whatever you want in this cache, but it's generally used for single values.

TODO

- Name of the field: `_cache_i_XXX = models.PositiveIntegerField(null=True)`

- Choices must be specified using `XXX_CHOICES`, like regular `i_` fields.

- Value returned by `to_cache_XXX`: Integer.

- When accessing `cached_i_XXX`, you will get the integer value.

- When accessing `cached_XXX`, you will get the string value of the choice.

- When accessing `cached_t_XXX`, you will get the verbose value of the choice.

Example:

`${PROJECT}/models.py`:
```python
    _cache_unit_days = 10
    _cache_unit_last_update = models.DateTimeField(null=True)
    _cache_i_unit = models.PositiveIntegerField(null=True)

    def to_cache_unit(self):
        return self.idol.i_unit
```

Example of usage of the cache:

```python
card = models.Card.objects.get(id=1)

print card.cached_t_unit
# Will print "μ's"
```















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

# → Next: [[Python utils]]