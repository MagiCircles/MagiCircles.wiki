*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Store comma separated values]]*

If you need to be able to add fields to your model without performing a migration, and only if you don't need to order by that field or access it directly in a query, you may want to consider using MagiCircles support for dictionaries in model. Keep in mind that it is generally not recommended, and regular model fields are generally more efficient.

The dictionaries details are stored in JSON.

To add a dictionary field to your model, use a `TextField` and make the name start with `d_`.

`${PROJECT}/models.py`:
```python
from magi.item_model import MagiModel

class Card(MagiModel):
    ...
    d_tags_upvotes = models.TextField(null=True)
```

***

### Access the dictionary

You can then manipulate the dictionary like so:

```python
card = models.Card.objects.get(id=1)

# Get a python dict
card.tags_upvotes # { 'sky': 5, 'outdoor': 2 }

# Add a key to the dict
card.add_d('tags_upvote', 'colorful', 1)

# Remove a key from a dict
card.remove_d('tags_upvote', 'outdoor')

# Completely replace the entire dictionary
card.save_d('tags_upvote', { 'stage': 1, 'fantasy': 6 })

# Your changes will not be applied to the database row until you call save
card.save()
```

***

### Restrict keys

You can restrict the keys that can be saved in the dictionary by providing a list of choices:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    ...
    TAGS_UPVOTES_CHOICES = [
        'stage',
        'colorful',
    ]
    d_tags_upvotes = models.TextField(null=True)
```

Providing a list of choices can be handy to automatically configure the form to add and edit items with this kind of fields:

![Form with dict field](https://i.imgur.com/wxuXGAv.png)

The choices will ***not*** be checked when calling the utility methods introduced above, which means you can still use other keys by adding them manually:

```python
card.add_d('tags_upvote', 'unknown_tag', 1)
```

However, when you edit your item from a form, it will check if each key is a valid choice and if it's not, it will delete it. If you want to make sure they don't get deleted, you can specify it in your form class with `keep_unknwon_keys_for_d`:

`${PROJECT}/forms.py`:
```python
class CardForm(AutoForm):
    ...
    class Meta(AutoForm.Meta):
        keep_unknwon_keys_for_d = [ 'tags_upvote' ]
```

***

### Translated keys

It's recommended to provide translated versions of the keys if they'll be visible to users:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    ...
    TAGS_UPVOTES_CHOICES = [
        ('stage', _('Stage')),
        ('colorful', _('Colorful')),
    ]
    d_tags_upvotes = models.TextField(_('Upvoted tags'), null=True)
```

You can access the translated keys using `t_`:
```python
> print card.t_tags_upvotes
{
    'stage': {
        'verbose': _('Stage'),
        'value': 5,
    },
    'colorful': {
        'verbose': _('Colorful'),
        'value': 2,
     },
}
```

***

### Use keys as labels

If you want to use the keys as labels, you can use:

```python
class Card(MagiModel):
    ...
    TAGS_UPVOTES_CHOICES_KEYS_AS_LABELS = True
```

![Form with choices keys as labels](https://i.imgur.com/Qvgs4oe.png)


# → Next: [[Store Markdown texts]]
