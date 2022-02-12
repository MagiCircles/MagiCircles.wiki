*↑ Parent: [[MagiModel utils]]*

*← Previous: [[BaseAccount model]]*

Instead of saving your choice field as a string and make that string be from a list of string choices, use integers. It makes the database queries faster when filtering.

To do that, start your field name with `i_` like so:

```python
from magi.models import MagiModel, i_choices

class Card(MagiModel):

    POWER_CHOICES = (
        _('Happy'),
        _('Cool'),
        _('Rock'),
    )
    i_power = models.PositiveIntegerField(choices=i_choices(POWER_CHOICES), default=0)
```

It will be stored as an integer in the database, but you can easily access the human readable value with:

```python
card.power   # will return _('Cool')
card.i_power # will return 1
```

Note: your model must contain the list of choices with the right naming: `power` -> `POWER_CHOICES`, `super_power` -> `SUPER_POWER_CHOICES`.

Note: Do not use dictionaries, as the order is not guaranteed. You may use an OrderedDict instead of a list of tuples if needed.

If you need a clear way to compare the value, you may want to use untranslated values:

```python
if card.power == _('Happy'): # comparing translated strings doesn't work
   ...
```

To do so, you can provide a string key to your choices like so:

```python
from magi.models import MagiModel, i_choices

class Card(MagiModel):

    POWER_CHOICES = (
        ('happy', _('Happy')),
        ('cool', _('Cool')),
        ('rock', _('Rock')),
    )
    i_power = models.PositiveIntegerField(choices=i_choices(POWER_CHOICES), default=0)
```

You may now do:

```python
if card.power == 'happy':
   ...
```

And you can access the translated value with:

```python
card.t_power # translated "Happy"
```

You can check is there is a value:

```python
card.has_power # True
```

If filtering by these choices is done very often, you may also set a db index:
```python
    i_power = models.PositiveIntegerField(choices=i_choices(POWER_CHOICES), default=0, db_index=True)
```

If you need to initialize or update the value outside of the context of a form, you may want to retrieve the integer value for a given string field. You can do so using the class method `get_i`:

```python
new_card = models.Card.objects.create(name='Julia', i_power=models.Card.get_i('power', 'rock'))
# or
new_card.i_power = models.Card.get_i('power', 'cool')
```

Similarly, you may retrieve the integer value from the string value using `get_reverse_i`:

```python
print models.Card.get_reverse_i('cool') # will print 1
```

## Auto-properties based on `i_` choice

If you want to provide more details for a specific choice, you can use a sub dictionary and create the choices from there, then use `getInfoFromChoices` to retrieve the details easily like so:

```python
from magi.item_model import BaseMagiModel, getInfoFromChoices

class Article(BaseMagiModel):
    LANGUAGES = OrderedDict([
        ('ja', {
            'translation': _('Japanese'),
            'image': 'ja',
        }),
        ('en', {
            'translation': _('English'),
            'image': 'us',
        }),
        ('tw', {
            'translation': _('Taiwanese'),
            'image': 'tw',
        }),
        ('kr', {
            'translation': _('Korean'),
            'image': 'kr',
        }),
    ])
    LANGUAGE_CHOICES = [(_name, _info['translation']) for _name, _info in LANGUAGES.items()]
    i_language = models.PositiveIntegerField(_('Language'), choices=i_choices(LANGUAGE_CHOICES))
    language_image = property(getInfoFromChoices('language', LANGUAGES, 'image'))
    language_image_url = property(lambda _a: staticImageURL(_a.language_image, folder=u'language', extension='png'))
```

You can then access the fields like any other field:

```python
article = Article.objects.get(id=1)
print article.language # 'en'
print article.language_image # 'us'
print article.language_image_url # 'https://example.com/static/img/language/us.png?v=5'
```

By default. when there is no value to return, it will return `None`. You can specify the default returned value as a parameter `default` when calling `getInfoFromChoices`. `default` parameter can be a simple value or a callable.

## Choices with images

![Example](https://i.imgur.com/207HAO9.png)

To show an image for each of your choice, you'd usually want to look at [[CuteForm]]. In the context of `i_` choices, most of the work can be done for you using `{}_AUTO_IMAGES`:

`${PROJECT}/models.py`:
```python
class Card(MagiModel):
    RARITY_CHOICES = (
        ('N', 'Normal'),
        ('R', 'Rare'),
        ('SR', 'Super rare'),
        ('UR', 'Ultra rare'),
    )
    i_rarity = models.PositiveIntegerField(_('Rarity'), choices=i_choices(RARITY_CHOICES))
    RARITY_AUTO_IMAGES = True
```

`${PROJECT}/static/img/i_rarity/`:
![Rarities example images](https://i.imgur.com/dHcXFro.png)

It will also show up within the item view:
![item view i_ choices with images example](https://i.imgur.com/VnZ9lbl.png)

and in the form to add/edit:
![add/edit view i_ choices with images example](https://i.imgur.com/NVEuzcw.png)

You can access the full HTTP image URL from an instance like so:
```python
card = models.Card.objects.get(id=1)
print card.rarity_image # http://i.idol.st/static/img/i_rarity/N.png?version
```
or from the model class like so:
```python
print models.Card.get_auto_image('rarity', 'N') # http://i.idol.st/static/img/i_rarity/N.png?version
```

## Store strings anyway in `i_` choices

You can still call your field `i_something` if you would like to enjoy the handy shortcuts provided by i_ but still want to store your value as something else than an integer. You just need to specify that your choices don't use i_choices using `SOMETHING_WITHOUT_I_CHOICES` like so:

```python
class Article(BaseMagiModel):
    LANGUAGE_CHOICES = (
        ('en', _('English')),
        ('es', _('Spanish')),
        ('ru', _('Russian')),
        ('it', _('Italian')),
    )
    LANGUAGE_WITHOUT_I_CHOICES = True
    i_language = models.CharField(_('Language'), max_length=10, choices=LANGUAGE_CHOICES, default='en')

print article.language # will print en
print article.i_language # will print en
print article.t_language # will print English
```

## Adding more choices in the future

If you want to add choices in the future, make sure you add it at the end.

If you need to insert it in the middle of existing choices, keep in mind that you need to update your database manually to reflect the correct integer values.

Here's how:

```shell
python manage.py shell
```

Manually enter your details like so:
```python
new_choice = 'sr'
model_name = 'Card'
field_name = 'rarity'
```

Then copy-paste the following code:
```python
import os
project_module = __import__(os.environ.get('PROJECT'))
model = getattr(project_module.models, model_name)
i = model.get_i(field_name, new_choice)
highest_i = len(getattr(model, u'{}_CHOICES'.format(field_name.upper())))
for current_i in reversed(range(i, highest_i - 1)):
  model.objects.filter(**{ u'i_{}'.format(field_name): current_i }).update(**{ u'i_{}'.format(field_name): current_i + 1 })
```

# → Next: [[Store comma separated values]]