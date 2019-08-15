*↑ Parent: [[Collections]]*

*← Previous: [[MagiFiltersForm]]*

![](https://i.imgur.com/1cxcweW.png)

`MagiFields` is a class planned to be developed in the future, allowing you to customize fields based view. The plan is to make it very similar to how you customize forms in Django.

At the moment, the feature is not developed yet.

For now, you can configure your fields using the `to_fields` method.

# to_fields method

`to_fields` is a method in collections. It can also be overrided per view for ItemView and ListView.

Example:

```python
from magi.utils import setSubField, staticImageURL

class EventCollection(MagiCollection):
    queryset = models.Event.objects.all()
    ...

    def to_fields(self, view, item, *args, **kwargs):
        # Call the super, provide icons and images
        fields = super(EventCollection, self).to_fields(view, item, *args, icons={
            'name': 'world',
            'start_date': 'date', 'end_date': 'date',
        }, images={
            'taiwanese_image': staticImageURL('language/tw.png'),
        }, **kwargs)
        # Delete fields on certain conditions
        if item.name == item.japanese_name and 'japanese_name' in fields:
            del(fields['japanese_name'])
        # Modify existing field
        setSubField(fields, 'start_date', key='timezones', value=['Asia/Tokyo', 'Local time'])
        setSubField(fields, 'end_date', key='timezones', value=['Asia/Tokyo', 'Local time'])

        return fields
```

- Where is it called?
    - **ListView:** Will be called when `ordering` is specified to show the field(s) details, with `only_fields` in parameters. For example, if you order the list by level, the level is going to be displayed under the item, because it's very likely that you'll want to compare that between the items.
    - **ListView:** Will be called when `display_style` is `table`, with force_all_fields=True and only_fields = the value of `display_style_table_fields`.
    - **ItemView:** If you use the default template, it will show a table with all the fields returned by this function.
- Can it be overriden?
    - You may override this function, but you should always call its `super`.
- Parameters
    - `view, item, to_dict=True, only_fields=[], icons={}, images={}, force_all_fields=False, order=[], extra_fields=[], exclude_fields=[]`
    - The same method in ItemView and ListView will take the same parameters except the view.
    - `item` is the item object, an instance of an `MagiModel`
    - `icons` is a dictionary of the icons associated with the fields
    - `images` is a dictionary of the images associated with the fields
    - (DEPRECATED SOON) `to_dict` will return a dict by default, otherwise a list or pair. Useful if you plan to change the order or ionsert items at certain positions.
    - `only_fields` if specified will ignore any other field
    - `force_all_Fields` will return empty fields when not finding fields data, should be coupled with `only_fields`
    - `order` lets you provide an ordering of the fields, all other fields will be added at the end
    - `extra_fields` lets you provide fields that can't be determined automatically from the model
    - `exclude_fields` will exclude the fields with the given name
- Return value
    - Returns a dictionary of key = field name, value = dictionary with:
        - verbose_name
        - value
        - type
        - optional: spread_across (default = False)
        - optional: attributes (dict of HTML attributes to be added to the `tr` for the field)
        - optional: icon, image, link, link_text, ajax_link, images, verbose_name_subtitle
    - Available types:
        - text
        - title_text (needs 'title', optional 'image')
        - text_annotation (needs 'annotation', which corresponds to a small, grey text under the main text)
        - image (needs images with 'value', 'ajax_link')
        - images
        - bool
        - list ('value' becomes a lit of values)
        - list_links (needs 'links' with ['link', 'value' and optional 'ajax_link'], optional 'and_more' with 'link' and 'verbose_name')
        - link (needs 'link_text')
        - image_link (needs 'link', 'link_text')
        - images_links (needs images with ['value', 'link', 'link_text', optional 'ajax_link'], optional 'and_more' with 'link' and 'verbose_name')
        - button (needs 'link_text')
        - text_with_link (needs 'link' and 'link_text', will show a 'View all' button)
        - timezone_datetime (needs 'ago' and 'timezones' list. can be 'local')
        - long_text
        - html
- Default
    - Will automatically guess what should be displayed from the model fields and `reverse`  in the model if specified.

You may override it in both the collection and the views. As long as you call the super, both logics will be called.

In ListView, if you want to separate functions called for ordering or table by using `ordering_fields` and `table_fields`. The default behavior for these 2 functions is to call `to_fields`.

For each field, a property `display_{fieldname}` can be set in your model and will be used to retrieve the value for that field name, regardless of the type.

In ListView, when ordering is specified:

![](http://i.imgur.com/z1ei25k.png)

In ItemView, when using the default template:

![](http://i.imgur.com/ikMoXCq.png)

In ListView, when `display_style` is `table`:

![](https://i.imgur.com/UFuEOyd.png)


# Reverse relations and totals

In your [[MagiModel]], you can specify `reverse_related` which corresponds to reverse relations. `to_fields` will use these details to show links to reverse relations, either as a total number of items or a mini preview gallery. See below for how to implement either.

In both cases, `reverse_related` is a list of dictionaries. Each dictionary can contain:

| Field name | Default value | Details | Example |
|------------|---------------|---------|---------|
| `field_name` | Required | The name of the field in the `to_fields` dictionary of fields. It needs to be the same as the reverse relation (ManyToMany field name or value in `related_name`) | `cards` |
| `url` | `field_name` value | The URL prefix of the link to see all the related items | `cards` |
| `verbose_name` | `field_name` value | Shows up in the list of fields, as the title next to the icon | `_('Cards')` |
| `plural_verbose_name` | `verbose_name` value | (Only with total shown) Used in the sentence to say the total. If it contains `{total}`, it will be used as the full sentence, otherwise, it will be concatenated to the total. | `_('A total of {total} cards')` or `_('Cards')` |
| `filter_field_name` | item collection name | Will be used in the URL to see all the items. Example: `/users/?favorite_character=5` | `favorite_character` |
| `max_per_line` | 5 | (Only with mini gallery or list of links) How many items are displayed in the preview. `None` will show all items, which is generally not recommended. | |
| `allow_ajax_per_item` | True | (Only with mini gallery or list of links) Open an item's detail within a modal, or in a new tab? | |
| `allow_ajax_for_more` | True | Open the link to see all within a modal, or in a new tab? | |

### Show total

You need to store a cached total (See [[Use an internal cache for foreign keys in models]]). `

Example: An idol has cards. In the `card` model, there is a foreign key to `idol`. So in the details of the idol, we want to show the number of card the idol has and a link.

This is the end result we want:

![](https://i.imgur.com/BW2Kp7W.png)

And how to achieve it:

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    ...

    ############################################################
    # Reverse relations with totals

    reverse_related = (
        { 'field_name': 'cards', 'verbose_name': _('Cards') }),
        { 'field_name': 'fans', 'url': 'users', 'verbose_name': _('Fans'), 'filter_field_name': favorite_character' },
    )

    ############################################################
    # Cache totals

    _cache_total_fans_days = 2
    _cache_total_fans_last_update = models.DateTimeField(null=True)
    _cache_total_fans = models.PositiveIntegerField(null=True)
    to_cache_total_fans = lambda(_s): User.objects.filter(
        Q(preferences__favorite_character1=_s.id)
        | Q(preferences__favorite_character2=_s.id)
        | Q(preferences__favorite_character3=_s.id)
    ).count()

    _cache_total_cards_days = 2
    _cache_total_cards_last_update = models.DateTimeField(null=True)
    _cache_total_cards = models.PositiveIntegerField(null=True)
    to_cache_total_cards = lambda(_s): Card.objects.filter(idol=_s).count()

    ...
```

### Show a mini gallery or a list of links

You need to prefetch the items in your queryset.

Example: An idol has cards. In the `card` model, there is a foreign key to `idol`. So in the details of the idol, we want to show a mini gallery of the last few cards that got added, with a link to see all.

This is the end result we want:

![](https://i.imgur.com/A2pdiRp.png)

And how to achieve it:

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    ...

    ############################################################
    # Reverse relations

    reverse_related = (
        { 'field_name': 'cards', 'verbose_name': _('Cards') }),
    )
```

`${PROJECT}/magicollections.py`:
```python
class IdolCollection(MagiCollection):
    class ItemView(MagiCollection.ItemView):
        fields_prefetched_together = ['cards']
```

If you prefer one line per related item, use `prefetched` instead of `prefetched_together`:

![Prefetched one line per item](https://i.imgur.com/EsHm27d.png)

This method only works when the items are in a ManyToMany (ex: `cards` ManyToMany in `idol` model) or have a direct foreign key to the main item (ex: `idol` foreign key in `card` model).

If the relationship is not that clear, you can still show a mini gallery by providing a manual queryset within the model, like so:

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    ...

    ############################################################
    # Reverse relations

    reverse_related = (
        {
            'field_name': 'fans',
            'url': 'users',
            'verbose_name': _('Fans'),
            'filter_field_name': 'favorite_character',
            'max_per_line': 8,
            'allow_ajax_per_item': False,
        },
    )

    @property
    def fans(self):
        return User.objects.filter(
            Q(preferences__favorite_character1=self.id)
            | Q(preferences__favorite_character2=self.id)
            | Q(preferences__favorite_character3=self.id)
        ).select_related('preferences').order_by('-id')
```

`${PROJECT}/magicollections.py`:
```python
class IdolCollection(MagiCollection):
    class ItemView(MagiCollection.ItemView):
        def to_fields(self, item, prefetched_together=None, *args, **kwargs):
            if prefetched_together is None: prefetched_together = []
            prefetched_together += ['fans'] # <-----
            fields = super(IdolCollection.ItemView, self).to_fields(
                item, prefetched_together=prefetched_together, *args, **kwargs)
            return fields
```

##### 

# More complex example

```python
        def to_fields(self, item, extra_fields=None, exclude_fields=None, order=None, *args, **kwargs):
            if extra_fields is None: extra_fields = []
            if exclude_fields is None: exclude_fields = []
            if order is None: order = []
            # Add id field
            extra_fields.append(('id', {
                'verbose_name': _(u'ID'),
                'type': 'text',
                'value': item.id,
                'icon': 'id',
            }))
            # Add title field
            title = item.japanese_name if item.japanese_name else (item.name if item.name and get_language() != 'ja' else None)
            value = item.name if item.name and get_language() != 'ja' and title != item.name else None
            if title or value:
                extra_fields.append(('card_name', {
                    'verbose_name': _('Title'),
                    'type': 'title_text' if title and value else 'text',
                    'title': title,
                    'value': value or title,
                    'icon': 'id',
                }))

            # Add skill details
            if item.i_skill_type:
                extra_fields.append(('japanese_skill', {
                    'verbose_name': string_concat(_('Skill'), ' (', t['Japanese'], ')') if get_language() != 'ja' else _('Skill'),
                    'icon': item.skill_icon,
                    'type': 'title_text',
                    'title': mark_safe(u'{} <span class="text-muted">({})</span>'.format(item.japanese_skill_type, item.japanese_side_skill_type)
                                       if item.i_side_skill_type else item.japanese_skill_type),
                    'value': item.japanese_full_skill,
                }))
            # Add gacha and events
            if item.cached_event:
                extra_fields.append(('event', {
                    'verbose_name': u'{}: {}'.format(
                        _('Event'),
                        item.cached_event.japanese_name if get_language() == 'ja' else item.cached_event.name),
                    'icon': 'event',
                    'value': item.cached_event.image_url,
                    'type': 'image_link',
                    'link': item.cached_event.item_url,
                    'ajax_link': item.cached_event.ajax_item_url,
                    'link_text': item.cached_event.japanese_name if get_language() == 'ja' else item.cached_event.name,
                }))
            if item.cached_gacha:
                extra_fields.append(('gacha', {
                    'icon': 'max-bond',
                    'verbose_name': u'{}: {}'.format(
                        _('Gacha'),
                        item.cached_gacha.japanese_name if get_language() == 'ja' else item.cached_gacha.name),
                    'value': item.cached_gacha.image_url,
                    'type': 'image_link',
                    'link': item.cached_gacha.item_url,
                    'ajax_link': item.cached_gacha.ajax_item_url,
                    'link_text': item.cached_gacha.japanese_name if get_language() == 'ja' else item.cached_gacha.name,
                }))
            # Add images fields
            for image, verbose_name in [('image', _('Icon')), ('art', _('Art')), ('transparent', _('Transparent'))]:
                if getattr(item, image):
                    extra_fields.append((u'{}s'.format(image), {
                        'verbose_name': verbose_name,
                        'type': 'images',
                        'images': [{
                            'value': image_url,
                            'verbose_name': verbose_name,
                        } for image_url in [
                            getattr(item, u'{}_url'.format(image)),
                            getattr(item, u'{}_trained_url'.format(image)),
                        ] if image_url],
                        'icon': 'pictures',
                    }))
            # Add chibis
            if item.cached_chibis:
                extra_fields.append(('chibis', {
                    'icon': 'pictures',
                    'type': 'images',
                    'verbose_name': _('Chibi'),
                    'images': [{
                        'value': chibi.image_url,
                        'verbose_name': _('Chibi'),
                    } for chibi in item.cached_chibis],
                }))

            # Exclude fields
            if exclude_fields == 1:
                exclude_fields = []
            else:
                exclude_fields += [
                    'name', 'japanese_name', 'skill_name', 'i_side_skill_type',
                    'image_trained', 'art', 'art_trained', 'transparent', 'transparent_trained',
                    'performance_min', 'performance_max', 'performance_trained_max',
                    'technique_min', 'technique_max', 'technique_trained_max',
                    'visual_min', 'visual_max', 'visual_trained_max',
                    'i_skill_note_type', 'skill_stamina', 'skill_duration',
                    'skill_percentage', 'skill_alt_percentage', 'i_skill_special',
                ] + (['versions', 'skill_type'] if get_language() == 'ja' else [])
            # Order
            if not order:
                order = [
                    'id', 'card_name', 'member', 'rarity', 'attribute', 'versions', 'is_promo', 'release_date',
                    'japanese_skill_name', 'skill_type', 'japanese_skill',
                    'gacha', 'images', 'arts', 'transparents',
                ]

            fields = super(CardCollection.ItemView, self).to_fields(item, *args, extra_fields=extra_fields, exclude_fields=exclude_fields, order=order, **kwargs)
            # Modify existing fields
            # skill name
            setSubField(fields, 'japanese_skill_name', key='verbose_name', value=_('Skill name'))
            setSubField(fields, 'japanese_skill_name', key='icon', value='skill')
            if item.skill_name:
                setSubField(fields, 'japanese_skill_name', key='type', value='title_text')
                setSubField(fields, 'japanese_skill_name', key='title', value=item.japanese_skill_name)
                setSubField(fields, 'japanese_skill_name', key='value', value=item.skill_name)
            # skill details
            setSubField(fields, 'skill_type', key='type', value='title_text')
            setSubField(fields, 'skill_type', key='title',
                        value=lambda k: mark_safe(u'{} <span class="text-muted">({})</span>'.format(item.t_skill_type, item.t_side_skill_type)
                        if item.i_side_skill_type else item.t_skill_type))
            setSubField(fields, 'skill_type', key='value', value=item.full_skill)
            setSubField(fields, 'skill_type', key='icon', value=lambda k: item.skill_icon)
            return fields
```

# → Next: [[Single pages]]
