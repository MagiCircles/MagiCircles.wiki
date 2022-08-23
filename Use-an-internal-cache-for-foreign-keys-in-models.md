# Tmp editing wiki pages

*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Check choices at form level instead of model level]]*

# What are internal caches?

Internal caches are a way to store details from foreign keys, many to many items, or reverse relations, directly inside the item.

# When should internal caches be used?

N+1 queries should be avoided at all cost using `select_related` and `prefetch_related` (read more about this in [[Coding-style]], section "Optimize queries"). By following this simple rule, most performance issues related to databases queries can be solved.

However, in some rare cases, using `select_related` and `prefetch_related` is not enough because the page is very popular and loaded often. In that case, it's possible to use an internal cache.

- Before code is pushed to production:
    - Make sure you added all the necessary `select_related` and `prefetch_related`
    - Display all database queries (see "Log queries or errors" in [[Local setup]]) to check that you don't have any N+1 issue, or that you don't make any unnecessary query.
- After the code is pushed to production:
    - If you see that the page seems to be too slow and needs extra performance, **add a cache**!

ℹ️ When you use `prefetched_together`, `prefetched` and `preselected` in [[MagiFields]], the right queries are already done for you.

# Example

Each card is linked to an idol. We want to display the name of the linked idol as part of the card's name in `__unicode__`:

Example: `[Kousaka Honoka] Wings of eternity`

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    name = models.CharField(_('Name'), max_length=100, unique=True)

class Card(MagiModel):
    idol = models.ForeignKey(Idol, verbose_name=_('Idol'), related_name='cards')
    name = models.CharField(_('Title'), max_length=100)
```    

#### Before adding a cache

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    def __unicode__(self):
        return u'[{}] {}'.format(
            self.idol.name, # <-- 💥
            self.name,
        )
```

If we stopped here, we would get a really bad `N+1` issue 😱 (See [[Coding style]]).

So to make sure that we don't perform extra database queries, we will preselect the idol in our queryset like so:

`${PROJECT}/magicollections.py`:
```python
class CardCollection(MainItemCollection):
    queryset = models.Card.objects.select_related('idol').all()
```

This will make sure the details of the idols are retrieved at the same time the cards get loaded using `JOIN`.

- SQL Query before:
    `SELECT * FROM card`
- SQL Query after:
    `SELECT card.*, idol.* FROM card JOIN idol WHERE card.idol_id = idol.id`
    
If you're not too familiar with SQL, don't worry about it - just remember it reduces the number of queries by making a single, more complex query 😊

#### After adding a cache

***After launching the site***, we realize that the cards page is very popular and gets loaded very often. For this reason, we want to save a bit on loading power and increase performances by making our database queries simpler.

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    ...
    
    # Cache here - we will see how to add one later 😉

    def __unicode__(self):
        return u'[{}] {}'.format(
            self.cached_idol_name, # <--
            self.name,
        )    
```

- SQL Query now:
    `SELECT * FROM card`
    --> A simple query that will still retrieve all the details we need to show the idol's name!

*ℹ️ Note: In a real life example, we would probably want to cache the idols names in other languages too (non-latin characters, see [[Translate fields values in multiple languages]]), which means we would use a [JSON internal cache](#json-internal-cache). This is just a simplified example.*

***

# How to add an internal cache to a model?

1. **What's your cache name?**

    It's recommended to use the same name as your foreign key, many to many or reverse relation. For the rest of the steps, replace `XXX` with your cache name.

2. **What kind of data do you want to store in that cache?**

    - Emulate the foreign key, many to many or reverse relation as if you had access to it directly (ex: access `card.cached_idol.unit` and `card.cached_idol.t_name` like you were accessing `card.idol.unit` and `card.idol.t_name` before):

        `${PROJECT}/models.py`:
        ```python
        _cache_j_XXX = models.TextField(null=True)
        ```
        → See [JSON internal cache](#json-internal-cache)

    - A complex object with multiple structured values:

        `${PROJECT}/models.py`:
        ```python
        _cache_j_XXX = models.TextField(null=True)
        ```
        → See [JSON internal cache](#json-internal-cache)

    - A list of simple values:

        `${PROJECT}/models.py`:
        ```python
        _cache_c_XXX = models.TextField(null=True)
        ```
        → See [CSV internal cache](#csv-internal-cache)

    - A single value, any type of your choice:

        `${PROJECT}/models.py`:
        ```python
        _cache_XXX = models.FieldTypeOfYourChoice(null=True)
        ```
        → See [Generic internal cache for single values](#generic-internal-cache-for-single-values)

    - A single value that happens to be a `i_` field (see [[Save choices values as integer rather than strings]]):

        `${PROJECT}/models.py`:
        ```python
        XXX_CHOICES = ...
        _cache_i_XXX = models.PositiveIntegerField(null=True)
        ```
        → See [i_ internal cache](#csv-internal-cache)

    - The total number of items linked to another item (see [[MagiFields]]):

        `${PROJECT}/models.py`:
        ```python
        _cache_total_XXX = models.PositiveIntegerField(null=True)
        ```
        → See [total cache](#total-cache)

3. **Should the cache be updated automatically?**

    - **Yes**, update automatically

        You can specify how often, in days, your cache should be updated.

        `${PROJECT}/models.py`:
        ```python
        _cache_XXX_days = 20
        _cache_XXX_last_update = models.DateTimeField(null=True)
        ```

        Note that the cache is NOT refreshed at that frequency, but instead, is refreshed whenever it's accessed and has expired. If it's never accessed but is used in database queries, such as in ordering, you can make sure it's refreshed regularly by accessing it without doing anything with it. See ["Make sure caches get updated regularly"](#make-sure-caches-get-updated-regularly).

    - **No**, always update manually
        
        If you want a cache that never expires and that you update yourself manually, you can omit these 2 fields. See below [how to update it manually](#how-to-update-a-cache-manually).
    
        If you know that the cache will ***always*** have a value, you can make sure that when the cache is `None`, it gets updated:
    
        `${PROJECT}/models.py`:
        ```python
        _cache_XXX_update_on_none = True
        ```
    
        ⚠️ Be extremely careful when using this feature! If your cache actual value becomes `None` (field not required), then your cache will constantly update, defeating the purpose of the cache, and worse: make your page much slower to load than if you hadn't had a cache to begin with.

4. **How should the data to store in the cache be retrieved?**

    You must specify a `to_cache_XXX` method. This method should get the item(s) from the db and return a value of the type that corresponds to the type of cache you decided to use.
    
    `${PROJECT}/models.py`:
    ```python
    def to_cache_XXX(self):
        return ...
    ```    

5. **You're all set!**

    Your values can now be accessed from your code without having to perform extra queries.

To update our simple example from earlier:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    idol = models.ForeignKey(Idol, verbose_name=_('Idol'), related_name='cards')
    name = models.CharField(_('Title'), max_length=100)

    _cache_idol_name = models.CharField(max_length=100, null=True)
    _cache_idol_name_days = 20
    _cache_idol_name_last_update = models.DateTimeField(null=True)
    
    def to_cache_idol_name(self):
        return self.idol.name

    def __unicode__(self):
        return u'[{}] {}'.format(
            self.cached_idol_name, # <--
            self.name,
        )    
```

***
***

# Types of cache

## JSON internal cache

Your cache is stored as a JSON object or a list of JSON objects, which you can retrieve in Python as dictionaries or list of dictionaries.

- 👍 **Pros**:

    - It allows to store many details within a single field.
    - It emulates many features you normally use on regular MagiModel items, such as [[i_ choices|Save choices values as integer rather than strings]], utils like item URLS and images URLS, etc.

- 👎 **Cons**:

    - It's not possible to sort or filter by values stored in JSON.

- **Name of the field**: `_cache_j_XXX = models.TextField(null=True)`

- **Value returned** by `to_cache_XXX`: dictionary or list of dictionaries.

- **Optional settings**:

    - `_cached_XXX_collection_name`

        Will be used to retrieve details about the collection.
        If not specified, it defaults to `XXX`.

        *Alternatively, if the item doesn't have a collection, you can specify `_cache_XXX_fk_class` to specify the model class instead. It will be used for `i_` fields. It can also take a callable.
        Example: `_cache_gachas_fk_class = Gacha`
        or _`cache_gachas_fk_class = classmethod(lambda _s: Gacha)`*

    - `cached_XXX_pre` and `cached_XXX_extra`:

        Both optional ***class*** methods which can be called when `cache_XXX` property is being retrieved.
        Both take the cache (dict or list) as a parameter, but `cached_XXX_pre` is called before anything gets added, which means it only contains what was returned by `to_cache_XXX` and nothing else, whereas `cached_XXX_extra` will be called at the end, so you'll get access to all the extra utilities (see below).

        If `unicode`, `id` and `image` can't be retrieved automatically, `cached_XXX_extra` is a good place to add them manually.

    - `_cache_XXX_images`
    
        If you have images that are not called "image" in your cache, you can specify them in `_cache_XXX_images` and they will get their associated `image_url` and `http_image_url` values (see below).

Example:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    _cache_j_idol = models.TextField(null=True)
    _cache_idol_days = 10
    _cache_idol_last_update = models.DateTimeField(null=True)
    _cache_idol_images = [ 'portrait' ]

    # Note: The name of the collection matches the field
    # name, so no need to specify _cached_idol_collection_name
    
    def to_cache_idol(self):
        return {
            'id': self.idol.id,
            'name': self.idol.name,
            'names': self.idol.names,
            'i_unit': self.idol.i_unit,
            'portrait': self.idol.portrait,
        }

    @classmethod
    def cached_idol_extra(self, d):
        d['main'] = d['unit'] in Idol.MAIN_UNITS
        return d
```

- **Utilities**:

    When accessing `cached_XXX`, you will get a dictionary or list of dictionaries that will contain the data you saved and some extra details automatically added for you:

    ```python
    from pprint import pprint
    pprint(card.cached_idol, indent=4)
    ```
    Will print:
    ```python
    {
        'id': 10,
        'pk': 10,
        'collection_name': 'idol',
        'collection': <IdolCollection object>,
        'unicode': u'Ayase Eli', # changes depending on language
        'name': u'Ayase Eli',
        'names': {
            'ja': u'絢瀬 絵里',
        },
        't_name': u'Ayase Eli', # changes depending on language
        'i_unit': 0,
        'unit': u'μ\'s',
        't_unit': u'μ\'s', # changes depending on language
        'portrait': u'u/idol/1Ayase-Eli-MqG2az.png',
        'portrait_url': u'//i.idol.st/u/idol/1Ayase-Eli-MqG2az.png',
        'http_portrait_url': u'https://i.idol.st/u/idol/1Ayase-Eli-MqG2az.png',
        'main': True,
        'item_url': u'/idol/10/Ayase-Eli/',
        'ajax_item_url': u'/ajax/idol/10/',
        'full_item_url': u'https://idol.st/idol/10/Ayase-Eli/',
        'http_item_url': u'https://idol.st/idol/10/Ayase-Eli/',
        'has_item_view_permissions': <lambda>,
    }
    ```

    - You can call `unicode(item.cached_XXX)` (will give you the t_name, id or '?')

        ```python
        print unicode(card.cached_idol)
        ```
        Will print: `Ayase Eli`
        If your language is set to Japanese, will print: `絢瀬 絵里`

    - If the dictionary(ies) returned by `to_cache_XXX` contains an `id`, you'll also get:
        - `pk`
        - `item_url`
        - `ajax_item_url`
        - `full_item_url`
        - `http_item_url`

    - If the dictionary(ies) contains images, you'll also get:
        - `something_url`
        - `http_something_url`

    - If the dictionary(ies) contains `i_` fields, utilities will be available:
        - `i_something`
        - `something`
        - `t_something`

    - If the dictionary(ies) contain translated fields and you've provided both the English value (ex: `item.name`) and the translated values (ex: `item.names`):
        - a `t_` field (ex: `t_name`) will be available and will contain what will be guessed to be the value for the current language.
        - ℹ️ It doesn't know whether the field is a translatable field or not, so if it isn't, you can just ignore the `t_` field added for you.


        ```python
        print card.t_name
        ```
        Will print: `Ayase Eli`
        If your language is set to Japanese, will print: `絢瀬 絵里`

    - If the collection name matches the field name or you specified `_cache_XXX_collection_name`, you'll get access to the collection in `collection`
    
    ```python
    print card.collection.icon
    ```
    
    as well as `has_item_view_permissions`, a lambda that takes the current context, including `request`. It's mostly used by [[MagiFields]].

For more examples, you can check [the unit tests](https://github.com/MagiCircles/MagiCircles/blob/master/tests/test/test_item_model_cache.py) (see also [models used for the unit tests](https://github.com/MagiCircles/MagiCircles/blob/master/tests/test/models.py#L149) (Idol, Card, Gacha)).

## CSV internal cache

Your cache is stored as a string of values separated by a comma, in the standard CSV format. You can then retrieve the values in Python as a list.

- **Name of the field**: `_cache_c_XXX = models.TextField(null=True)`

- **Value returned** by `to_cache_XXX`: List of strings. You can return a list of integers or other simple values, but they will be turned into string for storage and returned as such.

- **When accessing** `cached_XXX`, you will get list of strings.

- **Optional settings**:

    - `_cached_XXX_map` can be called for each item to change it for you. For example, if you store integers, you can do `_cached_XXX_map = classmethod(lambda _s, _v: int(_v))` to convert all the values back to integers before returning them.

Example:

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    _cache_c_cards_ids = models.TextField(null=True)
    _cache_cards_ids_days = 10
    _cache_cards_ids_last_update = models.DateTimeField(null=True)

    def to_cache_cards_ids(self):
        return self.cards.all().values_list('id', flatten=True)

    @classmethod
    def cached_cards_ids_map(self, card_id):
        return int(card_id)
```

Example of usage of the cache:

```python
idol = models.Idol.objects.get(id=1)

print idol.cached_cards_ids
# Will print [ 235, 890, 1023 ]
```

## i_ internal cache

Your cache is stored as an integer. You can then retrieve the integer values, as well as the other utilities of `i_` fields. (See [[Save choices values as integer rather than strings]]).

- 👍 **Pros**:

    - The type of your field is kept so you can sort and filter by the value.
    - The utilities of `i_` fields are available.

- 👎 **Cons**:

    - If you need to store multiple values, you'll need one cache per value which can make your item bigger and slow down performance if overused.

- **Name of the field**: `_cache_i_XXX = models.PositiveIntegerField(null=True)`

- **Choices must be specified** using `XXX_CHOICES`, like regular `i_` fields.

- **Value returned** by `to_cache_XXX`: Integer.

- **When accessing `cached_i_XXX`**, you will get the integer value.

- **When accessing `cached_XXX`**, you will get the string value of the choice.

- **When accessing `cached_t_XXX`**, you will get the verbose value of the choice.

Example:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    _cache_unit_days = 10
    _cache_unit_last_update = models.DateTimeField(null=True)
    UNIT_CHOICES = Idol.UNIT_CHOICES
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

- 👍 **Pros**:

    - The type of your field is kept so you can sort and filter by the value.

- 👎 **Cons**:

    - If you need to store multiple values, you'll need one cache per value which can make your item bigger and slow down performance if overused.

- **Name of the field**: `_cache_XXX = models.FieldTypeOfYourChoice(null=True)`

- **Value returned** by `to_cache_XXX`: The exact value, just as you returned it from `to_cache_XXX`.

Example:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    _cache_idol_age = models.PositiveIntegerField(null=True)
    _cache_idol_age_days = 10
    _cache_idol_age_last_update = models.DateTimeField(null=True)

    def to_cache_total_cards(self):
        return self.idol.age
```

Example of usage of the cache:

```python
card = models.Card.objects.get(id=1)

print card.cached_idol_age
# Will print 17
```

## Total cache

If your item is linked to multiple items (many to many, reverse relationships, etc), you can cache the total number of linked items.

- 👍 **Pros**:

    - You can sort by that number
    - If you're using in `prefetched_together` (see [[MagiFields]]), it will show the right number of items

- **Name of the field**: `_cache_total_XXX = models.PositiveIntegerField(null=True)` where `XXX` matches the relationship name

- **You don't need to set `to_cache_XXX`**, unless the relationship is not clear and can't be calculated automatically.

Example:

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    _cache_total_cards = models.PositiveIntegerField(null=True)
    _cache_total_cards_days = 2
    _cache_total_cards_last_update = models.DateTimeField(null=True)
```

Example of usage of the cache:

```python
idol = models.Idol.objects.get(id=1)

print 'Idol {name} has {total} cards.'.format(idol, idol.cached_total_cards)
# Will print "Idol Eli Ayase has 10 cards."
```

It also works with multiple level relationships:

`${PROJECT}/models.py`:
```python
class VoiceActress(MagiModel):
    _cache_total_idol__cards = models.PositiveIntegerField(null=True)
    _cache_total_idol__cards_days = 2
    _cache_total_idol__cards_last_update = models.DateTimeField(null=True)
```

```python
voice_actress = models.VoiceActress.objects.get(id=1)

print 'Voice actress {name} has {total} cards.'.format(voice_actress, voice_actress.cached_total_idol__cards)
# Will print "Voice actress Nanjou Yoshino has 10 cards."
```


***
***

# How to update a cache manually?

In some cases, it can be a problem to wait for the cache to expire to update it, and you may want your cache to be force updated after something has been edited or added.

In that case, you can call:

| Name | Parameters | Description | Return value |
|------|------------|-------------|--------------|
| `update_cache` | cache name | Will update the cache but not save the item. You will need to call `item.save()` later. | None |
| `force_update_cache` | cache name | Will update the cache and save the item. | None |
| `update_cache_if_changed` | cache name, save=True | Will only update the cache if the value has changed. ⚠️ Still calls the `to_cache` method, call wisely. Preferably when you know everything you need as been preselected/prefetched. | Boolean (was it updated?) |
| `update_caches_if_changed` | list of cache names, save=True | Will only update the given caches if values have changed. If multiple caches were updated, will only call save once. ⚠️ Still calls the `to_cache` methods, call wisely. Preferably when you know everything you need as been preselected/prefetched. | Boolean (was any cache updated?) |

### When the cache will never be `None`

Let's go back to [our first example from this documentation](#example).

Names are required for idols, so this is a good use case of `_cache_XXX_update_on_none`:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    _cache_idol_name = models.CharField(max_length=100, null=True)
    _cache_idol_name_update_on_none = True
    
    def to_cache_idol_name(self):
        return self.idol.name
    
    def __unicode__(self):
        return u'[{}] - {}'.format(self.cached_idol_name, self.name)
```

You will want to make sure that:

- When we add or edit a card, the cache gets updated:

    `${PROJECT}/magicollections.py`:
    ```python
    class CardCollection(self):
        def after_save(self, request, instance, type=None):
            instance.force_update_cache('idol_name')
    ```

- When we edit an idol, all the cards linked to this idol get their cache invalidated (so they'll get updated next time they're accessed):

    `${PROJECT}/magicollections.py`:
    ```python
    class IdolCollection(self):
        def after_save(self, request, instance, type=None):
            instance.cards.update(_cache_idol_name=None)
    ```

- If you update it anywhere else, make sure you update the cache too:
    ```python
    # some code
    idol.name = new_name
    idol.save()
    idol.cards.update(_cache_idol_name=None)
    ```    
    ```python
    # some code
    card.idol = another_idol
    card.update_cache('idol_name')
    card.save()
    ```

It's now safe to assume that the cache will always be up-to-date with the idol's name!

### When the cache can be `None`

Extending our previous example, let's say an idol may or may not have a nickname, and if she has one, we want to display that nickname instead of her name in the card's `__unicode__`.

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    nickname = models.CharField(_('Nickname'), max_length=100, null=True)
```

Since not all idols have nicknames, so we **CAN'T** use `_cache_XXX_update_on_none`.

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    _cache_idol_nickname = models.CharField(max_length=100, null=True)
    
    def to_cache_idol_nickname(self):
        return self.idol.nickname
    
    def __unicode__(self):
        return u'[{}] - {}'.format(
            self.cached_idol_nickname or self.cached_idol_name,
            self.name,
        )
```

You will want to make sure that:

- When we add or edit a card, the cache gets updated:

    `${PROJECT}/magicollections.py`:
    ```python
    class CardCollection(self):
        def after_save(self, request, instance, type=None):
            instance.force_update_cache('idol_nickname')
    ```

- When we edit an idol, all the cards linked to this idol get their cache updated:

    `${PROJECT}/magicollections.py`:
    ```python
    class IdolCollection(self):
        def after_save(self, request, instance, type=None):
            for card in instance.cards.select_related('idol').all():
                card.force_update_cache('idol_nickname')
    ```

- If you update it anywhere else, make sure you update the cache too:
    ```python
    # some code
    idol.nickname = new_nickname
    idol.save()
    for card in idol.cards.select_related('idol').all():
        card.force_update_cache('idol_nickname')
    ```    
    ```python
    # some code
    card.idol = another_idol
    card.update_cache('idol_nickname')
    card.save()
    ```

It's now safe to assume that the cache will always be up-to-date with the idol's nickname!

### When a database migration changes values that have been cached

Update your migration file to make sure the caches get updated right after the migration is done.

`${PROJECT}/migrations/00XX_XX.py`:
```python
from django.conf import settings as django_settings

def update_cards_cache(apps, schema_editor):
    from PROJECT_SHORTNAME import Card
    for card in Card.select_related('idol').all():
        card.update_cache('idol_name')
        card.update_cache('idol_nickname')
        card.save()
        
class Migration(migrations.Migration):
    ...

    operations = [
        ...,
        # after any migration that will change the cache values:
        migrations.RunPython(update_cards_cache),
    ]
```

ℹ️ Replace `PROJECT_SHORTNAME`, see [[Local setup]].

***
***

# Make sure caches get updated regularly

Caches with dates specified are NOT refreshed at that frequency, but instead, refreshed whenever they're accessed and have expired.

Most of the time, you cache gets accessed whenever it's needed: when it's displayed, when it's used in calculation, etc. MagiCircles also accesses your caches when they're meant to be used by [[MagiFields]]'s reverse relations and many to many.

But there are cases where they're never accessed directly. For example, when used in ordering:
`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    ...
    class Meta(MagiModel.Meta):
        ordering = ['_cache_idol_unit']
```

In that case, since it's only used in ordering, it will never be accessed directly anywhere, and therefore, will never get updated.

You still want it to get updated, so just make sure you access it somewhere, even if it's not used.

`${PROJECT}/magicollections.py`:
```python
class CardCollection(MagiCollection):
    class ListView(MagiCollection.ListView):
        def extra_context(self, context):
            # Ensure idol unit cache gets updated by accessing it
            for item in context['items']:
                context['item'].cached_idol_unit
            return context
```

# → Next: [[Customize views with MagiModel properties]]