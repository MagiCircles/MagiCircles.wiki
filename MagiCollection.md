Collections available should be configured in `${PROJECT}/magicollections.py`.

All collections must inherit from the class `MagiCollection`.

```python
from magi.magicollections import MagiCollection
from . import models

class IdolCollection(MagiCollection):
    queryset = models.Idol.objects.all()
```

For each collection, you may also override the fields and methods. When overriding methods, it's recommended to call their `super`. Not doing so may cause unexpected behavior.

It's recommended to make your "main" collections inherit from `MainItemCollection` (Examples: Idol, Card, Event, ...). It comes with a bunch of default configurations that make more sense.

If a collection is mostly used as a "sub" collection (Examples: School is only for Idols, Attack is only for Card, ...), then you can make it inherit from `SubItemCollection`.

All the specifications of `MainItemCollection` and `SubItemCollection` can be found in [[MagiCollection settings]].

# ℹ︎ See also: [[MagiCollection settings]]

# ↓ Content

- [[Views]]
- [[Collectible]]
- [[CuteForm]]
- [[Alt views]]
- [[Item Types]]
- [[API]]

# Checklist

When you're creating a collection, make sure you make full use of all the features MagiCircles has to offer using this simple checklist:

- [ ] Inherits from [[MagiCollection]], MainItemCollection or SubItemCollection
- [ ] Contains a queryset, translated `title` and `plural_title`
- [ ] Have either an `icon` or an `image`, for aesthetics
- [ ] If it's reportable, provide `report_edit_templates` and `report_delete_templates`
- [ ] Item view:
    - [ ] Fields are being customized if needed, with [[MagiFields]] or using `display_` fields (see [[Customize views with MagiModel properties]])
    - [ ] Fields have their icon or images set using `fields_icons` or `fields_images`, see [[MagiFields]]
    - [ ] Many to many fields or reverse relations are displayed under the item view, see [[MagiFields]] (Reverse relations and many to many)
- [ ] List view:
    - [ ] Filter form has been made to allow to search and filter through fields
    - [ ] `filter_cuteform` is provided to make choices pretty
- [ ] Add and edit views:
    - [ ] If the model contains caches, make sure the `save` function of the form is overrided to call `update_cache` on the instance before saving it. If it relies on `ManyToMany` fields, that logic should be in `after_save` method of view.

If it's one of the main items such as characters, cards, etc:
- [ ] Has a `share_image` (or `auto_share_image` set to True)

# → Next: [[MagiForm]]