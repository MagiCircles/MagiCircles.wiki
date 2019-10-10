*↑ Parent: [[MagiCollection settings]]*

*← Previous: [[MagiCollection settings in List view]]*

![](http://i.imgur.com/mObTPc4.png)
![](http://i.imgur.com/19bYwFm.png)
![](http://i.imgur.com/REkJzTT.png)

- Item views contain the following settings (can be overriden):

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| item_buttons_classes | Classes used for the buttons under items. Can be specified in collection. | Value from collection | |
| template | Path of the HTML template in `${PROJECT}/templates/items/` to display the item (without `.html`). By default, will use the defaut view with the image on top and the list of fields below it. See ⎡[[MagiFields]]⎦ for more details about the `default` template. If you don't want to use the default one, it's highly recommended to use the standard name for custom templates. To do so, use `custom_item_template` in `magi.utils`. | "default" | "cardItem" |
| item_padding | Padding (in px) around the item, only applied when using the default template. You can specify 1 number (same padding all around), a tuple of 2 numbers (vertical and horizontal padding) or 4 numbers (top, right, bottom, left). | 20 | |
| top_illustration | If the `default` template is used, it will show either the `image` in the object or its name. You may display something else by specifying the path of a HTML template (full path in template folder), without `.html`. In your model, you may also provide `top_image` or `top_image_item` which will be used in the default item view. | None | `include/topCard` |
| show_edit_button | Should a button to edit the item be displayed under the item (if the user has permissions to edit)? Set this to `False` is your template already includes a button to edit the item. | True | |
| comments_enabled | Should we display a comment section below the item? | True | |
| share_enabled | Should we display share buttons below the item (only with default template)? | True | |
| full_width | By default, the page will be in a bootstrap container, which will limit its width to a maximum, depending on the screen size. You may change this to `True` to always get the full width | False | |

See also: [[MagiCollection settings in All views]].

- Item views contain the following methods (can be overriden):

| Name | Description | Parameters | Return value | Default |
|------|-------------|------------|--------------|---------|
| get_page_title | See [[Page titles and descriptions]] | item=None | Translated string | unicode of item |
| get_h1_title | See [[Page titles and descriptions]] | request, context, item | list of dict, dict | See [[Page titles and descriptions]] |
| share_image | Image used when the URL is shared on social media | context, item | image URL | `http_image_url` in item or value of `share_image` for the collection |
| buttons_per_item | Used to display buttons below item. Any new dictionary within the returned dictionary of buttons must contain the following keys: show, has_permissions, title, url, classes and may contain icon, image, url, open_in_new_window, ajax_url, ajax_title. Can be specified in collection. | request, context, item | Dictionary of dictionary | Method from collection will be called |
| get_item | How is the item retrieved using the `pk` (=id) provided in the URL? For example, in the URL `/card/12/super-rare-lily/`, `pk` will be `12` | request, pk (in URL) | a dictionary that will be used with the queryset to get a single item | `{ 'pk': pk }` |
| reverse_url | Allows you to have URLs with just a string and find the item with thout, instead of the id. For example, the default URL of a profile is `/user/1/db0/`, but with this, you can make `/user/db0/` and still be able to retrieve the corresponding user, without knowing its id. | string (text in URL, for example if the URL is `/user/tom/`, this will be `'tom'`) | a dictionary that will be used with the queryset to get a single item | None |
| to_fields | See ⎡[[MagiFields]]⎦ |

See also: [[MagiCollection methods in All views|MagiCollection settings in All views]].

- If you provide your own template for `template`, the context will contain the following:

WIP

# ℹ︎ See also: [[Views]]

# → Next: [[MagiCollection settings in Add view]]

