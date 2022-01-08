*↑ Parent: [[Collections]]*

*← Previous: [[MagiFiltersForm]]*

![](https://i.imgur.com/1cxcweW.png)

Fields can be displayed in various places:

In ListView, when ordering is specified:

![](http://i.imgur.com/z1ei25k.png)

In ItemView, when using the default template:

![](http://i.imgur.com/ikMoXCq.png)

In ListView, when `display_style` is `table`:

![](https://i.imgur.com/UFuEOyd.png)

By default, MagiCircles will automatically display the value of the fields by checking their types, and you don't need to do anything.

Here's the list of supported types and how they'll look like automatically:

![Preview of all kinds of to_field](https://i.imgur.com/SVPuiHC.png)

# Customize the fields

If you'd like, you can customize fields using some simple variables in your views:

| Field name | Default | Can be specified | Details | Example |
|------------|---------|------------------|---------|---------|
| `fields_exclude` | [] | In view | Will not show those fields. | `['japanese_name']` |
| `fields_icons` | {} | In collection or view | Icons to be displayed on the left side of your fields, next to the fields names. See [[Flaticon]]. Dict values can be callables that take the item. | `{ 'name': 'id', 'height': 'measurements' }` |
| `fields_images` | {} | In collection or view | Image to be displayed on the left side of your fields, next to the fields names. Can be full URLs or relative names. Dict values can be callables that take the item. | `{ 'cards': 'cards.png' }` |
| `fields_order` | [] | In view | The order of the fields, how they'll be displayed. | `['name', 'birthday']` |
| `get_fields_order` | None | In view | Same as `fields_order` but a method that takes `item` as a parameter | |
| `fields_order_settings` | {} | In view | A bunch of options to re-order fields easily. See "newOrder" in [[Python Utils]]. | `{ 'insert_after': { 'first_name': ['last_name'] }` |
| `fields_preselected` | [] | In view | Will automatically preselect foreign keys in your model (ex: `idol` in `card`) and display a field with its image (if any) and link to see full details. | `['idol']` |
| `fields_prefetched` | [] | In view | Will prefetch reverse relations (ManyToMany or foreign key to item in other item) and display them, one field for each. Requires some setup, see [Reverse relations](#reverse-relations). | `['cards']` |
| `fields_prefetched_together` | [] | In view | Will prefetch reverse relations (ManyToMany or foreign key to item in other item) and display them in a mini gallery. Requires some setup, see [Reverse relations](#reverse-relations). | `['cards']` |
| `fields_extra` | [] | In view | If you need to display more fields that are not automatically retrieved from the model, you can specify them as a list of dictionaries. The details of the dictionary can be found below, under "Advanced fields customization" / "Return value" | |
| `get_extra_fields` | Returns [] | In view | Same as `fields_extra` but a method that takes `item` as a parameter. | |

Example:

`${PROJECT}/magicollections.py`:
```python
class IdolCollection(MagiCollection):
    fields_icons = {
        'name': 'id',
        'birthday': 'event',
    }
    fields_images = {
        'astrological_sign': 'astrology.png',
        'school': lambda _item: _item.school_image,
    }
    class ItemView(MagiCollection.ItemView):
        fields_exclude = [
            'homepage_banner',
        ]
        fields_preselected = [
            'voice_actress',
        ]
```

You can also customize how the value is displayed by providing `display_{field_name}` in your model.

`${PROJECT}/models.py`:
```python
from django.utils.formats import date_format

class Idol(MagiModel):
    birthday = models.DateField(_('Birthday'), null=True)
    display_birthday = property(lambda _s: date_format(_s.birthday, format='MONTH_DAY_FORMAT', use_l10n=True))
```

# Reverse relations and many to many

An item can be linked with multiple items in 2 ways:
- If other items have a foreign key to this item. Ex: Cards have an idol foreign key. So an idol is linked to multiple cards.
- If it contains a many to many field. Ex: A band contains members. So a band is linked to multiple members.

In both cases, you can automatically display the details of the linked items using `prefetched_together` or `prefetched`. See "Show a mini gallery or a list of links" below.

There are a bunch more options available for linked items. You can customize further how they are displayed, or even skip the prefetch and only show the total of items by caching it.

In your [[MagiModel]], you can specify a `reverse_related` dictionary. `to_fields` will use these details to show links to reverse relations, either as a total number of items or a mini preview gallery.

- [Show a mini gallery or a list of links](#show-a-mini-gallery-or-a-list-of-links)
- [Show total](#show-total)

In both cases, `reverse_related` is a list of dictionaries. Each dictionary can contain:

| Field name | Default value | Details | Example |
|------------|---------------|---------|---------|
| `field_name` | Required | The name of the field in the `to_fields` dictionary of fields. It needs to be the same as the reverse relation (ManyToMany field name or value in `related_name`) | `cards` |
| `url` | `field_name` value | The URL prefix of the link to see all the related items | `cards` |
| `verbose_name` | `field_name` value | Shows up in the list of fields, as the title next to the icon. Can be callable. | `_('Cards')` |
| `plural_verbose_name` | `verbose_name` value | (Only with total shown) Used in the sentence to say the total. If it contains `{total}`, it will be used as the full sentence, otherwise, it will be concatenated to the total. Can be callable | `_('A total of {total} cards')` or `_('Cards')` |
| `filter_field_name` | item collection name | Will be used in the URL to see all the items. Example: `/users/?favorite_character=5` | `favorite_character` |
| `max_per_line` | 5 | (Only with mini gallery or list of links) How many items are displayed in the preview. `None` will show all items, which is generally not recommended. | |
| `show_per_line` | 5 | (Only with mini gallery) Used when max_per_line is set to `None`. How many items are displayed per line. | |
| `allow_ajax_per_item` | True | (Only with mini gallery or list of links) Open an item's detail within a modal, or in a new tab? | |
| `allow_ajax_for_more` | True | Open the link to see all within a modal, or in a new tab? | |
| `to_preset` | None | Link to a preset to see all (See "Suggestions" in [[MagiFiltersForm]]). Can be a callable that takes the item as a parameter. | '4-stars' |
| `show_first` | False | Should the fields show up closer to the beginning of the fields or the end? | |

**Some settings can also be set within the concerned model.** For example, if we're trying to customize the item view of an Idol to show the cards of that idol, the settings above would be set in the `Idol` collection. The following settings, on the other hand, would be set within the `Card` model. They would be applied to any other collection displaying cards, not just `Idol`.

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| `icon_for_prefetched` | The flaticon to display on the left of the field. | `icon` set in the collection associated with this model, if any | `'cards'` |
| `image_for_prefetched` | The image to display on the left of the field. | `image` set in the collection associated with this model, if any | `'cards.png'` |
| `template_for_prefetched` | An HTML template that will be included to display the prefetched items. Items will be available in the `items` variable | Will display a list of link or images based on what was configured in `reverse_related` | `'list_of_cards.html'`<br>```<ul>{% for item in items %}<li>{{ item.t_name }}</li>{% endfor %}</ul>``` |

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
        { 'field_name': 'cards', 'verbose_name': _('Cards') },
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

# Navigation

If your items are ordered, you can add links to the next and previous items to ease navigation without having to go back to the list.

| Name | Parameters | Return value |
|------|------------|--------------|
| `extraFieldsNavigation` | item, extra_fields, to_order_field_value=None, field_name='order', starts_at=1, to_queryset=None, to_image=None, allow_more_than_1=True | None, updates extra_fields in place |

`to_queryset` takes `item`, `order_field_value` and `number_operation` (lambda that transforms the number, +1 or -1).

![Navigation example](https://i.imgur.com/vqub3hw.png)

`${PROJECT}/magicollections.py`:
```python
from magi.utils import extraFieldsNavigation

class EpisodeCollection(MainItemCollection):
    ...
    class ItemView(EpisodeCollection.ItemView):
        ...

        def get_extra_fields(self, item):
            extra_fields = super(EpisodeCollection.ItemView, self).get_extra_fields(item)
            extraFieldsNavigation(item, extra_fields)
            return extra_fields
```

# Advanced fields customization

If you need to add more logic to your fields, you can use the `to_fields` method.

`to_fields` is a method in collections. It can also be overrided per view for ItemView and ListView.

- Where is it called?
    - **ListView:** Will be called when `ordering` is specified to show the field(s) details, with `only_fields` in parameters. For example, if you order the list by level, the level is going to be displayed under the item, because it's very likely that you'll want to compare that between the items.
    - **ListView:** Will be called when `display_style` is `table`, with force_all_fields=True and only_fields = the value of `display_style_table_fields`.
    - **ItemView:** If you use the default template, it will show a table with all the fields returned by this function.
- Can it be overriden?
    - You may override this function, but you should always call its `super`.
- Parameters
    - `view, item, request=, to_dict=True, only_fields=[], icons={}, images={}, force_all_fields=False, order=[], extra_fields=[], exclude_fields=[], preselected=[], prefetched_together=[], prefetched=[]`
    - The same method in ItemView and ListView will take the same parameters except the view.
    - `item` is the item object, an instance of an `MagiModel`
    - `request` is the current request
    - `icons` is a dictionary of the icons associated with the fields
    - `images` is a dictionary of the images associated with the fields
    - (DEPRECATED SOON) `to_dict` will return a dict by default, otherwise a list or pair. Useful if you plan to change the order or insert items at certain positions.
    - `only_fields` if specified will ignore any other field
    - `force_all_Fields` will return empty fields when not finding fields data, should be coupled with `only_fields`
    - `order` lets you provide an ordering of the fields, all other fields will be added at the end
    - `extra_fields` lets you provide fields that can't be determined automatically from the model
    - `exclude_fields` will exclude the fields with the given name
    - `preselected` will assume a foreign key has been pre-selected and can safely be accessed and will display a preview and a link to open the item
    - `prefetched` and `prefetched_together` will assume a reverse relation has been prefetched and can safely be accessed and will display a preview of the items as a mini gallery or a list of links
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
        - image (needs 'value', 'ajax_link', optional 'not_new_window')
        - images (needs images as list of images, same options as image + 'attributes', dict of key-value for HTML customization)
        - bool
        - list ('value' becomes a lit of values, optional `inline` to True  to have the items in a cluster instead of one under the other)
        - list_links (needs 'links' with { 'link', 'value' and optional 'ajax_link', 'not_new_window'}, optional 'and_more' with { 'link', 'verbose_name' })
        - link (needs 'link_text', optional 'not_new_window')
        - image_link (needs 'link', 'link_text', optional 'not_new_window')
        - images_links (needs images with { 'value', 'link', 'link_text', optional 'ajax_link', optional 'not_new_window' }, optional 'and_more' with 'link' and 'verbose_name')
        - image_with_multiple_links (needs 'value', 'popover_title', 'links' with { 'value', 'verbose', optional 'not_new_window' }, optional 'background-size', )
        - button (needs 'link_text', optional 'not_new_window')
        - text_with_link (needs 'link' and 'link_text', will show a 'View all' button, optional 'not_new_window')
        - timezone_datetime (needs 'ago' and 'timezones' list. can be 'local')
        - long_text
       - alert (optional `alert_type`, `alert_flaticon`, `alert_button_link`, `alert_button_string`)
        - html
- Default
    - Will automatically guess what should be displayed from the model fields and `reverse`  in the model if specified (see above for full example).

You may override it in both the collection and the views. As long as you call the super, both logics will be called.

In ListView, if you want to separate functions called for ordering or table by using `ordering_fields` and `table_fields`. The default behavior for these 2 functions is to call `to_fields`.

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

# → Next: [[Single pages]]
