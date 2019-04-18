*↑ Parent: [[MagiCollection settings]]*

*← Previous: [[MagiCollection settings in Add view]]*

![](http://i.imgur.com/oaSXXyj.png)

- Edit views contain the following settings (can be overriden):

| Key | Value | Default | Example |
|-----|-------|---------|---------|
| after_template | Name of a template to include after the form | None | "include/afterAddCard" |
| allow_delete | Should we show a button to delete the item as well? | False | |
| back_to_list_button | Should we display a button to go back to the list view at the end of the form? | True | |
| form_class | Form class to edit an item. Can be a method (see below). Can be specified in collection. | AutoForm | | filter_cuteform | See ⎡[[CuteForm]]⎦. Can be specified in collection. | | |
| multipart | Should the HTML form allow multipart (uploaded files)? Can be specified in collection. | False | |
| otherbuttons_template | Template path (without `.html`) for extra buttons at the end of the form | None | "include/cardsExtraButtons" |
| savem2m | Should we call save_m2m to save the manytomany items after saving this model? | False | |

See also: [[MagiCollection settings in All views]].

- Edit views contain the following methods (can be overriden):

| Name | Description | Parameters | Return value | Default |
|------|-------------|------------|--------------|---------|
| after_save | Function called after the form is saved. <ul><li>Not called after an item is deleted, for that, call `before_delete`</li><li>Not recommended, override `save` in your form instead</li></ul> | request, instance, type=None | instance | Just returns the instance |
| before_delete | Function called before the item gets deleted. | request, instance, ajax | None | Nothing |
| before_save | Function called before the form is saved.<ul><li>Not called before an item is deleted, for that, call `before_delete`</li><li>Not recommended, override `save` in your form instead</li></ul> | request, instance, type=None | instance | Just returns the instance |
| form_class | Form class to edit an item. Doesn't have to be a method (see above). Can be specified in collection. | request, context | A form class | AutoForm |
| get_item | How is the item retrieved using the `pk` (=id) provided in the URL? For example, in the URL `/card/edit/12/`, `pk` will be `12` | request, pk (in URL) | a dictionary that will be used with the queryset to get a single item | `{ 'pk': pk }` |
| redirect_after_delete | Where should the user be redirected after the item has been deleted successfully? | request, item, ajax | URL to redirect to | Redirect to the list view |
| redirect_after_edit | Where should the user be redirected after the item has been edited successfully? | request, item, ajax | URL to redirect to | Redirect to the item view of the item that has been edited if the item view is enabled, otherwise to the list view |

See also: [[MagiCollection methods in All views|MagiCollection settings in All views]].

# ℹ︎ See also: [[Views]]

# → Next: [[Account collection settings]]

