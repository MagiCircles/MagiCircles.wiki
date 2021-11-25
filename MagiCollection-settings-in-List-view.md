*↑ Parent: [[MagiCollection settings]]*

*← Previous: [[MagiCollection settings in All views]]*

![](http://i.imgur.com/p2O8Dh1.png)
![](http://i.imgur.com/E1lrmtc.png)

List view for a staff member will hide all the staff buttons by default and you can show them using the bottom left button.

![](http://i.imgur.com/Y7uVbFb.png)

If the default template is used, it will show either the `image` in the instance or its `name`. You may also provide `top_image` or `top_image_list` in your model.

- List views contain the following settings (can be overriden):

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| filter_form | Django form that will appear on the right side panel and allow people to search / filter. It's recommended to make it inherit from [[MagiFiltersForm]]. | None (no side bar) | [Example](https://gist.github.com/db0company/819ec1900fb207f865be69b92ce62c8e#file-magicirclesexamples-py-L8) |
| ajax_pagination_callback | The name of a javascript function to call everytime a new page loads (including the first time) | None | "updateCards" (See [Example](https://gist.github.com/db0company/b9fde532eafb333beb57ab7903e69749#file-magicirclesexamples-js-L1)) |
| alt_views | See ⎡[[Alt views]]⎦. | [] | |
| auto_reloader | Should items be automatically reloaded when there is a change in ajax? (for example, when an item is edited through a modal within the same page) | True | |
| display_style | Choice between `rows` and `table`. Some features are not available in `table`, so you should prefer `rows` when possible. | `rows` | |
| display_style_table_fields | When `display_style` is `table`, provide the list of fields displayed in the table | ['image', 'name'] | |
| item_buttons_classes | Classes used for the buttons under items. Can be specified in collection. | Value from collection | |
| item_template | Path of the HTML template in `${PROJECT}/templates/items/` to display the item (without `.html`). If you don't want to use the default one, it's highly recommended to use the standard name for custom templates. To do so, use `custom_item_template` in `magi.utils`. | "default_item _in_list" | "cardDetails" |
| item_padding | Padding (in px) around the item, only applied when using the default template. You can specify 1 number (same padding all around), a tuple of 2 numbers (vertical and horizontal padding) or 4 numbers (top, right, bottom, left). | 20 | |
| before_template | Name of a template to include between the title (if shown) and the add buttons (if any) and results (without `.html`) | None | "include/beforeCards" |
| after_template | Name of a template to include at the end of the list, when the last page loads (without `.html`), if you provide something in `extra_context` for this template, first check `if context['is_last_page']: ...` | None | "include/afterCards" |
| no_result_template | Name of a template to show if there's no results to show, otherwise it will just show "No result" in a bootstrap `alert-info` | None | "include/cardsNoResult" |
| per_line | Number of elements displayed per line (1, 2, 3, 4, 6, 12), make sure it's aligned with the page_size or it'll look weird :s | 3 | |
| col_break | Minimum size of the column so when the screen is too small it only shows one per line, options are 'xs' (never breaks), 'sm' (= 768px), 'md' (= 992px), 'lg' (= 1200px)  | 'md' | |
| page_size | Number of items per page | 12 | |
| show_edit_button | Should a button to edit the item be displayed under the item (if the user has permissions to edit)? Set this to `False` is your template already includes a button to edit the item. | True | |
| show_item_buttons_as_icons | When buttons are enabled (edit, report, collectible, ...), should the buttons be displayed as icons or as full width buttons? | False | |
| show_items_names | If the default template is used, it will display a title under its image in an `h3` tag. The title can either be in `item.display_name_in_list` or `item.display_name` which you can set as a property in your model, or it will simply get the unicode representation of your model. | False | |
| authentication_required | Should the page be available only for authenticated users? | False | |
| distinct | When retrieving the items from the database, should the query include a `distinct`? ⚠️ Makes the page much slower, only use if you cannot guarantee that items will only appear once. You should always use distinct when filtering through a nested lookup with many to many fields. | False | |
| add_button_subtitle | A button to add an item will be displayed on top of the page, with a subtitle. | _('Become a contributor to help us fill the database') | _('Share your adventures!') |
| show_title | Should a title be displayed on top of the page? If set to `True`, the title will be the `plural_title` in the collection. | False | |
| full_width | By default, the page will be in a bootstrap container, which will limit its width to a maximum, depending on the screen size. You may change this to `True` to always get the full width | False | |
| show_relevant_fields_on_ordering | By default, when an `ordering` is specified in the search bar, the specified ordering field will be displayed under each item (see ⎡[[MagiFields]]⎦). | True | |
| hide_sidebar | By default, the side bar will be open when you open the page. You may leave it close by default, but keep in mind that it's very unlikely that your users will find it by themselves. | False | |
| filter_cuteform | See ⎡[[CuteForm]]⎦. Can be specified in collection. | | |
| default_ordering | String name of a field (only one) | '-creation' | 'level' |
| show_collect_button | Should button(s) to add a collectible to your collection be displayed under each item? When multiple collectible exist, you may provide a dictionary of { collectibleCollectionName: boolean }. Can be specified in collection. | Value from collection |
| show_edit_button | Should the edit button under each item be displayed? (Note: will not be displayed regardless of this setting if the edit view is disabled or the current user doesn't have permissions.) Can be specified in collection. | Value from collection | |
| show_edit_button_superuser_only | If the edit button under each item is available for staff only, should it be shown for super users only? Note: it doesn't prevent staff to go to the edit page themselves if they have permission. Can be specified in collection. | Value from collection | |
| show_item_buttons | Let MagiCircles display the buttons under each items automatically? Set to False if you'd like to insert the buttons yourself. To insert the buttons anywhere in your item template, use `{% include 'include/below_item.html' with buttons_only=True show_item_buttons=True %}`. Can be specified in collection. | Value from collection | |
| show_item_buttons_as_icons | Should only icons be displayed in buttons under each items? False = also shows text. Can be specified in collection. | Value from collection | |
| show_item_buttons_in_one_line | Show butons under each item in one line? False = displays buttons each under the other. Can be specified in collection. | Value from collection | |
| show_report_button | Should the report button be displayed under each item? Note: Will not be displayed regardless of this setting if the item is not reportable or reports are disabled globally. Can be specified in collection. If you're searching for a way to disable reports, use `reportable` in [[MagiCollection settings]]. | Value from collection | |
| top_buttons_classes | Classes used for the top buttons. | `['btn', 'btn-lg', 'btn-block', 'btn-main']` | |
| show_section_header_on_change | The list will be divided by section using this field name as the section headers. For example, idols can be divided by "unit", and the unit name will be displayed as the section header. It's important to make sure the default ordering matches that field | None (no sections) | 't_unit_name' |

See also: [[MagiCollection settings in All views]].

- List views contain the following methods (can be overriden):

| Name | Description | Parameters | Return value | Default |
|------|-------------|------------|--------------|---------|
| get_page_title | See [[Page titles and descriptions]] | | Translated string | `{plural_title} list` Ex: "Cards list" |
| get_h1_title | See [[Page titles and descriptions]] | request, context, view=None, preset=None | list of dict,  dict | See [[Page titles and descriptions]] |
| get_clear_url | URL to go to when button to clear is clicked (See [[MagiFiltersForm]]) | request | string | Value of `get_list_url` with `view` set |
| buttons_per_item | Used to display buttons below item. Any new dictionary within the returned dictionary of buttons must contain the following keys: show, has_permissions, title, url, classes and may contain icon, image, url, open_in_new_window, ajax_url, ajax_title. Can be specified in collection. | request, context, item | Dictionary of dictionary | Method from collection will be called |
| table_fields_headers | When `display_style` is `table`, provide a list of headers at the top of the table. | fields, view=None | List of pairs (name, verbose_name) | Will get them from the models verbose_names and make them from the field name otherwise (overall_max -> Overall max) |
| table_fields_headers_sections | When `display_style` is `table`, allows to use colspans in table headers and have 2 layers of headers if needed | view=None | List of tuple (name, verbose_name, colspan) | [] |
| foreach_item | Function called for all the elements about to be displayed, that takes the item position, the item and the context ([example](https://gist.github.com/db0company/819ec1900fb207f865be69b92ce62c8e#file-magicirclesexamples-py-L23)). If you can, provide a property inside the model's class instead, to avoid an extra loop. | index, item, context | None | None |
| show_add_button | Should a button be displayed at the beginning to let users add new items (if they have the permission to do so)? | request | Boolean | returns `True` |
| to_fields | See ⎡[[MagiFields]]⎦ |
| ordering_fields | See ⎡[[MagiFields]]⎦ |
| table_fields | See ⎡[[MagiFields]]⎦ |
| top_buttons | Will be called to display buttons at the beginning of the list view. Any new dictionary within the returned dictionary of buttons must contain the following keys: show, has_permissions, url, classes, title and may contain ajax_url, open_in_new_window, icon, image, subtitle | request, context | Dictionary of dictionary | Will automatically determine which add buttons should be displayed. |

See also: [[MagiCollection methods in All views|MagiCollection settings in All views]].

- List views provide the following methods (not meant to be overriden):

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| plain_default_ordering | Transforms the `default_ordering` of the list view into a simple string, without the reverse setting and extra options. Example: `'-level,id'` becomes `'level'`. Used as the pre-selected value in the filter form. | None | string |

See also: [[MagiCollection methods in All views|MagiCollection settings in All views]].

- If you provide your own template for `item_template`, the context will contain the following:

WIP

# ℹ︎ See also: [[Views]]

# → Next: [[MagiCollection settings in Item view]]