*↑ Parent: [[References]]*

*← Previous: [[Abstract collections]]*

What AutoForm and MagiForm provide that differ from regular [Django forms](https://docs.djangoproject.com/en/1.7/topics/forms/):

- Will show the correct date picker for date fields
- Will replace any empty string with None for better database consistency
- Will use the provided choices for `c_` fields and save values in CSV (See [[Store comma separated values]])
- Will use soft choices to show the correct widget (See [[Check choices at form level instead of model level]])
- In add view, if the [[MagiCollection settings in Add view]] `unique_per_owner` is `True`, will first check that the unique item exists and if it does will redirect to the edit view
- If `max_per_user`, `max_per_user_per_day`, `max_per_user_per_hour` or `max_per_user_per_minute` is provided in [[MagiCollection settings in Add view]], will throw an error when user try to add more
- Set initial values from `GET` if the field is in 'allow_initial_in_get'
- Make CSV values with choices use a CheckboxSelectMultiple widget (See [[Store comma separated values]])
- Add fields for d_ dict choices (See [[Store dictionaries]])
- Add an help text to fields that allow Markdown (See [[Store Markdown texts]])
- Add buttons to add/edit sub items (See SubItemCollection in [[MagiCollection settings]])
- Will use TinyPNG to optimize images in `tinypng_on_save` and will use settings specified in models
- and more

### Settings in Meta

In Meta, you may provide the following settings:

| Name | Description |
|------|-------------|
| `optional_fields` | Makes the list of fields optional, regardless of db field  |
| `all_optional` | Makes all the fields optional, regardless of db field |
| `required_fields` | Makes the list of fields required, regardless of db field |
| `hidden_fields` | Transforms any field to use a hidden widget. The field will still be part of the form, but not visible to the user. |
| `hidden_foreign_keys` | Transforms any foreign key to use hidden widget and will only check for validity with the queryset when the form is submitted, which helps optimize page loading by limiting queries |
| `allow_initial_in_get` | Allows the initial value to be specified in `GET` |
| `date_times` | A dictionary of times to set by default for date time fields. |
| `d_save_falsy_values_for_key` | By default, if a value of a dict is falsy, it doesn't get saved in the dictionary. This can be overridden by specifying a dictionary of field name -> list of values for which a falsy value can be saved. |
| `tinypng_on_save` | By default, images are not processed when the form is saved. See [[MagiModel images and files]]. In some cases, you may want to compress images as the form is saved, and only save the compressed version (the original version will be lost). This is a list of field name. This feature is generally not recommended. |

### Settings in MagiForm

In MagiForm, you may provide the following settings:

| Name | Description | Default |
|------|-------------|---------|
| `form_title` | Value of the `h1` at the top of the form | value of h1 title (see [[Page titles and descriptions]]) |
| `form_icon` | Icon to display near the `h1` at the top of the form (see [[Page titles and descriptions]]) | None |
| `form_image` | Image to display near the `h1` at the top of the form (see [[Page titles and descriptions]]) | value of `h1_page_title_image` |
| `action_url` | URL to go to when the form is submitted. | Current page |
| `beforefields` | Will be displayed before the form fields | None |
| `afterfields` | Will be displayed after the form fields | None |
| `beforeform` | Will be displayed before the form | None |
| `afterform` | Will be displayed after the form | None |
| `otherbuttons` | Will be displayed next to the button to submit | None |
| `submit_title` | String on the button to submit | Apply changes |

### FormShowMore

When setting `show_more` in your form, you can instantiate a `FormShowMore` with the following settings:

| Name | Description | Default |
|------|-------------|---------|
| `cutoff` | Name of the first field in the portion of the form that will get hidden | Required |
| `including_cutoff` | Should the cutoff field be hidden as well? | False |
| `until` | Name of the field at the end of the portion of the form that will get hidden (never included) | Hide all remaining fields |
| `message_more` | Message displayed in the button to show the hidden fields | "More" |
| `message_less` | Message displayed in the button to hide again the fields that were shown | "Less" |
| `check_values` | By default, if any of the field in the portion contains a value, the portion will be shown (button to hide still available). Set to False to hide anyway. | True |

*Note: an `including_until` variable exists but it doesn't work at the moment. Pull requests to fix this bug welcome.*

### Available utils

When providing your own form, in addition to what [Django forms](https://docs.djangoproject.com/en/1.7/topics/forms/) already provide, you have access to:

| Name | Set | Description |
|------|-----|-------------|
| `request` | From init | The current (Django request)[https://docs.djangoproject.com/en/1.7/ref/request-response/] |
| `collection` | From init | The MagiCollection object you're adding/editing (may be `None` if used outside of the context of MagiCollection) |
| `form_type` | From init `type` | See [[Item types]] |
| `ajax` | From init | Is the form loaded in an ajax page? |
| `allow_next` | From init | When set to `True`, some hidden fields will be added to specify the redirection URL. The logic of redirection is not handled in the form, so if you're using MagiForm outside of the context of a MagiCollection, you'll need to perform the redirection yourself using `form.cleaned_data.get('next', None)` |
| `is_creating` | Auto | Is the form being used to edit or create? When `is_creating` is `False` and the form is not a `MagiFiltersForm`, you may access `self.instance` |
| `is_translate_form` | When using to_translate_form_class | Is the form an edit form to edit translations? |
| `is_reported` | Auto | Has this edit form been opened in the context of a report? |
| `sub_collections` | Auto | Details about the sub collections that depend on this main collection |

The following methods are available:

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| `reorder_fields` | Can be called in `__init__` after dynamically adding fields to re-order the fields. | order=[] (list of field names), insert_after=None, insert_before=None, insert_instead=None, insert_at=None, insert_at_instead=None, insert_at_from_last=None, insert_at_from_last_instead=None | None |

# ℹ︎ See also: [[MagiForm]]

# → Next: [[MagiFiltersForm settings]]