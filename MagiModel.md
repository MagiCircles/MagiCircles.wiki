*↑ Parent: [[Collections]]*

A **model** is a python object *(read more about "objects" and "classes" in programming if you're not familiar with it)* that maps the content of a table in a database. Each kind of item (cards, events, etc) will have a model.

A **MagiModel** is a class that you can configure to define what will be in the item (for example in a card you will have rarity, an attribute, an idol, etc). MagiCircles will then perform queries for you to retrieve one or multiple model(s).

A MagiCollection is always associated with a MagiModel class, but all your models aren't necessarily used in collections. For example, you can have models used only in pages (see ⎡[[Single pages]]⎦) or within another MagiCollection that has its own model. For these, you can use `BaseMagiModel`.

To learn more about all the options you have for fields, check [the Django models fields documentation](https://docs.djangoproject.com/en/1.7/ref/models/fields/).

Make sure you also use the [[MagiModel utils]].

Example:

```python
from magi.item_model import MagiModel
from magi.models import User, uploadItem

class Idol(MagiModel):
    collection_name = 'idol'

    owner = models.ForeignKey(User, related_name='added_members')
    name = models.CharField(_('Name'), max_length=100, unique=True)
    image = models.ImageField(_('Image'), upload_to=uploadItem('i'))

    def __unicode__(self):
        return self.name
```

All the MagiModel classes used in collections MUST:

- [Inherit from MagiModel and provide a name](#inherit-from-magiModel-and-provide-a-name)
- [Have an owner](#have-an-owner)

#### Inherit from MagiModel and provide a name

```python
from magi.models import MagiModel

class Idol(MagiModel):
    collection_name = 'idol'
    ...
```

`collection_name` is used to get the MagiCollection associated with this item. While multiple MagiCollections can use the same model class, the item itself will only be aware of one associated MagiCollection.

Thanks to `MagiModel`, you'll have access to some properties on all your objects which can be useful. You can also name some of your fields a certain way to unlock some features, like interger choices and CSV.

See ⎡[[MagiModel utils]]⎦.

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
- [ ] Has an owner field *(or uses AccountAsOwnerModel abstract model or provides properties to retrieve the owner)*
- [ ] `__unicode__` has been overrided (see "Override unicode in models" in [[Coding style]])
- [ ] All your images use `uploadItem` (see [[Models upload]])
- [ ] Images that need a thumbnail, compressed image or 2x version have their fields for that (see [[Models upload]])
- [ ] Provide utility functions when needed (see "Create utility functions in models" in [[Coding style]])
- [ ] All your choices fields start with `i_` and use `i_choices` (see [[Save choices values as integer rather than strings]])
- [ ] All your list fields start with `c_`, and provide choices if needed (such as "tags") (see [[Store comma separated values]])
- [ ] All your fields that can be formatted in Markdown start with `m_` (see [[Store Markdown texts]])
- [ ] All your fields that may contain English text allow to save said value in other languages (see [[Translate fields values in multiple languages]])
- [ ] All your optional fields have a `null=True` (do not use `blank=True`!)
- [ ] All your fields that can be seen by a user (non-internal) have a first parameter `_('Name')` to provide a translated name (for foreign keys, use `verbose_name=_('Name')`)

# ℹ︎ See also: [[MagiModel utils]]
# → Next: [[MagiCollection]]