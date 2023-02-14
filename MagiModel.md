*↑ Parent: [[Collections]]*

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
| **Unique**, each item must have its own value for this field, that no other item has. <br> That includes `None`, which means only 1 item can have `None`! | `unique=True` |

Advanced:
 Description | Key |
|------------|-----|
| **Validators**, a way to add constraints to what the value of this field should be. <br> Examples:<ul><li>Numbers: `MinValueValidator`, `MaxValueValidator`</li><li>Texts: `MinLengthValidator`, `MaxLengthValidator`, `RegexValidator`</li></ul>Note: for short texts, you can use `max_length` parameter instead | `validators=[ MinValueValidator(5) ]` |
| **Index** so that it's faster to sort by this field (usually recommended for default ordering fields) | `db_index=True` |

Example:

```python
from magi.item_model import MagiModel
from magi.models import User, uploadItem
from magi.item_model import ALL_ALT_LANGUAGES

class Idol(MagiModel):
    collection_name = 'idol'

    owner = models.ForeignKey(User, related_name='added_members')

    name = models.CharField(_('Name'), max_length=100, unique=True)
    NAME_CHOICES = ALL_ALT_LANGUAGES
    image = models.ImageField(_('Image'), upload_to=uploadItem('idol'))
```

All the MagiModel classes used in collections MUST:

- [Inherit from MagiModel](#inherit-from-magiModel)
- [Have an owner](#have-an-owner)

A MagiCollection is always associated with a MagiModel class, but all your models aren't necessarily used in collections. For example, you can have models used only in pages (see ⎡[[Single pages]]⎦) or within another MagiCollection that has its own model. For these, you can use `BaseMagiModel`.

#### Inherit from MagiModel

```python
from magi.models import MagiModel

class Idol(MagiModel):
    collection_name = 'idol'
    ...
```

`collection_name` is used to get the MagiCollection associated with this item. While multiple MagiCollections can use the same model class, the item itself will only be aware of one associated MagiCollection.

Thanks to `MagiModel`, you'll have access to some properties on all your objects which can be useful. You can also name some of your fields a certain way to unlock some features, like interger choices and CSV.

See ⎡[[MagiModel utils]]⎦ to see all the methods and properties available on your model class and instanciated model (called "item" or sometimes "instance").

You may use `BaseMagiModel` if you'd like to enjoy MagiModel's features without tying it to a collection.

#### Have an owner

```python
class Idol(MagiModel):
    owner = models.ForeignKey(User, related_name='idols')
```

Because it's very common to associate an item to an `account` and not directly to an `owner`, since `account` already has an owner, you may make your model class inherit from `AccountAsOwnerModel` instead of `MagiModel`:

```python
from magi.models import AccountAsOwnerModel

class OwnedCard(AccountAsOwnerModel):
    """
    Will automatically provide a cache for the account and provide `owner` and `owner_id` properties.
    """
    account = models.ForeignKey(Account, related_name='ownedcards')
```

If your model doesn't have a direct owner or account, you may fake it by providing properties for `owner` and `owner_id`, and specify `fk_as_owner` in your model:

```python
class Book(MagiModel):
    owner = models.ForeignKey(User, related_name='books')

class Chapter(MagiModel):
    book = models.ForeignKey(Book, related_name='chapters')
    fk_as_owner = 'book'

    @property
    def owner(self):
        return self.book.owner

    @property
    def owner_id(self):
        return self.book.owner_id
```

If you have multiple layers of foreign keys before finding the owner, you may specify `selector_to_owner`:

```python
class Paragraph(MagiModel):
    chapter = models.ForeignKey(Chapter, related_name='paragraphs')
    fk_as_owner = 'chapter'
    selector_to_owner = classmethod(justReturn('chapter__book__owner'))
    ...
```

Note: `Account` model MUST contain an actual model field `owner`.

In our example above, book would be retrieved when the propety `owner` is accessed, resulting in extra database queries. To optimize this, you can:
- Set your MagiCollection `queryset` to use `select_related` to get the book:
  ```python
  class ChapterCollection:
      queryset = models.Chapter.objects.select_related('book')
  ```
- Use the provided `CacheOwner` - Or save a cache of the book in your model (recommended)
    - See ⎡[[Use an internal cache for foreign keys in models]]⎦

If `fk_as_owner` is provided, a property `real_owner` is available to force the access to the actual `User` object. It should be used scarcely because it will perform a SQL query every time it's accessed.

# Checklist

When you're creating a model, make sure you make full use of all the features MagiCircles has to offer using this simple checklist:

- [ ] Inherits from `MagiModel` or one of the [[abstract models]]
- [ ] Has a `collection_name`
- [ ] All your fields that may contain English text allow to save said value in other languages (see [[Translate fields values in multiple languages]])
- [ ] Has an owner field *(or uses AccountAsOwnerModel abstract model or provides properties to retrieve the owner)*
- [ ] All your images use `uploadItem` (see [[Models upload]])
- [ ] Images that need a thumbnail, compressed image or 2x version have their fields for that (see [[Models upload]])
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