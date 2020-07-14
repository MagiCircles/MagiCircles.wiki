*↑ Parent: [[Utils]]*

## Within the model itself

All your models that inherit from `MagiModel` or `BaseMagiModel` provide the following class methods:

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| selector_to_owner | Django model query selector you can use to retrieve the User object that correspond to the owner of this instance. | None | String query selector (example: 'owner', 'account__owner', 'chapter__book__owner') |
| owner_ids | Get the list of ids of the fk_as_owner. For example, for a card that uses accounts as owner, it would return the list of account ids owned by the user. For the 'chapter__book__owner' case, it would return the list of chapters owned by the user. | user | List of ids |
| owner_collection | For example for account would return AccountCollection. | None | An instance of a MagiCollection or None |
| owners_queryset | Get the queryset that could get you the fk_as_owner (see owner_ids) | user | queryset |

All your models that inherit from `MagiModel` or `BaseMagiModel` provide the following methods:

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| is_owner | Is the user in parameters the owner of this instance? | user | True or False |

All your models that inherit from `MagiModel` (not `BaseMagiModel`) provide the following properties (not meant to be overriden):

| Key | Value | Example |
|-----|-------|---------|
| `collection` | Associated MagiCollection object (retrieved using the `collection_name`) | Instance of IdolCollection |
| `collection_title` | MagiCollection setting for localized title | _('Idol') |
| `collection_plural_name` | MagiCollection setting for non-localized plural | For 'idol', it would be  `idols`, for 'activity', it would be `activities` |
| `collection_plural_title` | MagiCollection setting for localized plural | _('Idols') |
| `item_url` | The URL to the ItemView | `/idol/1/Nozomi/` |
| `ajax_item_url` | The URL to the ajax ItemView | `/ajax/idol/1/` |
| `full_item_url` | The URL to the ItemView with the domain | `//sample.com/idol/1/Nozomi/` |
| `http_item_url` | The URL to the ItemView with the domain and `http` (when `//` URLs are not supported, such as in emails or when sharing) | `http://sample.com/idol/1/Nozomi/` |
| `edit_url` | The URL of the EditView | `/idols/edit/1/` |
| `ajax_edit_url` | The URL of the ajax EditView | `/ajax/idols/edit/1/` |
| `report_url` | The URL to report this item | `/idols/report/1/` |
| `open_sentence` | Localized sentence to open this item (open the ItemView) | `Open idol` |
| `edit_sentence` | Localized sentence to edit this item, also used to open the page to edit this item (EditView)  | `Edit idol` |
| `delete_sentence` | Localized sentence to delete this item | `Delete idol` |
| `report_sentence` | Localized sentence to report this item, or open the page to report this item | `Report idol` |

These properties are only available for `MagiModel` and not `BaseMagiModel`.

By defaults, unicode for `MagiModel` (not `BaseMagiModel`) will try to return `t_name`, then the value of `collection_title`, then the value of `collection_name`.

## Utils functions

```python
from magi.utils import modelHasField
```

| Name | Description | Parameters | Return value |
|------|-------------|------------|--------------|
| dumpModel | Take an instance of a model and transform it into a dictonary with all its info (easily flattenable). Allows to delete an instance without losing data (used by Report collection) | instance | dictionary |
| modelHasField | Does this model class contain the field field_name in database? | model, field_name | bool |
| modelGetField | Fail-safe way to get a field from a model by its name | model, field_name | field or None |
| modelFieldVerbose | Get the verbose name specified in the model for that field. Ex: `_('Idol')` | model, field_name | Translated string |
| modelFieldHelpText | Get the help text specified in the model for that field. | model, field_name | Translated string |


# ↓ Content

- [[Models upload]]
- [[MagiModel images]]
- [[BaseAccount model]]
- [[Save choices values as integer rather than strings]]
- [[Store comma separated values]]
- [[Store dictionaries]]
- [[Store Markdown texts]]
- [[Translate fields values in multiple languages]]
- [[Store JSON]]
- [[Transform images before saving them]]
- [[Check choices at form level instead of model level]]
- [[Use an internal cache for foreign keys in models]]
- [[Customize views with MagiModel properties]]
- [[Events]]

# → Next: [[Python utils]]