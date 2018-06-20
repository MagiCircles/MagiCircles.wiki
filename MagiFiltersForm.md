*↑ Parent: [[Collections]]*

*← Previous: [[MagiForm]]*

![](http://i.imgur.com/exJJP53.png)

You can add a side bar to your list view to allow users to search and filter through the items in the collection. To do so, you need to create a class in `forms.py` that inherits from `MagiFiltersForm`.

While `MagiFiltersForm` is very similar to `MagiForm` (it inherits from it), it doesn't have any logic to "save" an item.

It provides a method `filter_queryset` that takes a queryset, the parameters (as a dictionary), the current request and returns a queryset. You may override this method if needed (and call its super).

If your collection provides alt views, a selector to pick the view will also be available in the side bar filters.

- in `magicollections.py`:

    ```python
    from magi.magicollections import MagiCollection
    from sample import forms

    class CardCollection(MagiCollection):
        ...
        class ListView(MagiCollection.ListView):
            ...
            filter_form = forms.CardFilterForm
    ```

- in `forms.py`:

    ```python
    from magi.forms import MagiFiltersForm
    from sample import models

    class CardFilterForm(MagiFiltersForm):
        class Meta:
            model = models.Card
    ```

### Search and ordering

Search and ordering fields are provided by default, but you need to specify `search_fields` and `ordering_fields` to enable them.

```python
from magi.forms import MagiFiltersForm
from sample import models

class CardFilterForm(MagiFiltersForm):
    search_fields = ['name', 'skill_name']
    ordering_fields = [
        ('id', _('ID')),
        ('performance_max', _('Performance')),
    ]

    class Meta:
        model = models.Card
```

### Configure fields

For most fields, the default behavior of `MagiFiltersForm` is enough. Fields like NullBooleanFields or MultipleChoiceFields are already handled.

But for some fields that are not direct fields of the model or to handle special cases, you may provide some configuration for that field.

To do so, just provide an attribute `{name}_filter` where `{name}` is the corresponding field name. It has to be an instance of `MagiFilter`, to which you can pass some named parameters. To see the full parameters you can provide to a `MagiFilter`, refer to [[MagiFiltersForm settings]].

```python
from django import forms
from django.db.models.fields import BLANK_CHOICE_DASH
from magi.forms import MagiFiltersForm
from bang import models

class CardFilterForm(MagiFiltersForm):
    member_band = forms.ChoiceField(choices=BLANK_CHOICE_DASH + models.BAND_CHOICES, initial=None, label=_('Band'))
    member_band_filter = MagiFilter(selector='member__i_band')

    class Meta:
        model = models.Card
        fields = ('member_id', 'member_band')
```

# ℹ︎ See also: [[MagiFiltersForm settings]]

# → Next: [[MagiFields]]