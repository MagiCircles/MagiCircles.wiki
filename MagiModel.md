*↑ Parent: [[Collections]]*

# Model

A **model** is a python object *(read more about "objects" and "classes" in programming if you're not familiar with it)* that maps the content of a table in a database. Each kind of item (cards, events, etc) will have a model.

A **MagiModel** is a class that you can configure to define what will be in the item (for example in a card you will have rarity, an attribute, an idol, etc). These details are called "model fields".

`${PROJECT}/models.py`:
```python
class Idol(MagiModel):
    ...
```

Each **Model field** matches one piece of information about the item. Example: "Name". They all have a type, which is specified using a **field class**.

MagiCircles will then perform **queries** for you to retrieve one or multiple model(s) **items** (sometimes called "instances"). These queries are performed thanks to **querysets**.



# Model fields

| Field | Class / Documentation |
|-------|-----------------------|
| **Short text**, with translations | See [[Translate fields values in multiple languages]] | | |
| **Short text**, without translations | `CharField`<br>Required: `max_length=100` (max 120) | 
| **Long text**, with translations | See [[Translate fields values in multiple languages]] |
| **Long text**, without translations | `TextField` |
| **Long text** that allows **Markdown** formatting, without translations | See [[Store Markdown texts]] |
| **Long text** that allows **Markdown** formatting, with translations | See [[Translate fields values in multiple languages]], section "Translate markdown fields" |
| **E-mail address** | `EmailField` |
| **URL**, external link | `URLField` |
| **List of short texts** | See [[Store comma separated values]] |
| **Yes/No**, checkbox | `BooleanField` or `NullBooleanField` (to allow the field to not be specified) |
| **Choice** between fixed options | See [[Save choices values as integer rather than strings]] |
| **Number**, positive, round | `PositiveIntegerField` |
| **Number**, positive or negative, round | `IntegerField` |
| **Number**, with a decimal point | `FloatField`
| **Date** | See [[DateTime fields]] |
| **Date and time**, in UTC time | See [[DateTime fields]] |
| **Image** | See [[MagiModel images and files]] |
| **Multiple images** | See [[MagiModel images and files]], section "Multiple images fields" |
| **File**, any format (except images) | See [[MagiModel images and files]] |
| **Link to a single other item** | `ForeignKeyField`<br>Required: `to=Idol, related_name='cards'`<br>Optional: `on_delete=SET_NULL` (default: `CASCADE`), `limit_choices_to={ 'i_rarity': 0 }` |
| **Link to a single other item** that can't be linked to any other item | `OneToOneField`<br>same as `ForeignKey` |
| **Link to multiple other items** | `ManyToManyField`<br>Required: `to=Idol, related_name='songs'`<br>Optional: `limit_choices_to={ 'i_rarity': 0 }` |
| **Key/value** storage (also known as dictionary, map or object) | See [[Store dictionaries]] |
| **JSON**, for complex data with a hierarchy, mostly for internal data that's not meant to be displayed to users | See [[Store JSON]] |
| **Color**, in hex code | See [[More model field types]] |
| **Video**, stored on YouTube | See [[More model field types]] |

When specifying the field type, you'll be able to configure a few things, such as its label, wether it's required or not, its default value, etc, by passing them as parameters to the model field class you'll be using:

 Description | Key |
|------------|-----|
| **Specify the label**, which will be displayed in the item view, in the forms to add/edit, in filters, and more. <br> Needs to be a translated field with `_('')`, unless it's only used internally or by staff-only pages | `verbose_name=_('Image')` |
| **Set a field as optional**, may contain `None` | `null=True`<br> For images and files: `blank=True` |
| **Specify a default value**, can be used wether the field is required or not | `default=5` |
| **Help text** which will be displayed when adding or editing the item | `help_text=_('The image should have a blue background')` |
| **Unique**, each item must have its own value for this field, that no other item has. <br> That includes `None`, which means only 1 item can have `None`!<br>Uniqueness can be determined by 2 fields: for that, you can use `unique_together` in `Meta` | `unique=True` |

Advanced:
 Description | Key |
|------------|-----|
| **Validators**, a way to add constraints to what the value of this field should be. <br> Examples:<ul><li>Numbers: `MinValueValidator`, `MaxValueValidator`</li><li>Texts: `MinLengthValidator`, `MaxLengthValidator`, `RegexValidator`</li></ul>Note: for short texts, you can use `max_length` parameter instead | `validators=[ MinValueValidator(5) ]` |
| **Index** so that it's faster to sort by this field (usually recommended for default ordering fields) | `db_index=True` |

# Model requirements and options

All the model classes used in collections MUST:

- **Inherit from MagiModel**

    This is the base class for all model classes.

    ```python
    from magi.models import MagiModel

    class Idol(MagiModel):
    ```

- **Specify its collection name**

    `collection_name` is used to get the MagiCollection associated with this item. While multiple MagiCollections can use the same model class, the item itself will only be aware of one associated MagiCollection.

    ```python
    class Idol(MagiModel):
        collection_name = 'idol'
    ```

- **Have an owner**

    A `ForeignKey` field that links to a `User` item that corresponds to the person who added this item. There are cases where the owner can be retrieved from another item, such as accounts. See [[MagiModel utils]], section "Owner" for more details.

    ```python
    class Idol(MagiModel):
        owner = models.ForeignKey(User, related_name='added_idols')
    ```

- **Specify the default ordering**

    By default, when retrieving items from the database using a query, how should the items be sorted? This is specified by using a `Meta` class which allows to specify more details about the model as well.

    To reverse the order, you can use a dash `-` before the field name.

    ```python
    class Idol(MagiModel):
        class Meta(MagiModel.Meta):
            ordering = [ '-release_date', '-rarity', 'name' ]
    ```

ℹ️ *A MagiCollection is always associated with a MagiModel class, but all your models aren't necessarily used in collections. For example, you can have models used only in pages (see ⎡[[Single pages]]⎦). For these, you can use `BaseMagiModel` instead of `MagiModel`, and `collection_name` does not need to be set. This is usually not recommended, as you won't get the necessary add/edit pages you'll need to populate the database!*

See ⎡[[MagiModel utils]]⎦ to see all the methods and properties available on your model class and instantiated model (called "item" or sometimes "instance").

# Example:

```python
from magi.item_model import MagiModel
from magi.models import User, uploadItem
from magi.item_model import ALL_ALT_LANGUAGES

class Idol(MagiModel):
    collection_name = 'idol'

    owner = models.ForeignKey(User, related_name='added_idols')

    name = models.CharField(_('Name'), max_length=100, unique=True)
    NAME_CHOICES = ALL_ALT_LANGUAGES
    image = models.ImageField(_('Image'), upload_to=uploadItem('idol'))
```

# Checklist

When you're creating a model, make sure you make full use of all the features MagiCircles has to offer using this simple checklist:

- [ ] Inherits from `MagiModel` or one of the [[abstract models]]
- [ ] Has a `collection_name`
- [ ] All your fields that may contain English text allow to save said value in other languages (see [[Translate fields values in multiple languages]])
- [ ] Has an owner field *(or uses AccountAsOwnerModel abstract model or provides properties to retrieve the owner)*
- [ ] All your images use `uploadItem` (see [[MagiModel images and files]])
- [ ] Images that need a thumbnail, compressed image or 2x version have their fields for that (see [[MagiModel images and files]])
- [ ] All your choices fields start with `i_` and use `i_choices` (see [[Save choices values as integer rather than strings]])
- [ ] All your list fields start with `c_`, and provide choices if needed (such as "tags") (see [[Store comma separated values]])
- [ ] All your fields that can be formatted in Markdown start with `m_` (see [[Store Markdown texts]])
- [ ] All your optional fields have a `null=True` (or `blank=True` for files and images)
- [ ] All your fields that can be seen by a user (non-internal) have a first parameter `_('Name')` to provide a translated name (for foreign keys, use `verbose_name=_('Name')`)

Bonus:
- [ ] `__unicode__` has been overrided (see "Override unicode in models" in [[Coding style]])
- [ ] Provide utility functions when needed (see "Create utility functions in models" in [[Coding style]])

# ℹ︎ See also: [[MagiModel utils]]
# → Next: [[MagiCollection]]