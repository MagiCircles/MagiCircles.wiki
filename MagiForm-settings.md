*↑ Parent: [[References]]*

*← Previous: [[Abstract models]]*

What AutoForm and MagiForm provide that differ from regular [Django forms](https://docs.djangoproject.com/en/1.7/topics/forms/):

- Will show the correct date picker for date fields
- Will replace any empty string with None for better database consistency
- Will use tinypng to optimize images and will use settings specified in models
- Will use the provided choices for `c_` fields and save values in CSV (See [[Store comma separated values]])
- Will use soft choices to show the correct widget (See [[Check choices at form level instead of model level]])
- In add view, if the [[MagiCollection settings in Add view]] `unique_per_owner` is `True`, will first check that the unique item exists and if it does will redirect to the edit view
- If `max_per_user`, `max_per_user_per_day`, `max_per_user_per_hour` or `max_per_user_per_minute` is provided in [[MagiCollection settings in Add view]], will throw an error when user try to add more

In Meta, you may provide the following settings:

| Name | Description |
|------|-------------|
| `optional_fields` | Makes the given fields optional, regardless of db field |
| `save_owner_on_creation` | Saves the field `owner` using the authenticated user |
| `hidden_fields` | Transforms any field to use a hidden widget. The field will still be part of the form, but not visible to the user. |
| `hidden_foreign_keys` | Transforms any foreign key to use hidden widget and will only check for validity with the queryset when the form is submitted, which helps optimize page loading by limiting queries |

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

The following methods are available:

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| `reorder_fields` | Can be called in `__init__` after dynamically adding fields to re-order the fields. | list of field names | None |

# ℹ︎ See also: [[MagiForm]]

# → Next: [[MagiFiltersForm settings]]