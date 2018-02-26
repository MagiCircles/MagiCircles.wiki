*↑ Parent: [[Collections]]*

*← Previous: [[MagiFiltersForm]]*

![](https://i.imgur.com/1cxcweW.png)

`MagiFields` is a class planned to be developed in the future, allowing you to customize fields based view. The plan is to make it very similar to how you customize forms in Django.

At the moment, the feature is not developed yet.

For now, you can configure your fields using the `to_fields` method.

# to_fields method

`to_fields` is a method in collections. It can also be overrided per view for ItemView and ListView.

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
        - optional: icon, image, link, link_text, ajax_link, images
    - Available types:
        - text
        - title_text (needs 'title')
        - text_annotation (needs 'annotation', which corresponds to a small, grey text under the main text)
        - image (needs images with 'value', 'ajax_link')
        - images
        - bool
        - list ('value' becomes a lit of values)
        - link (needs 'link_text')
        - image_link (needs 'link', 'link_text')
        - images_links (needs images with 'value', 'ajax_link', 'link', 'link_text')
        - button (needs 'link_text')
        - text_with_link (needs 'link' and 'link_text', will show a 'View all' button)
        - timezone_datetime (needs 'ago' and 'timezones' list. can be 'local')
        - long_text
        - html
- Default
    - Will automatically guess what should be displayed from the model fields and `reverse`  in the model if specified.

You may override it in both the collection and the views. As long as you call the super, both logics will be called.

In ListView, if you want to separate functions called for ordering or table by using `ordering_fields` and `table_fields`. The default behavior for these 2 functions is to call `to_fields`.

In ListView, when ordering is specified:

![](http://i.imgur.com/z1ei25k.png)

In ItemView, when using the default template:

![](http://i.imgur.com/ikMoXCq.png)

In ListView, when `display_style` is `table`:

![](https://i.imgur.com/UFuEOyd.png)

# → Next: [[Single pages]]
