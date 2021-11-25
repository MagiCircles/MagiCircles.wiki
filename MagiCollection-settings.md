*↑ Parent: [[References]]*

*← Previous: [[Website settings]]*

# ℹ︎ See also: [[MagiCollection]]

See details of MainItemCollection and SubItemCollection at the end of this page.

## MagiCollection

- Required settings:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| queryset | Queryset to get the items, don't forget to use `select_related` when you always use fields in foreign key (or use a cache in model). | *required* | models.Card.objects.all() |

- Highly recommended settings:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| plural_title | Localized title for multiple items, visible for website's users | Capitalized key + 's' | _('Cards') |
| title | Localized title for one item, visible for website's users  | Capitalized key | _('Card') |

- Other available settings:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| enabled | Is the collection enabled? When not, it won't be initialized at all and won't be available when getting a collection by name. | True | |
| filter_cuteform | See ⎡[[CuteForm]]⎦. Can be overridden in ListView, AddView and EditView. | | |
| form_class | Form class to add / edit an item. Can be a method (see below). Can be overridden per view. | AutoForm | IdolForm |
| icon | String name of a [[flaticon]] that illustrates the collection (used in navbar) | None | 'album' |
| image | Path to image that illustrates the collection (used in navbar + when adding/editing items + when share_image not available) | None | 'card.png' |
| item_buttons_classes | Only used in ListView and ItemView. Classes used for the buttons under items. Can be overridden in ItemView and ListView. | ['btn', 'btn-secondary', 'btn-lines'] | |
| multipart | Are Add/Edit forms multipart (ie contain files upload)? Can be overridden per view. |
| name | Name of the collection, unique | Lowercased name of the class without `collection` | 'card' |
| navbar_link | Should a link to the list view of this collection appear in the nav bar? | True | |
| navbar_link_list | Name of the nav bar list (See ⎡[[Configuring the navbar]]⎦) in which the link is going to appear | None | 'more' |
| navbar_link_list_divider_after | When `navbar_link_list` is specific, whould display a divider after the button? | False | |
| navbar_link_list_divider_before | When `navbar_link_list` is specific, whould display a divider before the button? | False | |
| navbar_link_title | When `navbar_link` is True, title displayed as a button | Value of plural_title | _('Friends') |
| plural_name | Multiple items string, used in URLs | key + 's' | 'cards' |
| report_allow_edit | Should staff members be allowed to delete a reported item? Otherwise, only administrators will be able to. | True | |
| report_allow_edit | Should staff members be allowed to edit a reported item? Otherwise, only administrators will be able to. | True | |
| report_delete_templates | A dictionary of reasons why a reported item should be deleted. The key is a short title for the reason, and the value is a fully detailed message that will be sent to the owner when the item gets deleted. Both shouldn't be localized. | {} | ```{ 'Illegal content': 'Something you shared in this activity was illegal so it has been edited.' }```|
| report_edit_templates | A dictionary of reasons why a reported item should be edited. The key is a short title for the reason, and the value is a fully detailed message that will be sent to the owner when the item gets edited. Both shouldn't be localized. | {} | ```{ 'Illegal content': 'Something you shared in this activity was illegal so it has been edited.' }```|
| reportable | When the `ReportCollection` is enabled and this is set to `True`, items can be reported. Staff will then be able to review reports and ignore, edit the item or delete it if necessary. | True | |
| share_image | Path to image people can see when they share the pages of this collection on social media, can be a callable that takes (collection, view, item=None). Can be overridden per view. | Value of image | 'sample_screenshot.png' |
| show_collect_button | Should button(s) to add a collectible to your collection be displayed under each item? When multiple collectible exist, you may provide a dictionary of { collectibleCollectionName: boolean }. Can be overridden in ItemView and ListView. | True |
| show_edit_button | Should the edit button under each item be displayed? (Note: will not be displayed regardless of this setting if the edit view is disabled or the current user doesn't have permissions.) Can be overridden in ItemView and ListView. | True | |
| show_edit_button_superuser_only | If the edit button under each item is available for staff only, should it be shown for super users only? Note: it doesn't prevent staff to go to the edit page themselves if they have permission. Can be overridden in ItemView and ListView. | False | |
| show_item_buttons | Let MagiCircles display the buttons under each items automatically? Set to False if you'd like to insert the buttons yourself. To insert the buttons anywhere in your item template, use `{% include 'include/below_item.html' with buttons_only=True show_item_buttons=True %}`. Can be overridden in ItemView and ListView. | True | |
| show_item_buttons_as_icons | Should only icons be displayed in buttons under each items? False = also shows text. Can be overridden in ItemView and ListView. | False | |
| show_item_buttons_in_one_line | Show butons under each item in one line? False = displays buttons each under the other. Can be overridden in ItemView and ListView. | True | |
| show_report_button | Should the report button be displayed under each item? Note: Will not be displayed regardless of this setting if the item is not reportable or reports are disabled globally. Can be overridden in ItemView and ListView. | True | |
| types | See ⎡[[Item Types]]⎦ | | |
| add_sentence | Localized sentence you can use for a button to the AddView | 'Add card' | |
| edit_sentence | Localized sentence you can use for a button to the EditView | 'Edit card' | |

- All collections provide the following properties (not meant to be overridden):

| Name | Description |
|------|-------------|
| model_name | Name of the model, in lowercarse. For example: Card → card |
| all_views | A list that contains the list view, item view, add view and edit view |
| is_first_collection | Is this the first collection users get redirect to after creating their account? |

- All collections provide the following tools (not meant to be overridden):

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| get_add_url | Get the URL of the AddView for this collection | ajax=False, type=None | URL (string), example: `/cards/add/` or `/cards/add/rare/` (with type = `rare`) |
| get_list_url | Get the URL of the ListView for this collection | ajax=False | URL (string), example: `/cards/` |
| get_buttons_classes | Get classes to use for buttons | buttons_classes, request, context, item=None, size=None, block=None, color=None | List of strings |

- Available methods (can be overridden):

| Name | Description | Parameters | Return value | Default |
|------|-------------|------------|--------------|---------|
| get_parent_prefix | See [[Page titles and descriptions]] | request, context | Dict or None |
| get_title_prefixes | See [[Page titles and descriptions]] | request, context | List of dict |
| after_save | Called after saving a form, only for AddView and EditView. <ul><li>Not called after an item is deleted, for that, call `before_delete` in EditView.</li><li>Not recommended, override `save` in your form instead.</li><li>Can be overridden per view.</li></ul> | request, instance, type=None | instance | Just returns the instance as is |
| before_save | Called before saving a form, only for AddView and EditView. <ul><li>Not called before an item is deleted, for that, call `before_delete` in EditView.</li><li>Not recommended, override `save` in your form instead.</li><li>Can be overridden per view.</li></ul> | request, instance, type=None | instance | Just returns the instance as is |
| buttons_per_item | Used to display buttons below item, only for ItemView and ListView. Any new dictionary within the returned dictionary of buttons must contain the following keys: show, has_permissions, title, url, classes and may contain icon, image, url, open_in_new_window, ajax_url, ajax_title, extra_attributes. Can be overridden in ItemView and ListView. | view, request, context, item | Dictionary of dictionary | Will automatically determine and fill up buttons for collectibles, edit, report, translate. |
| form_class | Form class to add / edit an item. Doesn't have to be a method (see above). Can be overridden per view. | request, context | A form class | AutoForm |
| get_queryset | Queryset used to retrieve the item(s). Can be overridden per view. | queryset, parameters, request | Django queryset | The queryset given as parameters |
| to_fields | See ⎡[[MagiFields]]⎦ |

## MainItemCollection

- Not blockable or reportable
- HTML is allowed in Markdown (because only staff members can edit it)
- Staff status + 'manage_main_items' permission required to add/edit
- Delete is allowed

## SubItemCollection

- All of MainItemCollection specifications
- The list view is visible to all users, but only in the navbar for translators and database maintainers.
- The item view doesn't have comments.
- The add/edit view are only for translators and database maintainers.
- The form to edit the main item has direct links to add/edit sub items.

The following settings are only specific to SubItemCollection:

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| main_collection | Name of the main collection | Required (or main_collections) | `card` |
| main_collections | List of collection names | Required (or main_collection) | `['card', 'idol']` |
| main_fk | In the model class of the collection, what's the name of the foreign key that links to the main item? | value of main_collection | `main_card` |
| main_many2many | Is the relationship with the main item through a many to many? | False | |
| main_related | If the relationship with the main item is through a many to many, what's the related name? | value of `plural_name` | `singers` |

# ↓ Content

- [[All views|MagiCollection settings in All views]]
- [[List view|MagiCollection settings in List view]]
- [[Item view|MagiCollection settings in Item view]]
- [[Add view|MagiCollection settings in Add view]]
- [[Edit view|MagiCollection settings in Edit view]]
- [[Account collection settings]]

# ℹ︎ See also: [[Magicollection]]

# ℹ︎ See also: [[Views]]

# → Next: [[Abstract models]]
