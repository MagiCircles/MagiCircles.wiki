*↑ Parent: [[MagiModel utils]]*

*← Previous: [[Use an internal cache for foreign keys in models]]*

Within your model, you may set the following properties in order to customize your view without having to change the HTML yourself.

To set per view, when available, add `_in_list` for List view and `_item` for Item View at the end of the key. For example, `html_attributes` becomes `html_attributes_in_list`.

| Key | Description | Example | Set per view |
|-----|-------------|---------|--------------|
| `display_name` | When `show_items_names` is set to True in list view, the displayed name can be set using this property | `property(lambda _s: u'{} - 3'.format(_s.t_name))` | `display_name_in_list`<br>`display_name_item` |
| `top_image` | The image URL to display on top of the details of an item view or in list view | ```property(lambda _s: _s.image_url or staticImageURL('defaults/song.png'))``` | `top_image_list`<br>`top_image_item` |
| `top_image_hd` | HD version of the `top_image`, loads in Javascript based on screen size + is used as a link to open full image in new tab | ` property(lambda _s: _s.art_2x_url if _s.art_2x else _s.art_original_url)`. Already defaults to `image_2x_url` if it's in the model (see "2x images" in [[MagiModel images]]) | `top_image_item_hd` | 
| `top_html` | By default, on top of the details of an item view or in list view, the items images will be displayed, or their name otherwise. This allows you to replace this with your own HTML | ```property(lambda _s: markSafeFormat(u'<b>{}%</b><br><i>{}</i>', _s.stat, _s.t_name))``` | `top_html_list`<br>`top_html_item` |
| `html_attributes` | Dict of HTML attributes to add to the HTML element of an item in a list | `{ 'width': '500px' }` | `html_attributes_in_list`<br>`html_attributes_item` |
| `share_image` | When someone shares the page on social media, an image preview shows up. It can be changed with this. | ```property(lambda _s: _s.idolized_image or _s.normal_image)``` | `share_image_in_list` |
| `display_item_url` | URL to link to item (mostly used in list view). It will only replace it in this context of displaying it. To change the URL everywhere, use [`get_item_url`](https://github.com/MagiCircles/MagiCircles/wiki/MagiModel-utils/) | ```property(lambda _s: u'/other_url?id={}'.format(_s.id))``` | |
| `display_ajax _item_url` | Same as `display_item_url` but for Ajax URL (opened in modal for example) | |

# → Next: [[Events]]