*↑ Parent: [[MagiCollection]]*

*← Previous: [[Collectible]]*

![](http://i.imgur.com/nL7JVGw.png)

CuteForm is a Javascript library that transforms your form `<select>` into selectable images. [Learn more](http://db0company.github.io/CuteForm/).

Because it is used a lot by forms and filter forms in MagiCircles, an integration is provided directly within the collections, so you don't need to add extra Javascript dependencies.

The setting `filter_cuteform` in the collection itself, or in the list view, add view and item view seperately allow you to customize your cuteform settings.

You may also configure cuteform for your own form in your own standalone pages or anywhere else using the utility function `cuteFormFieldsForContext`, which takes the same dictionary expected by `filter_cuteform` in collection, as well as the context and an optional `form` object.

Dictionary of:
- Key = field name
- Value = dictionary of:
    - `type`: CuteFormType.Images, .HTML, .YesNo or .OnlyNone, will be images if not specified
    - `to_cuteform`: 'key' or 'value' or lambda that takes key and value, will be 'key' if not specified
    - `choices`: list of pair, if not specified will use form
    - `selector`: will be #id_{field_name} if not specified
    - `transform`: when to_cuteform is a lambda: CuteFormTransform.No, .ImagePath, .Flaticon, .FlaticonWithText, .ImageWithText
    - `image_folder`: only when to_cuteform = 'images' or transform = .ImagePath, will specify the images path
    - `extra_settings`: any other CuteForm configuration to pass to the Javascript function
    - `title`: recommended when you provide `'modal': 'true'` in `extra_settings`, to show a `Select xxx` as a title when the modal opens

Example:

`${PROJECT}/magicollections.py`:
```python
from magi.magicollections import MagiCollection

CARDS_SKILLS_ICONS = { _i: _c['icon'] for _i, _c in models.Card.SKILL_TYPES.items() }
CARD_CUTEFORM = {
    'member_id': {
        'to_cuteform': lambda k, v: FAVORITE_CHARACTERS_IMAGES[k],
        'title': _('Member'),
        'extra_settings': {
            'modal': 'true',
            'modal-text': 'true',
        },
    },
    'i_rarity': {
        'type': CuteFormType.HTML,
        'to_cuteform': lambda k, v: rarity_to_stars_images(k),
    },
    'is_promo': {
        'type': CuteFormType.OnlyNone,
    },
    'i_attribute': {},
    'trainable': {
        'type': CuteFormType.OnlyNone,
    },
    'i_skill_type': {
        'to_cuteform': lambda k, v: CARDS_SKILLS_ICONS[k],
        'transform': CuteFormTransform.Flaticon,
    },
    'member_band': {
        'image_folder': 'band',
        'to_cuteform': 'value',
        'title': _('Band'),
        'extra_settings': {
            'modal': 'true',
            'modal-text': 'true',
        },
    },
}

class CardCollection(MagiCollection):
    ...
    filter_cuteform = CARD_CUTEFORM
```

### Merged fields in [[MagiFiltersForm]]

To configure the CuteForm settings of a merged filter, you can use `mergedFieldCuteForm`:

`${PROJECT}/magicollections.py`:
```python
from collections import OrderedDict
from magi.utils import mergedFieldCuteForm, staticImageURL
from magi.settings import FAVORITE_CHARACTERS

CHARACTERS_IMAGES = { unicode(_id): _image for (_id, _name, _image) in FAVORITE_CHARACTERS }

CARD_CUTEFORM = { ... }
mergedFieldCuteForm(CARD_CUTEFORM, {
    'title': string_concat(_('Character'), '/', _('Group'), ' / ', _('Team')),
    'extra_settings': {
        'modal': 'true',
        'modal-text': 'true',
    },
}, OrderedDict ([
    ('character', lambda k, v: CHARACTERS_IMAGES[k]),
    ('i_group', lambda k, v: staticImageURL(k, folder='i_group', extension='png')),
    ('i_team', lambda k, v: staticImageURL(k, folder='i_team', extension='png')),
]))
```

# → Next: [[Alt views]]