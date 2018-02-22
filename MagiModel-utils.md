- [MagiModel collection utils](#magimodel-collection-utils)
- [MagiModel images](#magimodel-images)
- [BaseAccount model](#baseaccount-model)
- [Save choices values as integer rather than strings](#save-choices-values-as-integer-rather-than-strings)
- [Store comma separated values](#store-comma-separated-values)
- [Transform images before saving them](#transform-images-before-saving-them)
- [Check choices at form level instead of model level](#check-choices-at-form-level-instead-of-model-level)

#### MagiModel collection utils

All your models that inherit from `MagiModel` or `BaseMagiModel` provide the following class methods:

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| selector_to_owner | Django model query selector you can use to retrieve the User object that correspond to the owner of this instance. | None | String query selector (example: 'owner', 'account__owner', 'chapter__book__owner') |
| owner_ids | Get the list of ids of the fk_as_owner. For example, for a card that uses accounts as owner, it would return the list of account ids owned by the user. For the 'chapter__book__owner' case, it would return the list of chapters owned by the user. | user | List of ids |
| owner_collection | For example for account would return AccountCollection. | None | An instance of a MagiCollection or None |
| owners_queryset | Get the queryset that could get you the fk_as_owner (see owner_ids) | user | queryset |

All your models that inherit from `MagiModel` or `BaseMagiModel` provide the following methods:

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| is_owner | Is the user in parameters the owner of this instance? | user | True or False |

All your models that inherit from `MagiModel` (not `BaseMagiModel`) provide the following properties (not meant to be overriden):

| Key | Value | Example |
|-----|-------|---------|
| `collection` | Associated MagiCollection object (retrieved using the `collection_name`) | Instance of IdolCollection |
| `collection_title` | MagiCollection setting for localized title | _('Idol') |
| `collection_plural_name` | MagiCollection setting for non-localized plural | For 'idol', it would be  `idols`, for 'activity', it would be `activities` |
| `item_url` | The URL to the ItemView | `/idol/1/Nozomi/` |
| `ajax_item_url` | The URL to the ajax ItemView | `/ajax/idol/1/` |
| `full_item_url` | The URL to the ItemView with the domain | `//sample.com/idol/1/Nozomi/` |
| `http_item_url` | The URL to the ItemView with the domain and `http` (when `//` URLs are not supported, such as in emails or when sharing) | `http://sample.com/idol/1/Nozomi/` |
| `edit_url` | The URL of the EditView | `/idols/edit/1/` |
| `ajax_edit_url` | The URL of the ajax EditView | `/ajax/idols/edit/1/` |
| `report_url` | The URL to report this item | `/idols/report/1/` |
| `open_sentence` | Localized sentence to open this item (open the ItemView) | `Open idol` |
| `edit_sentence` | Localized sentence to edit this item, also used to open the page to edit this item (EditView)  | `Edit idol` |
| `delete_sentence` | Localized sentence to delete this item | `Delete idol` |
| `report_sentence` | Localized sentence to report this item, or open the page to report this item | `Report idol` |

These properties are only available for `MagiModel` and not `BaseMagiModel`.

#### MagiModel images

If your model contains images, you may access the following properties for each of the images, where `image` is the name of the field:

| Key | Value | Example |
|-----|-------|---------|
| `image_url` | The full url of the `image` field | `//i.sample.com/static/uploaded/idols/Nozomi.png` |
| `http_image_url` | The full url of the `image` field with `http` (when `//` URLs are not supported, such as in emails or when sharing) | `http://i.sample.com/static/uploaded/idols/Nozomi.png` |

#### BaseAccount model

You have to provide the model class that corresponds to an account (see [Start a new website](#start-a-new-website)):

```python
   from magi.abstract_models import BaseAccount

   class Account(BaseAccount):
       class Meta:
           pass
```

By using `BaseAccount` and the default `AccountCollection` classes, MagiCircles will provide default templates and default behavior.

Some fields are not in `BaseAccount`, but if you add them in your `Account` model, templates and logic will know how to handle expected behavior:

| Expected field name | Recommended field type | Behavior |
|---------------------|------------------------|----------|
| `friend_id` | models.PositiveIntegerField(_('Friend ID'), null=True) | Displayed on the account details both on leaderboard and profile. |
| `show_friend_id` | models.BooleanField(_('Should your friend ID be visible to other players?'), default=True) | Will show/hide friend id displayed on the account details both on leaderboard, profile, and profile account tab "about". |
| `center` | models.ForeignKey('CollectibleCard', verbose_name=_('Center'), related_name='center_of_account', null=True, on_delete=models.SET_NULL) | Will select_related on profile only (not leaderboard) and display the center instead of the avatar on profile page accounts. <ul><li>`.image` is required</li><li>`.color` will be used as a class `panel-`, otherwise css color in preferences</li><li>`.art` will be used as an image background instead of side small image if present.</li></ul> |
| `screenshot` | models.ImageField(_('Screenshot'), help_text=_('In-game profile screenshot'), upload_to=uploadItem('account_screenshot'), null=True) | Used for self service verifications. Becomes required when user tries to jump 10+ levels and level is > 200. |

Note that even though you need the exact same field name, you can give it a label of your choice to have a display name that matches your needs.

If you want to personalize the templates and behavior of the default accounts, you can override variables and methods in both `Account` model and `AccountCollection` class.

Note that you can't remove any model field in `BaseAccount`. If you don't want to use one, just delete it from the fields in the form so it never gets populated.

#### Save choices values as integer rather than strings

Instead of saving your choice field as a string which values is from a list of string choices, use integers. It makes the database queries faster when filtering.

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

Note: If you want to change your choices in the future, keep in mind that you might need to update your database manually to reflect the correct integer values.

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

#### Store comma separated values

While the recommended Django way of storing a list of values in a model is to use a separate model with `ManyToMany`, it can be quite costly, since you will need extra queries to retrieve the values. For simple list of values like strings, you can store them as comma separated values.

To do so, start your field name with `c_`, like so:

```python
class Card(MagiModel):
    c_abilities = models.TextField(blank=True, null=True)
```

You may now access the CSV values in a convenient array like so:

```python
print card.abilities # ["fly", "dance", "heal"] (list)
print card.c_abilities # "fly","dance","heal" (string)
```

You may limit your CSV values to a list of choices like so:

```python
class Card(MagiModel):
    ABILITIES_CHOICES = (
        ('fly', _('Fly')),
        ('dance', _('Dance')),
        ('sing', _('Sing')),
        ('heal', _('Heal')),
    )
    c_abilities = models.TextField(blank=True, null=True)
```

Choices will not be enforced at the database level, but will help MagiForms show checkboxes.

You can get the list of translated CSV values using `t_`. It will return an ordered dictionary.

```python
card.t_abilities # { 'fly': _('Fly'), 'dance': _('Dance'), 'heal': _('Heal') }
```

If choices are not provided or are provided without translations, it's going to return a dictionary with the same value as key and value.

Some methods are available directly in MagiModel to add and remove values from the CSV:

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| add_c | Add strings to a CSV formatted c_something | field_name, to_add | None |
| remove_c | Remove strings from a CSV formatted c_something | field_name, to_remove | None |
| save_c | Completely replace any existing CSV formatted list into c_something | field_name, c | None |

You still need to call `save` on your instance to save the values in database.

Example:

```
card = model.Card.objects.get(id=1)
card.add_c('abilities', ['fly', 'dance'])
card.save()
```

#### Transform images before saving them

You may provide a `tinypng_settings` dictionary in your MagiModel to let your future MagiForm know how to transform your images before saving them.

For the full details of the dictionary, see ⎡[Optimize images with TinyPNG](#optimize-images-with-tinypng)⎦.

#### Check choices at form level instead of model level

It's recommended to add the choices in your field and let django validators and your database engine do the work for you.

If for some reason you can't or don't want to enforce it at the model level, you can enforce the choices at the form level (when using MagiForm):

```python
class Idol(MagiModel):
    LANGUAGE_SOFT_CHOICES = (
        ('en', _('English')),
        ('es', _('Spanish')),
    )
    i_language = models.CharField(max_length=10)
```

# → Next: [[Python utils]]